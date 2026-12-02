# TV3 — Đăng: Ứng dụng & systemd (+ ghép báo cáo)

> Tiêu chí: **Hệ thống chạy được 30%** (cùng Dự), **Báo cáo 15%** (ghép báo cáo tổng).

## 1. Vai trò trong một câu

Viết **ứng dụng thật** — app todo: đăng ký, đăng nhập, thêm/sửa/xoá việc cần làm — lưu vào PostgreSQL, chạy như **dịch vụ systemd** tự khởi động lại khi sập, bí mật nằm ngoài mã nguồn.

## 2. Đã làm gì

| File trong repo (Đăng sở hữu) | Đặt trên máy | Ghi chú |
|---|---|---|
| `app/todo/` (Python) | `/opt/todo-app/todo/` — `root:root`, người khác chỉ đọc | API Flask |
| `app/static/` (`index.html`, `app.js`, `style.css`) | `/var/www/app/` | Giao diện — **Nginx** phục vụ trực tiếp |
| `app/tests/test_app.py` | (chạy trên máy dev) | 37 ca test (23 hàm, một số chạy nhiều bộ dữ liệu bằng `parametrize`) với PostgreSQL thật |
| `config/systemd/app.service` | `/etc/systemd/system/app.service` | Unit chạy gunicorn |
| (role `app` sinh ra) | `/etc/todo-app/app.env`, `secret.env` — `root:todo 0640` | Mật khẩu DB, SECRET_KEY |

Gói Python lấy từ **apt của Ubuntu** (`python3-flask`, `python3-psycopg2`, `gunicorn`), không pip/venv → được vá bảo mật tự động cùng hệ điều hành.

## 3. Ứng dụng — giải thích

### 3.1 Các endpoint

| Method | Đường dẫn | Đọc/Ghi | Ý nghĩa |
|---|---|---|---|
| GET | `/health` | đọc | Chạy `SELECT 1` vào DB: OK → `200 {"status":"ok","db":"up"}`, DB chết → `503` |
| POST | `/api/register` | ghi | Tạo tài khoản (mật khẩu 8–128 ký tự, chỉ lưu hash) |
| POST | `/api/login` / `/api/logout` | — | Bắt đầu / huỷ phiên |
| GET | `/api/me` | đọc | Ai đang đăng nhập |
| GET | `/api/todos` | **đọc** | Danh sách todo của chính mình |
| POST | `/api/todos` | **ghi** | Thêm todo |
| PATCH / DELETE | `/api/todos/<id>` | ghi | Sửa / xoá — chỉ todo của mình (`WHERE id = %s AND user_id = %s`) |

Đề yêu cầu ≥ 1 endpoint đọc và ≥ 1 endpoint ghi có giao tiếp với CSDL — đều có.

### 3.2 Những quyết định bảo mật trong code (`app/todo/__init__.py`)

```python
SESSION_COOKIE_HTTPONLY=True    # JavaScript không đọc được cookie → XSS không lấy được phiên
SESSION_COOKIE_SECURE=True      # cookie chỉ gửi qua HTTPS
SESSION_COOKIE_SAMESITE="Lax"   # site khác không gửi kèm cookie khi POST
PERMANENT_SESSION_LIFETIME=8h
MAX_CONTENT_LENGTH=16 * 1024    # body tối đa 16 KB
```
```python
if not app.config["SECRET_KEY"] or not app.config["DB_PASSWORD"]:
    raise RuntimeError(...)     # thiếu bí mật → không chạy, thay vì chạy với giá trị mặc định yếu
```
```python
app.wsgi_app = ProxyFix(app.wsgi_app, x_for=1, x_proto=1)
```
App đứng sau **đúng 1 proxy** (Nginx). `ProxyFix` đọc `X-Forwarded-For`/`X-Forwarded-Proto` mà Nginx gửi (xem file của Trân) → log có IP thật của khách, Flask biết khách đang dùng HTTPS.

```python
@app.before_request
def csrf_guard():   # request ghi (POST/PUT/PATCH/DELETE) phải có header X-Requested-With
```
Chống CSRF: trang web lạ không gửi được header tự đặt sang site khác (trình duyệt đòi CORS mà app không cho), form HTML cũng không đặt được header.

