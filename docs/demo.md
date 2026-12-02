# Kịch bản demo trực tiếp (12–15 phút)

> Theo mục 8 của đề (`docs/Do_An_Thuc_Hanh_Linux.pdf`): 5 phần, mỗi người trình bày phần mình phụ trách.
> Lệnh chạy bằng user của từng người (`sudo` theo quyền ở `docs/ssh-access.md`), **không dùng root/ubuntu**.
> Domain: `app.linux.thanhdu.click`, `status.linux.thanhdu.click`. VM1 = `lp-web1` (10.0.2.10), VM2 = `lp-backup` (10.0.2.20).

| Phút | Phần | Người nói | Tiêu chí đề |
|---|---|---|---|
| 0–2 | 1. Kiến trúc, tường lửa, dịch vụ đang chạy | Dự | Hệ thống 30% |
| 2–5 | 2. Đầu-cuối: trình duyệt → Nginx → app → DB; systemd tự khởi động lại | Trân + Đăng | Hệ thống 30% |
| 5–7 | 3. Bảo mật: fail2ban ban trực tiếp, auditd, SSH | Trân | Bảo mật 20% |
| 7–11 | 4. Sao lưu & khôi phục: phá dữ liệu thật rồi restore | Duy | Sao lưu 20% |
| 11–15 | 5. Tự động hóa: menu, deploy lỗi → rollback, health-check → email, shellcheck | Hưng | Tự động hóa 15% |

---

## 0. Chuẩn bị

### Trước buổi demo 1 ngày (Dự)

1. Bật hạ tầng: trong `terraform/environments/lab/terraform.tfvars` đặt `enable_nat = true` (apt + gửi mail SMTP 587) và `enable_nlb = true` (truy cập web qua domain), rồi `terraform apply`. Bật 3 instance nếu đang tắt.
2. Có tài khoản SMTP trong vault (Gmail App Password), **không có thì phần 5 không gửi được mail**:
   `ansible-vault edit ansible/group_vars/all/vault.yml` → thêm `vault_toolkit_alert_to`, `vault_toolkit_smtp_user`, `vault_toolkit_smtp_password`.
3. Chạy toàn bộ: `cd ansible && ansible-playbook site.yml --vault-password-file ~/.ansible/linux-project.vault_pass`, rồi chạy lại lần 2 để thấy `changed=0`.
4. Thử mail: trên VM1 `printf 'Subject: test\n\nok\n' | sudo msmtp <email nhận>` → hộp thư nhận được.
5. **Snapshot** (đề yêu cầu): chụp EBS snapshot cả ổ root + ổ dữ liệu của VM1/VM2 (Console EC2 → Volumes → Create snapshot). Demo hỏng thì khôi phục từ đây.
6. Chạy thử toàn bộ kịch bản 1 lần, đo giờ.

### 30 phút trước khi trình bày

- Bật VPN (`sudo wg-quick up linux-project`), mở sẵn **4 cửa sổ terminal** (chữ to, nền tối):
  - **T1** `ssh lp-bastion` · **T2** `ssh lp-web1` · **T3** `ssh lp-backup` · **T4** máy local (IP public nằm trong `admin_cidrs`, dùng để "tấn công" fail2ban).
- Trình duyệt: mở `https://app.linux.thanhdu.click`, đăng nhập tài khoản `demo`, có sẵn 3–4 todo; tab 2 mở `https://status.linux.thanhdu.click`; tab 3 mở hộp thư nhận cảnh báo.
- Trên VM1, chuẩn bị staging cho phần deploy (bản sao **đầy đủ** cấu hình hiện tại — `deploy.sh` dùng `rsync --delete`, thiếu file nào là file đó bị xoá):
  ```bash
  sudo rm -rf /opt/lab-deploy-staging && sudo install -d /opt/lab-deploy-staging/nginx
  sudo cp -a /etc/nginx/sites-available /etc/nginx/conf.d /opt/lab-deploy-staging/nginx/
  ```
- Xoá cooldown cảnh báo cũ: `sudo rm -f /run/lab-healthcheck.last-alert` (VM1).

