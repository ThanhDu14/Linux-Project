# TV5 — Hưng: Bash toolkit & cảnh báo

> Tiêu chí: **Tự động hóa 15%**. Hướng dẫn vận hành chi tiết: [`../role5-toolkit.md`](../role5-toolkit.md). Báo cáo: [`../report/05-tu-dong-hoa.md`](../report/05-tu-dong-hoa.md).

## 1. Vai trò trong một câu

Viết **bộ công cụ Bash có menu** điều khiển vòng đời vận hành — triển khai có rollback, sao lưu/khôi phục (gọi script của Duy), health-check có cảnh báo email, xoay vòng log — và bảo đảm **mọi script qua shellcheck sạch**.

> Lưu ý đề (mục 10.1): script còn lỗi shellcheck hoặc bỏ qua lỗi (thiếu `set -e`/`trap`) → trừ điểm Tự động hóa.

## 2. Đã làm gì

| File trong repo (Hưng sở hữu) | Đặt trên máy (role `toolkit` cài) |
|---|---|
| `scripts/lib/common.sh` | `/opt/lab-toolkit/scripts/lib/common.sh` (`root 0644`) |
| `scripts/toolkit.sh` | `/opt/lab-toolkit/scripts/toolkit.sh` + lệnh tắt `/usr/local/bin/toolkit` |
| `scripts/deploy.sh`, `healthcheck.sh`, `logrotate.sh` | `/opt/lab-toolkit/scripts/` (`root:root 0755`) |
| `config/toolkit/lab-toolkit.conf` (VM1), `lab-toolkit-vm2.conf` (VM2) | `/etc/lab-toolkit.conf` — Ansible điền domain, IP VM1, `ALERT_TO` |
| `config/msmtp/msmtprc.example` | `/etc/msmtprc` (`root 0600`) — mật khẩu SMTP từ Vault |
| `config/systemd/lab-healthcheck.{service,timer}` | `/etc/systemd/system/` — 5 phút/lần |

Script do root sở hữu, người khác không ghi được: Hưng chạy chúng bằng `sudo` (profile `nginx_deploy`, `healthcheck`, `backup_run`) — nếu Hưng sửa được script thì sudo đó tương đương root.

## 3. Thư viện chung — `lib/common.sh`

Mọi script đều mở đầu:
```bash
set -Eeuo pipefail
. "$SCRIPT_DIR/lib/common.sh"
```

| Cờ | Nghĩa | Không có thì sao |
|---|---|---|
| `-e` | Lệnh lỗi → dừng script | Lỗi bị bỏ qua, chạy tiếp với trạng thái hỏng |
| `-u` | Dùng biến chưa đặt → lỗi | `rm -rf "$DIR/"*` với `DIR` rỗng = `rm -rf /*` |
| `-o pipefail` | Lỗi ở giữa pipe cũng tính | `pg_dump | gzip` lỗi pg_dump vẫn "thành công" |
| `-E` | `trap ERR` có hiệu lực cả trong hàm | Lỗi trong hàm không được báo |

```bash
trap 'on_err "$LINENO" "$BASH_COMMAND"' ERR   # log: lỗi ở dòng nào, lệnh gì, exit code → gửi cảnh báo → thoát đúng mã lỗi
trap on_exit EXIT                              # luôn dọn WORK_DIR tạm, kể cả khi lỗi
```
Hàm dùng chung: `log LEVEL msg` (stderr → journald + `/var/log/lab-toolkit.log`), `alert subject body` (qua `msmtp`; `ALERT_TO` rỗng → chỉ ghi log), `die`, `require_root`, `require_cmd`, `require_uint` (kiểm tra tham số là số).

`/etc/lab-toolkit.conf` được `source` → **chỉ root ghi được** (nếu không, ai sửa được file này là chạy được lệnh bằng root).

## 4. Từng công cụ