Các chi tiết khác:
- **SQL luôn có tham số** (`%s`, psycopg2 tự escape) — không ghép chuỗi → không SQL injection.
- **Mật khẩu chỉ lưu hash** (werkzeug: pbkdf2-sha256 + salt).
- Đăng nhập sai với user không tồn tại vẫn kiểm tra với một **hash giả** → thời gian trả lời như nhau, không dò được tên user nào có thật.
- `session.clear()` khi đăng nhập → phiên mới hoàn toàn (chống session fixation).
- Log `login failed user=... ip=...` ra stderr → journald.

### 3.3 Kết nối DB (`app/todo/db.py`)
Mỗi request mở **một kết nối** tới `127.0.0.1:5432` (DB cùng máy nên rẻ), đóng khi request xong; chưa `commit` thì tự rollback. Thông số lấy từ biến môi trường (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) — không hard-code.

### 3.4 Tài khoản demo
Ansible tạo bằng `python3 -m todo.manage set-password demo`, mật khẩu đưa qua **stdin** (để trên dòng lệnh thì ai cũng xem được qua `ps`). In `created | updated | unchanged` → chạy lại không báo thay đổi.

## 4. systemd — giải thích `app.service`

```ini
[Unit]
After=network.target postgresql.service
Wants=postgresql.service          # khởi động sau DB, kéo DB lên cùng
```
```ini
[Service]
Type=simple
User=todo                          # user hệ thống riêng: không shell, không home, KHÔNG sở hữu code
Group=todo
WorkingDirectory=/opt/todo-app
EnvironmentFile=/etc/todo-app/app.env      # DB_HOST, DB_NAME, DB_USER, DB_PASSWORD
EnvironmentFile=/etc/todo-app/secret.env   # SECRET_KEY (sinh 1 lần trên máy bằng openssl rand)
ExecStart=/usr/bin/gunicorn --bind 127.0.0.1:5000 --workers 2 --access-logfile - --error-logfile - todo:create_app()
Restart=on-failure                 # chết bất thường (kill -9, crash) → tự khởi động lại
RestartSec=3                       # sau 3 giây
```
- `--bind 127.0.0.1:5000`: chỉ nghe localhost — từ ngoài máy không vào thẳng được, phải qua Nginx.
- `--access-logfile -` / `--error-logfile -`: log ra stdout/stderr → systemd đưa vào **journald** (`journalctl -u app`).
- `Restart=on-failure` (không phải `always`): `systemctl stop app` là dừng **có chủ đích** → systemd không bật lại. Hưng dùng đúng điều này để demo health-check.

**Quyền file bí mật:** `/etc/todo-app/` là `root:todo 0750`, các file `.env` là `root:todo 0640` → chỉ root ghi được, chỉ root và process app đọc được; người dùng khác trên máy không đọc được mật khẩu DB.

**Code thuộc root, app chỉ đọc:** `/opt/todo-app` là `root:root`. App có bị chiếm thì cũng không sửa được code của chính nó.

### Gia cố systemd (sandbox)

| Dòng | Tác dụng |
|---|---|
| `NoNewPrivileges=yes` | Process không bao giờ leo thang quyền (setuid vô hiệu) |
| `CapabilityBoundingSet=` | Bỏ hết capability của kernel |
| `ProtectSystem=strict` | Toàn bộ hệ thống file chỉ đọc với process |
| `ProtectHome=yes` | Không thấy `/home` |
| `PrivateTmp=yes` | `/tmp` riêng, không đụng `/tmp` của người khác |
| `PrivateDevices=yes`, `ProtectKernel*`, `ProtectControlGroups` | Không truy cập thiết bị, không chỉnh kernel/cgroup |
| `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX` | Chỉ mở được socket mạng thường |
| `RestrictNamespaces`, `RestrictSUIDSGID`, `LockPersonality`, `SystemCallArchitectures=native` | Đóng các đường khai thác kernel phổ biến |

Kiểm tra mức gia cố: `systemd-analyze security app`.

## 5. Kiểm tra / demo

```bash
systemctl status app --no-pager                         # active (running), enabled
systemctl cat app | grep -E 'Restart|EnvironmentFile|User'
ls -l /etc/todo-app/                                    # root:todo -rw-r-----
sudo systemctl kill -s KILL app.service                 # mô phỏng sập: SIGKILL cả master + worker
sleep 4; systemctl status app --no-pager | head -5      # PID mới
journalctl -u app -n 10 --no-pager                      # "status=9/KILL" → "Scheduled restart job"
curl -sk -H 'Host: app.linux.thanhdu.click' https://127.0.0.1/health
```
- User `dang` chỉ có sudo giới hạn (`common_sudo_profiles.app`): start/stop/restart `app.service`, `daemon-reload`, `systemctl kill -s KILL app.service`. **Không** có `kill`, nên `sudo kill -9 <PID>` bị từ chối; người có sudo đầy đủ (Dự, Trân) thì dùng được cả hai cách.
- `systemctl kill` gửi tín hiệu tới mọi process trong cgroup của unit. Kết quả trong journal giống hệt `kill -9` PID chính: `Main process exited, code=killed, status=9/KILL` → `Scheduled restart job`.