---

## 1. Kiến trúc & trạng thái hệ thống — Dự (0–2')

Chiếu sơ đồ trong `docs/architecture.md` (3 lớp mạng, Bastion + VPN, NLB, NAT, S3). Nói 1 câu cho mỗi tầng: SG/NACL ở AWS, UFW trên máy.

```bash
# T2 (VM1)
hostnamectl --static                       # web-app-db-01 — hostname có ý nghĩa
whoami && id                               # user riêng, không phải root
sudo ufw status verbose                    # deny incoming; chỉ 22 (từ Bastion), 80, 443
findmnt /data && grep /data /etc/fstab     # ổ EBS dữ liệu mount qua fstab (UUID, nofail)
systemctl is-active nginx postgresql app lab-backup.timer lab-healthcheck.timer
systemctl list-timers 'lab-*'
```

Điểm nhấn: giải thích lý do mở từng cổng (22 chỉ từ 10.0.1.10, 80/443 cho NLB giữ IP khách, 443 cho health-check chéo từ VM2). Hỏi "vì sao" xem `docs/team.md` mục 2.1.

## 2. Đầu-cuối + systemd — Trân + Đăng (2–5')

**Trân — 2 virtual host, TLS, 80 → 443**

```bash
# T3 (VM2) — gọi thẳng Nginx trên VM1 với header Host, không qua NLB
curl -sk -H 'Host: app.linux.thanhdu.click'    https://10.0.2.10/health      # {"db":"up","status":"ok"}
curl -sk -H 'Host: status.linux.thanhdu.click' https://10.0.2.10/ | head -5   # trang trạng thái
# T2 (VM1) — 80 → 443. Không test từ VM2: SG của VM1 chỉ nhận cổng 80 từ NLB (từ VM2 chỉ mở 443) → curl treo
curl -sI -H 'Host: app.linux.thanhdu.click' http://127.0.0.1/ | head -3      # 301 → https://
# T4 (local) — qua NLB, chứng chỉ Let's Encrypt thật
curl -sI https://app.linux.thanhdu.click | head -1
```

**Đăng — app đọc/ghi DB qua Nginx**

Trên trình duyệt: thêm 1 todo "Demo lúc <giờ>", tick hoàn thành → F5 vẫn còn (đã ghi vào PostgreSQL).
Bản curl (nếu cần):

```bash
# T4
U=https://app.linux.thanhdu.click; J=/tmp/cj; H='X-Requested-With: XMLHttpRequest'
curl -s -c $J -H "$H" -H 'Content-Type: application/json' -d '{"username":"demo","password":"<mật khẩu demo>"}' $U/api/login
curl -s -b $J -H "$H" -H 'Content-Type: application/json' -d '{"title":"tao qua curl"}' $U/api/todos   # ghi
curl -s -b $J $U/api/todos                                                                       # đọc
```

**Đăng — systemd: active/enabled, kill → tự khởi động lại**

```bash
# T2 (VM1)
systemctl status app --no-pager | head -12               # active (running), enabled
systemctl cat app | grep -E 'Restart|EnvironmentFile|User'
ls -l /etc/todo-app/                                     # root:todo 0640 — bí mật ngoài mã nguồn
sudo systemctl kill -s KILL app.service                  # mô phỏng sập (user dang không có sudo `kill`, chỉ có lệnh này)
sleep 4; systemctl status app --no-pager | head -5       # đã chạy lại, PID mới
journalctl -u app -n 8 --no-pager                        # "Main process exited, code=killed, status=9/KILL" → "Scheduled restart"
```

## 3. Bảo mật — Trân (5–7')

**fail2ban ban trực tiếp** — tấn công Bastion từ máy local (IP public), xem kết quả qua VPN (IP 10.8.0.x, không bị ban):