### 4.1 `toolkit.sh` — menu (điểm vào)
```
Linux Project — Operations Toolkit
  1) Deploy / rollback     2) Backup (TV4)          3) List backups (TV4)
  4) Restore backup (TV4)  5) Health check          6) Rotate a log
  7) Run ShellCheck        0) Exit
```
- Nhập sai (`9`, chữ) → báo "Invalid menu choice", quay lại menu; Ctrl-D (EOF) → thoát gọn.
- Hỏi tham số tuỳ chọn, Enter = dùng mặc định từ file cấu hình.
- Không phải root → tự gọi `sudo` **đúng đường dẫn** trong sudoers (`/opt/lab-toolkit/scripts/...`); restore bị sudo từ chối với Hưng → báo rõ "chỉ Duy/Dự chạy được".
- Chế độ không tương tác: `toolkit -c healthcheck -N`, `toolkit -c shellcheck`.

### 4.2 `deploy.sh` — test → reload → xác nhận → rollback
```
deploy.sh [-s SOURCE_DIR] [-t nginx|app|all] [-d DOMAIN] [-r]
```
Luồng với `-t nginx`:
1. Chụp **snapshot** cấu hình hiện tại vào `/var/backups/lab-deploy/snapshot-<thời gian>/`.
2. `rsync` staging (`/opt/lab-deploy-staging/nginx/{sites-available,conf.d}`) vào `/etc/nginx/`, đặt quyền `root:root`.
3. `nginx -t` (kiểm tra cú pháp) → `systemctl reload nginx` (reload, không restart: kết nối đang mở không bị cắt).
4. `curl https://127.0.0.1/health` với `Host: <domain>`, body phải chứa `ok` (thử 5 lần).
5. Bước nào lỗi → `trap ERR` gọi `rollback_on_failure`: chép snapshot lại, `nginx -t`, reload, gửi cảnh báo "Deployment rolled back".
6. Thành công → `last_good` trỏ tới snapshot; giữ `DEPLOY_KEEP=5` snapshot gần nhất. `deploy.sh -r` quay về `last_good` thủ công.

Bí mật app ở `/etc/todo-app`, **ngoài** staging và thư mục đích → deploy không bao giờ ghi đè/làm lộ.

### 4.3 `healthcheck.sh`
```
healthcheck.sh [-m local|remote|both] [-c CPU_MAX] [-M RAM_MAX] [-d DISK_MAX] [-N] [-q]
```
Kiểm tra, mỗi mục ghi `OK:` hoặc `FAIL:`:

| Mục | Cách đo | Ngưỡng (cấu hình) |
|---|---|---|
| CPU | Đọc `/proc/stat` 2 lần cách 1 giây, tính % không rảnh | `HC_CPU_MAX=85` |
| RAM | `/proc/meminfo`: `(MemTotal − MemAvailable) / MemTotal` | `HC_RAM_MAX=85` |
| Disk | `df -P` từng mount trong `HC_DISK_MOUNTS` | `HC_DISK_MAX=80` |
| Dịch vụ | `systemctl is-active` | VM1: `nginx postgresql app.service`; VM2: `fail2ban auditd` |
| Cổng | `ss -ltn "sport = :PORT"` | VM1: `80 443 5000 5432` |
| Backup | `systemctl is-failed lab-backup.service` (VM2: `lab-offsite`) | — |
| HTTP | `curl` `/health`, phải 2xx và có chữ `ok` | VM1: `http://127.0.0.1:5000/health`; VM2: `https://10.0.2.10/health` (**kiểm tra chéo**) |

Có lỗi → gom **tất cả** vào **một** email `[Linux Project] Health check failed on <máy>`, exit 1. **Cooldown 300 giây** (`/run/lab-healthcheck.last-alert`) để timer 5 phút không gửi dồn mail; `-N` hoặc đặt ngưỡng tay (`-c/-M/-d`) bỏ qua cooldown khi demo.

Vì sao kiểm tra chéo từ VM2: VM1 treo hẳn thì script trên VM1 không chạy được để báo — VM2 vẫn phát hiện và gửi mail.