Chạy test (máy dev có PostgreSQL): `cd app && DB_PASSWORD=... python3 -m pytest -q`.

## 6. Phụ thuộc với thành viên khác

| Với ai | Việc |
|---|---|
| **Trân** | `config/nginx/app.conf.j2`: Nginx phục vụ `/var/www/app`, chỉ proxy `/api/` và `/health` về `127.0.0.1:5000` kèm `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`; giới hạn 10 lần/phút cho `/api/login`, `/api/register`. `default.conf.j2` (health check của NLB) và `status.conf.j2` cũng chuyển `/health` về app. |
| **Duy** | App dùng `app_user`/`appdb` qua `127.0.0.1:5432`, bảng `users` + `todos` của `init.sql`; app không tạo bảng. `APP_SERVICE=app.service` → `restore.sh` dừng app trong lúc khôi phục rồi bật lại. |
| **Hưng** | `healthcheck.sh` gọi `http://127.0.0.1:5000/health` (cần HTTP 2xx, body có `ok`), kiểm `app.service` và cổng 5000. **Cần sửa:** `config/toolkit/lab-toolkit.conf` đặt `APP_OWNER=todo:todo` → `deploy.sh` `chown -R` code thành của `todo`, ngược với role `app` (code thuộc `root`). Đề xuất `APP_OWNER=root:todo` (file 640, thư mục 750: `todo` đọc được, không ghi được). Lúc chạy vẫn còn `ProtectSystem=strict` chặn ghi, nhưng mất một lớp phòng thủ. |
| **Dự** | Role `app` cài đặt; quyền sudo của `dang`; thêm `dang` vào `members.yml` để vào được máy. |

## 7. Vấn đáp