```bash
# T4 (local) — 6 lần đăng nhập user không tồn tại
for i in $(seq 6); do ssh -o BatchMode=yes -o ConnectTimeout=5 -o PubkeyAuthentication=no hacker@52.220.178.251 true; done
# lần 6 trở đi: "Connection timed out" — đã bị chặn
# T1 (Bastion, qua VPN)
sudo fail2ban-client status sshd             # Banned IP list: <IP public của máy local>
sudo journalctl -u fail2ban -n 5 --no-pager  # "Ban <IP>"
sudo fail2ban-client set sshd unbanip <IP>   # gỡ ban ngay sau demo
```

**auditd** — đọc `/etc/shadow` rồi tìm dấu vết:

```bash
# T2 (VM1)
sudo cat /etc/shadow > /dev/null
sudo ausearch -k role2_shadow -i --start recent | tail -8    # thấy auid=<user>, exe=/usr/bin/cat
```

**SSH** (nói nhanh, 20 giây): `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers|maxauthtries'`.
Lynis: chiếu bảng trong `docs/lynis.md` (index 65 → 76 trên VM1, 3+ mục khắc phục).

## 4. Sao lưu & khôi phục — Duy (7–11')

```bash
# T2 (VM1)
ss -tlnp | grep 5432                                                    # chỉ 127.0.0.1 và ::1
sudo -u postgres psql -d appdb -c "SELECT id, title, done FROM todos ORDER BY id"   # có todo vừa tạo ở phần 2
systemctl list-timers lab-backup.timer                                  # lịch 02:00 hằng ngày

# Retention: tạo 1 bản giả "cũ 10 ngày" để thấy bị xoá
sudo touch -d '10 days ago' /data/backup/lab-backup-20000101-020000.tar.gz
sudo /opt/lab-toolkit/scripts/backup.sh                # dump → nén + sha256 → rsync sang VM2 → retention
sudo ls -l /data/backup/                                   # bản mới có timestamp; bản 20000101 đã bị xoá
```

```bash
# T3 (VM2) — bản sao đã sang VM2, đẩy lên S3
sudo ls -l /backup/incoming/
sudo /opt/lab-toolkit/scripts/backup-offsite.sh
aws s3 ls s3://linux-project-backup-679592457530/web-app-db-01/ | tail -3
```

**Phá dữ liệu thật rồi khôi phục:**

```bash
# T2 (VM1)
sudo -u postgres psql -d appdb -c "DELETE FROM todos"      # trình duyệt F5: danh sách trống
sudo /opt/lab-toolkit/scripts/restore.sh                   # chọn bản mới nhất, gõ xác nhận
# log in ra so khớp số dòng + md5 từng bảng với manifest → "TOÀN VẸN OK"
sudo -u postgres psql -d appdb -c "SELECT id, title, done FROM todos ORDER BY id"
```

Trình duyệt F5: todo "Demo lúc <giờ>" đã quay lại. Nếu GV hỏi "đĩa đầy thì sao" → làm theo `docs/role4-db-backup.md` mục 4 (dòng cuối).

## 5. Tự động hóa — Hưng (11–15')

**Menu + xử lý nhập sai**

```bash
# T2 (VM1)
toolkit            # gõ 9 → "Invalid menu choice"; gõ 5 → health-check bình thường, PASS; gõ 0 thoát
toolkit -h         # mỗi script có --help: deploy.sh --help, healthcheck.sh --help ...
```

**Deploy cấu hình cố tình lỗi → `nginx -t` bắt lỗi → tự rollback**

```bash
# T2 (VM1) — thêm 1 directive không tồn tại vào cấu hình trong staging
echo 'cau_hinh_sai on;' | sudo tee -a /opt/lab-deploy-staging/nginx/conf.d/role2-hardening.conf
sudo /opt/lab-toolkit/scripts/deploy.sh -t nginx
# → nginx -t: [emerg] unknown directive "cau_hinh_sai" → "Deployment failed ... rolling back to snapshot" → exit khác 0
curl -sk -H 'Host: app.linux.thanhdu.click' https://127.0.0.1/health   # site cũ vẫn chạy: status ok
ls /var/backups/lab-deploy/                                            # snapshot trước khi deploy
```

(Thêm nếu còn giờ: `sudo sed -i '/cau_hinh_sai/d' /opt/lab-deploy-staging/nginx/conf.d/role2-hardening.conf` → `deploy.sh -t nginx` thành công → `last_good` được tạo.)