### 4.4 `logrotate.sh`
```
logrotate.sh [-f LOG_FILE] [-k KEEP] [-s MIN_SIZE_KB] [-F]
```
Xoay `log` → `log.1.gz`, đẩy các bản cũ lên `.2.gz`, `.3.gz`…, xoá bản ≥ KEEP. Dùng **copytruncate** (chép rồi làm rỗng file) → process đang ghi log không phải mở lại file (giữ nguyên inode). Từ chối symlink.

## 5. Cảnh báo email — msmtp

```ini
# /etc/msmtprc (root 0600)
tls on
tls_starttls on            # cổng 587, nâng cấp lên TLS
host smtp.gmail.com
port 587
user / from  <tài khoản gửi>
password     <Gmail App Password — từ Ansible Vault, không nằm trong repo>
```
Đường đi: VM1/VM2 → NAT Gateway → `smtp.gmail.com:587`. SG/NACL đã mở 587 ra ngoài; **cần bật NAT** (`enable_nat = true`) thì mail mới đi được. Vault thiếu tài khoản → role không cài `/etc/msmtprc`, `ALERT_TO` rỗng → chỉ ghi log.

## 6. Timer health-check

```ini
# lab-healthcheck.service
Type=oneshot
ExecStart=/opt/lab-toolkit/scripts/healthcheck.sh
Nice=10
# lab-healthcheck.timer
OnBootSec=2min             # 2 phút sau khi bật máy
OnUnitActiveSec=5min       # sau đó mỗi 5 phút
```
Xem: `systemctl list-timers lab-healthcheck.timer`, `journalctl -u lab-healthcheck`.

## 7. Kiểm tra / demo

```bash
toolkit                                                    # gõ 9 → báo sai; 5 → PASS; 0 thoát
echo 'cau_hinh_sai on;' | sudo tee -a /opt/lab-deploy-staging/nginx/conf.d/role2-hardening.conf
sudo /opt/lab-toolkit/scripts/deploy.sh -t nginx           # nginx -t lỗi → rollback, site cũ vẫn chạy
sudo systemctl stop app; sudo /opt/lab-toolkit/scripts/healthcheck.sh -N   # FAIL → mail
sudo systemctl start app
toolkit -c shellcheck && echo "0 lỗi"
```
Chi tiết từng bước: [`../demo.md`](../demo.md) phần 5.

## 8. Việc còn mở (đã ghi ở PR #7)

- `logrotate.sh -f` nhận **mọi** file và chạy bằng root qua sudo → nên giới hạn trong `/var/log/` (ví dụ `-f /etc/shadow -F` sẽ làm rỗng file đó).
- `deploy.sh -t app` đổi chủ code thành `todo:todo` 0640 — trong khi role app cố ý để code thuộc `root` (app bị chiếm không sửa được code); giao diện tĩnh ở `/var/www/app` không được deploy.
- `deploy.sh` dùng `rsync --delete`: staging phải là bản sao **đầy đủ** `sites-available/` + `conf.d/`, thiếu file nào thì file đó bị xoá.

## 9. Vấn đáp

1. **`set -euo pipefail` thay đổi gì, cứu ở đâu?** Xem bảng mục 3; ví dụ trong `deploy.sh`: `nginx -t` lỗi → `-e` + `trap ERR` dừng ngay và rollback, không reload cấu hình hỏng.
2. **Vì sao `reload` mà không `restart` nginx?** Reload nạp cấu hình mới bằng worker mới, worker cũ phục vụ xong request đang dở → không mất kết nối.
3. **Health-check báo sai liên tục có spam mail không?** Không — cooldown 300 giây.
4. **Vì sao dùng getopts?** Chuẩn POSIX, xử lý `-a -b`, `-ab`, `-f value`, báo lỗi tham số thiếu/sai thống nhất; mỗi script có `--help`.
5. **Copytruncate có nhược điểm gì?** Có thể mất vài dòng log ghi vào giữa lúc chép và làm rỗng — chấp nhận được với log của toolkit.