1. **Request đi từ trình duyệt tới DB thế nào?** Trình duyệt → NLB → Nginx `:443` (TLS) → `/api/todos` → `proxy_pass 127.0.0.1:5000` → gunicorn → Flask → psycopg2 → PostgreSQL `127.0.0.1:5432` → JSON trả ngược lại.
2. **Vì sao gunicorn, không `flask run`?** `flask run` là server phát triển, một luồng, không an toàn cho production; gunicorn chạy nhiều worker, worker chết thì tự thay.
3. **`Restart=on-failure` khác `always`?** `always` bật lại cả khi admin chủ động stop; `on-failure` chỉ khi chết bất thường.
4. **Bí mật nằm ở đâu, ai đọc được?** `/etc/todo-app/*.env`, `root:todo 0640`; không có trong git; mật khẩu DB lấy từ Ansible Vault.
5. **Vì sao app không nghe `0.0.0.0`?** Nghe localhost thì chỉ Nginx gọi được → mọi request đều qua TLS, rate-limit, header bảo mật, log của Nginx.
6. **Kill một worker khác kill master thế nào?** Kill worker → **gunicorn master** tự sinh worker mới, systemd không biết. Kill master hoặc `systemctl kill` (cả cgroup) → **systemd** khởi động lại cả dịch vụ.
7. **App crash liên tục thì sao?** Mặc định systemd cho tối đa 5 lần khởi động trong 10 giây (`StartLimitBurst`/`StartLimitIntervalSec`), vượt thì unit thành `failed` và thôi thử. `RestartSec=3` → 10 giây chỉ khoảng 3 lần. Khi đó `healthcheck.sh` của Hưng thấy `app.service` lỗi → gửi mail.
8. **`After=` khác `Wants=`?** `After=` chỉ quy định **thứ tự**. `Wants=` **kéo theo** PostgreSQL khi khởi động app, nhưng PostgreSQL lỗi không chặn app. `Requires=` chặt hơn: PostgreSQL dừng thì app bị dừng theo. Chọn `Wants=` để app vẫn sống và `/health` trả 503 có ý nghĩa.
9. **Log của app đi đâu, xem thế nào?** stdout/stderr của gunicorn → journald → `journalctl -u app` (`-f` theo dõi, `--since "10 min ago"` lọc giờ). Journald tự xoay vòng theo dung lượng, app không phải quản file log.
10. **`enable` khác `start`?** `start` chạy ngay. `enable` tạo symlink vào `multi-user.target.wants/` để tự chạy khi khởi động máy. Demo phải thấy cả `active` và `enabled`.
11. **Vì sao phải `daemon-reload`?** Sửa file unit xong systemd vẫn giữ bản cũ trong bộ nhớ; `daemon-reload` bắt nó đọc lại.
12. **`ProtectSystem=strict` làm gì?** Toàn bộ hệ thống file chỉ đọc với process app (trừ `/dev`, `/proc`, `/sys` và `/tmp` riêng của `PrivateTmp`) → bị chiếm cũng không ghi được backdoor vào `/etc`, `/usr` hay code của chính nó.
13. **Vì sao EnvironmentFile là `root:todo 0640` mà không phải `todo:todo 0600`?** Chủ là `root` thì app **không sửa được** cấu hình của chính nó. systemd (root) đọc EnvironmentFile **trước khi** hạ quyền xuống `todo`, nên thực ra app không cần quyền đọc file; nhóm `todo` đọc được chỉ để tiện chạy lệnh tay. Chặt nhất là `root:root 0600`, app vẫn chạy.
14. **Biến môi trường có an toàn tuyệt đối không?** Không: root và chính process đọc được `/proc/<pid>/environ`. Nhưng hơn hẳn hard-code: không nằm trong git, không nằm trong gói backup web, đổi mật khẩu không sửa code. Mạnh hơn: `LoadCredential=` của systemd hoặc secret manager.
15. **Vì sao `SECRET_KEY` sinh trên máy, không để trong vault?** Key chỉ ký cookie phiên, không ai cần biết; sinh 1 lần bằng `openssl rand -hex 32`, không rời máy. Đổi key thì mọi người bị đăng xuất → role chỉ tạo khi file chưa có (`creates:`).
16. **Sao vẫn có f-string trong câu SQL, không sợ SQL injection?** f-string chỉ ghép **tên cột cố định trong code** (`COLUMNS`, `"title = %s"`); mọi **giá trị** người dùng gửi lên đều đi qua `%s` + tham số.
17. **`_DUMMY_HASH` để làm gì?** User không tồn tại mà trả lời ngay thì nhanh hơn user có thật (không phải tính hash) → đo thời gian là dò được tên. Luôn so với một hash (thật hoặc giả) → thời gian như nhau.
18. **Chống CSRF bằng `X-Requested-With` ra sao?** Form HTML của trang lạ không đặt được header tuỳ ý; `fetch` gửi header tuỳ ý sang domain khác thì trình duyệt phải hỏi CORS preflight trước, app không trả header CORS nên bị chặn. Cộng `SameSite=Lax`: cookie không đi kèm POST từ trang khác.
19. **User A xem được todo của user B không?** Không: mọi câu SQL có `AND user_id = %s` lấy từ phiên. Đoán `id` của B → 404 (không phải 403), nên cũng không lộ việc todo đó có tồn tại.
20. **ProxyFix `x_for=1` nghĩa là gì?** Chỉ tin **một** giá trị cuối trong `X-Forwarded-For` — giá trị Nginx thêm vào. Khách tự chèn `X-Forwarded-For: 1.2.3.4` thì giá trị đó nằm đầu chuỗi và bị bỏ qua.
21. **Vì sao app không tự tạo bảng?** Đặc quyền tối thiểu: `app_user` chỉ `SELECT/INSERT/UPDATE/DELETE` → app bị chiếm cũng không `DROP TABLE` hay sửa schema. Schema do `init.sql` (chạy bằng `postgres`) của Duy quản lý.
22. **`/health` kiểm tra gì, ai dùng?** `SELECT 1` vào DB → 200 hoặc 503. Ba nơi dùng: health check của NLB (qua `default_server` của Nginx), trang `status.*`, `healthcheck.sh` của Hưng (VM1 gọi thẳng, VM2 gọi chéo).
23. **Lúc restore DB thì app ra sao?** `restore.sh` của Duy đọc `APP_SERVICE=app.service`, dừng app để không còn kết nối giữ DB, `dropdb` rồi `pg_restore`, xong bật lại app (trong `trap EXIT`, nên lỗi giữa chừng vẫn bật lại).
