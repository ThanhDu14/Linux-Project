# TV3 — Ứng dụng & systemd: hướng dẫn cài đặt, demo, vấn đáp

> Người phụ trách: **Mai Thúc Hải Đăng** (TV3). Kiến trúc chung: [`architecture.md`](architecture.md) mục 4.3 "Dịch vụ & cổng", mục 7 "Luồng dữ liệu".
> Phần báo cáo: [`report/03-ung-dung-systemd.md`](report/03-ung-dung-systemd.md). Mã nguồn app ban đầu do Dự dựng (PR #5) để không chặn tiến độ; TV3 sở hữu và bảo vệ phần này.

## 1. Các file

| File | Đặt trên máy | Vai trò |
|---|---|---|
| `app/todo/__init__.py` | VM1 `/opt/todo-app/todo/` (root, 755) | `create_app()`: cấu hình từ biến môi trường, cookie phiên, ProxyFix, chống CSRF, `/health`, xử lý lỗi |
| `app/todo/db.py` | như trên | Một kết nối PostgreSQL cho mỗi request (`flask.g`), `query()` có tham số `%s` |
| `app/todo/auth.py` | như trên | `/api/register`, `/api/login`, `/api/logout`, `/api/me`; decorator `login_required` |
| `app/todo/todos.py` | như trên | CRUD `/api/todos`; mọi câu SQL lọc theo `user_id` của phiên |
| `app/todo/manage.py` | như trên | `set-password <user>`, mật khẩu đọc từ stdin. Ansible dùng để tạo tài khoản `demo` |
| `app/static/` | VM1 `/var/www/app/` (root, 755) | Giao diện tĩnh, Nginx tự phục vụ; chỉ dùng `textContent` |
| `app/tests/test_app.py` | (không cài) | 37 ca test với PostgreSQL thật |
| `config/systemd/app.service` | VM1 `/etc/systemd/system/app.service` (644) | gunicorn `127.0.0.1:5000`, user `todo`, `Restart=on-failure`, `EnvironmentFile`, sandbox |
| (Ansible sinh) `app.env` | VM1 `/etc/todo-app/app.env` (`root:todo`, 640) | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (từ vault) |
| (Ansible sinh) `secret.env` | VM1 `/etc/todo-app/secret.env` (`root:todo`, 640) | `SECRET_KEY` sinh một lần bằng `openssl rand -hex 32` |

## 2. Cài đặt (role Ansible `app` — Dự)

Các bước role `app` làm, viết lại thành lệnh tay để hiểu (chạy bằng root trên VM1, sau role `postgresql`):
```bash
apt-get install -y python3-flask python3-psycopg2 gunicorn     # Ubuntu 22.04 → Flask 2.0.1, psycopg2 2.9.2, gunicorn 20.1.0
useradd --system --shell /usr/sbin/nologin --no-create-home --home-dir /nonexistent todo
install -d -o root -g root -m 755 /opt/todo-app && cp -r app/todo /opt/todo-app/      # code: root sở hữu, todo chỉ đọc
install -d -o root -g todo -m 750 /etc/todo-app
install -o root -g todo -m 640 /dev/null /etc/todo-app/app.env  # rồi ghi DB_* (DB_PASSWORD='<vault_app_db_password>')
(umask 027; printf 'SECRET_KEY=%s\n' "$(openssl rand -hex 32)" > /etc/todo-app/secret.env) && chgrp todo /etc/todo-app/secret.env
install -d -m 755 /var/www/app && cp -r app/static/. /var/www/app/
install -m 644 config/systemd/app.service /etc/systemd/system/app.service
systemctl daemon-reload && systemctl enable --now app.service
curl -s http://127.0.0.1:5000/health                            # {"db":"up","status":"ok"}
# Tài khoản demo — mật khẩu qua stdin, DB_* nạp từ file (không lộ trên dòng lệnh / ps)
( set -a; . /etc/todo-app/app.env; set +a; cd /opt/todo-app
  echo '<mật khẩu demo>' | PYTHONPATH=/opt/todo-app python3 -m todo.manage set-password demo )
```
- Mật khẩu DB: `vault_app_db_password`; mật khẩu tài khoản demo: `vault_app_demo_password` (`ansible/group_vars/web/vault.yml`).
- Gói lấy từ **apt**, không pip/venv → bản vá bảo mật đến qua `unattended-upgrades`. Vì vậy code chỉ dùng API có từ Flask 2.0.

### Phụ thuộc với thành viên khác
| Với ai | Việc |
|---|---|
| **Trân (TV2)** | `config/nginx/app.conf.j2`: Nginx phục vụ `/var/www/app`, chỉ proxy `/api/` và `/health` về `127.0.0.1:5000` kèm `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`; giới hạn 10 lần/phút cho `/api/login`, `/api/register`. `default.conf.j2` và `status.conf.j2` cũng chuyển `/health` về app. App ghi log `login failed user=... ip=<IP thật>` → dùng được cho jail fail2ban tầng web nếu muốn. |
| **Duy (TV4)** | App dùng `app_user`/`appdb` qua `127.0.0.1:5432`, bảng `users` + `todos` của `init.sql`; app không tạo bảng. `APP_SERVICE=app.service` trong `/etc/lab-backup.conf` → `restore.sh` dừng app khi khôi phục rồi bật lại. Lưu ý: `role4-db-backup.md` mục 2 còn ghi `DATABASE_URL=...`, app thực tế đọc các biến `DB_*` riêng lẻ. |
| **Hưng (TV5)** | `healthcheck.sh` gọi `http://127.0.0.1:5000/health` (cần HTTP 2xx + body có `ok`), kiểm `app.service` và cổng 5000. **Cần sửa:** `config/toolkit/lab-toolkit.conf` đặt `APP_OWNER=todo:todo` nên `deploy.sh` `chown -R` code thành của `todo` → app sở hữu code của chính nó, ngược với role `app` (`root`). Đề xuất `APP_OWNER=root:todo` (file 640, thư mục 750: `todo` đọc được, không ghi được). |
| **Dự** | Role `app` (cài đặt ở trên). Sudo của `dang` trên VM1 (`common_sudo_profiles.app`): start/stop/restart `app.service`, `daemon-reload`, `systemctl kill -s KILL app.service` (cho demo). Thành viên `dang` chưa có trong `members.yml` — cần gửi SSH key + WireGuard key theo `ssh-access.md`. |

## 3. Cách dùng

```bash
systemctl status app --no-pager            # không cần sudo
journalctl -u app -f                       # theo dõi log trực tiếp (group systemd-journal, không cần sudo)
journalctl -u app --since "10 min ago" | grep "login failed"
sudo systemctl restart app.service         # đúng y lệnh trong sudo -l
sudo -l                                    # xem quyền của mình
curl -s http://127.0.0.1:5000/health       # trên VM1
systemd-analyze security app.service       # điểm gia cố của unit (càng thấp càng chặt)
cd app && DB_PASSWORD=... python3 -m pytest -q   # test (máy có PostgreSQL đã chạy init.sql)
```

## 4. Kịch bản demo (phút 2–5)

```bash
# --- Từ máy cá nhân: curl → NLB → Nginx → Flask → PostgreSQL ---
U=https://app.linux.thanhdu.click; H='X-Requested-With: XMLHttpRequest'; J='Content-Type: application/json'
curl -sI http://app.linux.thanhdu.click | head -3            # 301 → https
curl -s $U/health                                             # {"db":"up","status":"ok"}
curl -s -c /tmp/c -H "$H" -H "$J" -d '{"username":"demo","password":"<mk>"}' $U/api/login
curl -s -b /tmp/c -H "$H" -H "$J" -d '{"title":"Demo trước hội đồng"}' $U/api/todos   # GHI → 201
curl -s -b /tmp/c $U/api/todos                                # ĐỌC → thấy todo vừa thêm
# Mở trình duyệt cùng địa chỉ, đăng nhập demo → thấy todo vừa thêm

# --- Trên VM1: ssh lp-web1 ---
systemctl status app --no-pager            # active (running) + enabled; master + 2 worker
ss -tlnp | grep -E ':5000|:5432'           # chỉ 127.0.0.1
ls -l /etc/todo-app/                       # root:todo 640
sudo systemctl kill -s KILL app.service    # mô phỏng sập
sleep 4; systemctl status app --no-pager   # chạy lại, PID mới
journalctl -u app -n 20 --no-pager         # code=killed, status=9/KILL → Scheduled restart job → Started
curl -s http://127.0.0.1:5000/health       # lại ok
```
Câu nên nói khi kill: *"SIGKILL không bắt được nên app chết ngay. Systemd coi đây là thoát bất thường; vì có `Restart=on-failure` nên sau `RestartSec=3` giây nó chạy lại. Nếu dùng `systemctl stop` thì systemd coi là dừng có chủ đích, không chạy lại."*

## 5. Chuẩn bị vấn đáp

**Luồng & kiến trúc**

1. **"Một request `POST /api/todos` đi qua những đâu?"** — Trình duyệt → NLB (TCP 443, không giải mã) → Nginx trên VM1 giải mã TLS, khớp `location /api/`, `proxy_pass` tới `127.0.0.1:5000` kèm `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` → gunicorn giao cho một worker Flask → `csrf_guard` kiểm header → `login_required` đọc cookie phiên, tra `users` → `INSERT INTO todos ... RETURNING` qua psycopg2 tới `127.0.0.1:5432` bằng `app_user`, commit → JSON `201` đi ngược về.
2. **"Vì sao Flask chỉ nghe `127.0.0.1`?"** — Chỉ Nginx trên cùng máy cần gọi app. Nghe `0.0.0.0` thì có thể đi vòng qua Nginx, bỏ qua TLS, giới hạn tần suất và header. Phòng thủ chiều sâu: lỡ SG/UFW mở nhầm thì 5000 vẫn không ra ngoài được.
3. **"Gunicorn là gì, sao không `flask run`?"** — `flask run` là server phát triển: một tiến trình, không bền, chính Flask cảnh báo không dùng cho production. Gunicorn là WSGI server, master quản lý nhiều worker, worker chết thì master sinh lại.
4. **"Kill một worker khác kill master thế nào?"** — Kill worker → **gunicorn master** tự sinh worker mới, systemd không biết. Kill master hoặc `systemctl kill` (giết cả cgroup) → **systemd** khởi động lại cả dịch vụ.

**systemd**

5. **"`Restart=on-failure` khác `Restart=always`?"** — `on-failure` chạy lại khi mã thoát khác 0, chết vì tín hiệu bất thường, timeout, watchdog. `always` chạy lại cả khi thoát bình thường (mã 0). App web không tự thoát với mã 0, nên `on-failure` đủ dùng mà vẫn tôn trọng `systemctl stop`.
6. **"App crash liên tục thì sao?"** — Mặc định systemd cho tối đa 5 lần khởi động trong 10 giây (`StartLimitBurst`/`StartLimitIntervalSec`), vượt thì unit thành `failed` và thôi thử. Với `RestartSec=3` thì 10 giây chỉ khoảng 3 lần. Khi đó `healthcheck.sh` của TV5 thấy `app.service` lỗi → gửi mail.
7. **"`After=` khác `Wants=`?"** — `After=` chỉ quy định **thứ tự**. `Wants=` **kéo theo** PostgreSQL khi khởi động app, nhưng PostgreSQL lỗi không chặn app. `Requires=` chặt hơn: PostgreSQL dừng thì app bị dừng theo. Chọn `Wants=` để app vẫn sống và `/health` trả 503 có ý nghĩa.
8. **"Log của app đi đâu?"** — Gunicorn ghi access/error log ra stdout/stderr → systemd đưa vào journald → `journalctl -u app` (`-f` theo dõi, `--since` lọc giờ). Journald tự xoay vòng theo dung lượng, app không phải quản file log.
9. **"`enable` khác `start`?"** — `start` chạy ngay. `enable` tạo symlink vào `multi-user.target.wants/` để tự chạy khi khởi động máy. Demo phải thấy cả `active` và `enabled`.
10. **"Vì sao phải `daemon-reload`?"** — Sửa file unit xong systemd vẫn giữ bản cũ trong bộ nhớ; `daemon-reload` bắt nó đọc lại.
11. **"`ProtectSystem=strict` làm gì?"** — Gắn toàn bộ hệ thống tệp chỉ đọc đối với app (trừ `/dev`, `/proc`, `/sys` và `/tmp` riêng của `PrivateTmp`). App bị chiếm cũng không ghi được backdoor vào `/etc`, `/usr`, hay chính code của nó. Đo bằng `systemd-analyze security app.service`.

**Bí mật & quyền**

12. **"Vì sao EnvironmentFile là `root:todo 0640` chứ không phải `todo:todo 0600`?"** — Chủ là `root` nên app **không sửa được** cấu hình của chính nó (với `todo:todo` thì app bị chiếm ghi đè được). systemd chạy bằng root đọc EnvironmentFile **trước khi** hạ quyền xuống `todo`, nên thực ra app không cần quyền đọc file; nhóm `todo` đọc được chỉ để tiện chạy lệnh tay. Chặt nhất là `root:root 0600`, app vẫn chạy. User khác không có quyền gì.
13. **"Biến môi trường có an toàn tuyệt đối không?"** — Không: root và chính tiến trình đọc được `/proc/<pid>/environ`. Nhưng hơn hẳn hard-code: không nằm trong git, không nằm trong gói backup web, đổi mật khẩu không phải sửa code. Mạnh hơn nữa thì dùng `LoadCredential=` của systemd hoặc secret manager.
14. **"Vì sao `SECRET_KEY` sinh trên máy, không để trong vault?"** — Key chỉ dùng ký cookie phiên, không ai cần biết; sinh một lần bằng `openssl rand -hex 32`, không rời máy. Đổi key thì mọi người bị đăng xuất, nên role chỉ tạo khi file chưa có (`creates:`).

**Bảo mật app**

15. **"Chống SQL injection thế nào? Sao vẫn có f-string trong SQL?"** — Mọi giá trị đi qua `%s` + tham số, psycopg2 tự escape. f-string chỉ ghép **tên cột cố định trong code** (`COLUMNS`, `"title = %s"`), không bao giờ ghép dữ liệu người dùng.
16. **"Mật khẩu người dùng lưu thế nào?"** — `generate_password_hash` của werkzeug: pbkdf2-sha256, salt ngẫu nhiên, nhiều vòng lặp. Lộ DB cũng không đọc ra mật khẩu; hai người trùng mật khẩu vẫn khác hash.
17. **"`_DUMMY_HASH` để làm gì?"** — User không tồn tại mà trả lời ngay thì nhanh hơn user có thật (không phải tính hash) → đo thời gian là dò được tên. Luôn so với một hash (thật hoặc giả) thì thời gian như nhau.
18. **"Chống CSRF bằng `X-Requested-With` ra sao?"** — Form HTML của trang lạ không đặt được header tuỳ ý; `fetch` gửi header tuỳ ý sang domain khác thì trình duyệt phải hỏi CORS preflight trước, app không trả header CORS nên bị chặn. Cộng `SameSite=Lax`: cookie không đi kèm POST từ trang khác.
19. **"User A xem được todo của user B không?"** — Không: mọi câu SQL có `AND user_id = %s` lấy từ phiên. Đoán `id` của B → 404 (không phải 403), nên cũng không lộ việc todo đó có tồn tại.
20. **"ProxyFix `x_for=1` nghĩa là gì?"** — Chỉ tin **một** giá trị cuối trong `X-Forwarded-For` — giá trị Nginx thêm vào. Client tự chèn `X-Forwarded-For: 1.2.3.4` thì giá trị đó nằm đầu chuỗi và bị bỏ qua.

**CSDL (liên quan app)**

21. **"Vì sao app không tự tạo bảng?"** — Đặc quyền tối thiểu: `app_user` chỉ `SELECT/INSERT/UPDATE/DELETE`, app bị chiếm cũng không `DROP TABLE` hay sửa schema được. Schema do `init.sql` (chạy bằng `postgres`) quản lý.
22. **"`/health` kiểm tra gì, ai dùng?"** — `SELECT 1` tới DB → 200 hoặc 503. Ba nơi dùng: NLB health check (qua `default_server` của Nginx), trang `status.*`, `healthcheck.sh` của TV5 (VM1 gọi thẳng, VM2 gọi chéo).
23. **"Lúc restore DB thì app ra sao?"** — `restore.sh` của TV4 đọc `APP_SERVICE=app.service`, dừng app để không còn kết nối giữ DB, `dropdb` rồi `pg_restore`, xong bật lại app (trong `trap EXIT`, nên lỗi giữa chừng vẫn bật lại).

## 6. Đã kiểm thử

Dự chạy ngày 2026-11-25 (`architecture.md` mục 11, v2.0): 37 ca `pytest` trong container Ubuntu 22.04 với PostgreSQL 14 và `init.sql` thật; đăng nhập + CRUD đầu–cuối qua `https://app.linux.thanhdu.click`.
Chưa chạy trên AWS: `systemctl kill -s KILL app.service` → tự khởi động lại (cần quyền sudo mới, chờ Dự chạy `site.yml --tags users`); chụp quyền `/etc/todo-app/`; `systemd-analyze security app.service`.