**Health-check vượt ngưỡng → email cảnh báo**

```bash
# T2 (VM1)
sudo systemctl stop app                                 # mô phỏng dịch vụ chết (stop sạch → systemd không tự bật lại)
sudo /opt/lab-toolkit/scripts/healthcheck.sh -N         # FAIL: service app.service, port 5000, HTTP health → exit 1
# → chuyển sang tab hộp thư: mail "[Linux Project] Health check failed on web-app-db-01" liệt kê lỗi
sudo systemctl start app && sudo /opt/lab-toolkit/scripts/healthcheck.sh -q && echo PASS
journalctl -u lab-healthcheck -n 5 --no-pager           # timer chạy 5 phút/lần, log vào journald
```

Phương án khác không cần dừng dịch vụ: `sudo /opt/lab-toolkit/scripts/healthcheck.sh -d 1` (ngưỡng disk 1% → chắc chắn vượt).

**Giám sát chéo từ VM2** (nếu còn giờ): T3 `sudo /opt/lab-toolkit/scripts/healthcheck.sh -m remote` khi app trên VM1 đang dừng → FAIL remote endpoint.

**ShellCheck sạch**

```bash
# T2 (VM1)
toolkit -c shellcheck && echo "shellcheck: 0 lỗi"
```

---

## 6. Dọn dẹp sau demo (Dự)

```bash
sudo fail2ban-client set sshd unbanip <IP>           # T1 — nếu chưa gỡ
sudo rm -rf /opt/lab-deploy-staging                  # T2
systemctl is-active app nginx postgresql             # T2 — tất cả active
```

Tắt NAT + NLB (`enable_nat = false`, `enable_nlb = false` → `terraform apply`) và stop instance khi không dùng.

## 7. Nếu có sự cố khi đang demo

| Sự cố | Cách xử lý nhanh |
|---|---|
| Không SSH được | Kiểm tra VPN (`sudo wg show`, ping 10.8.0.1); IP local đổi → không ảnh hưởng vì đi qua VPN |
| Web qua domain không vào được | NLB tắt hoặc target unhealthy → demo bằng `curl -H Host:` từ VM2 (phần 2) |
| Không nhận được mail | NAT tắt / sai App Password → cho xem `/var/log/msmtp.log` và log FAIL của healthcheck; nói rõ nguyên nhân |
| Restore lỗi giữa chừng | `restore.sh` đã dump trạng thái trước khi khôi phục ra `/data/backup/pre-restore-*.dump`; tệ nhất khôi phục EBS snapshot |
| Lỡ ban IP của chính nhóm | Vào qua VPN rồi `sudo fail2ban-client set sshd unbanip <IP>` |

## 8. Đối chiếu yêu cầu của đề

| Yêu cầu (mục 3.3, 4.2, 5.2, 8) | Phần |
|---|---|
| Cả hai virtual host phản hồi qua `curl -H "Host: ..."` từ VM thứ hai | 2 |
| Ban fail2ban trực tiếp sau khi mô phỏng dò SSH | 3 |
| auditd bắt truy cập `/etc/shadow` | 3 |
| App phục vụ đầu-cuối qua web server; `systemctl status` active + enabled | 2 |
| Kill app → systemd tự khởi động lại, thấy trong `journalctl` | 2 |
| `ss` chứng minh DB chỉ nghe 127.0.0.1 | 4 |
| Menu chạy và điều phối tới từng công cụ | 5 |
| Deploy cấu hình cố tình lỗi → reload an toàn bắt lỗi → tự rollback | 5 |
| Backup tạo file nén gắn timestamp, rsync sang VM thứ hai, retention xoá bản cũ | 4 |
| Huỷ dữ liệu đang chạy → khôi phục từ bản do công cụ tạo, chứng minh toàn vẹn | 4 |
| Vượt ngưỡng health-check kích hoạt cảnh báo | 5 |
| ShellCheck trực tiếp, kết quả sạch | 5 |
| TLS: HTTPS + chuyển 80 → 443 | 2 |
