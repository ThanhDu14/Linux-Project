# 3. Ứng dụng & systemd

*Phụ trách: Mai Thúc Hải Đăng (TV3). File cấu hình thật: `config/systemd/app.service`; mã nguồn: `app/todo/` (API), `app/static/` (giao diện), `app/tests/` (test); triển khai: role Ansible `app`.*

## 3.1 Ứng dụng

Ứng dụng là một **danh sách việc cần làm (todo)** nhiều người dùng: đăng ký, đăng nhập, rồi thêm / sửa / đánh dấu xong / xoá việc của riêng mình. Hệ thống gồm hai phần:

- **API JSON** viết bằng Flask, chạy bằng gunicorn, chỉ nghe `127.0.0.1:5000`.
- **Giao diện tĩnh** (HTML/CSS/JS). Nginx tự phục vụ phần này, không đi qua Flask.

Theo `config/nginx/app.conf.j2` (TV2), Nginx chỉ chuyển `/api/` và `/health` vào Flask.

| Endpoint | Loại | Mô tả |
|---|---|---|
| `GET /api/todos` | **đọc** | Danh sách todo của người đang đăng nhập |
| `GET /api/me` | đọc | Tên người đang đăng nhập |
| `POST /api/todos` | **ghi** | Thêm todo → `201` |
| `PATCH /api/todos/<id>` | ghi | Sửa tiêu đề / đánh dấu xong |
| `DELETE /api/todos/<id>` | ghi | Xoá → `204` |
| `POST /api/register`, `/api/login`, `/api/logout` | ghi | Tạo tài khoản, đăng nhập, đăng xuất |
| `GET /health` | đọc | `SELECT 1` tới PostgreSQL: `200 {"status":"ok"}` hoặc `503` |

**Kết nối CSDL.** Mỗi request mở một kết nối tới `127.0.0.1:5432` bằng role `app_user` (đặc quyền tối thiểu, mục 4.1), cất trong `flask.g` và đóng ở `teardown`. `connect_timeout=5` để `/health` báo lỗi nhanh khi DB chết thay vì treo. App **không tạo bảng**: schema do `init.sql` của TV4 quản lý, và `app_user` không có quyền `CREATE`.

**Các lựa chọn bảo mật trong mã nguồn:**

| Mối đe doạ | Cách xử lý |
|---|---|
| SQL injection | Mọi giá trị đi qua tham số `%s` của psycopg2. Chỉ tên cột cố định trong code mới được ghép vào câu SQL |
| Lộ mật khẩu người dùng | Lưu hash `pbkdf2-sha256` có salt (werkzeug), không lưu bản rõ. User không tồn tại vẫn so với một hash giả, nên thời gian trả lời như nhau và không dò được tên user |
| Xem / sửa todo của người khác | Mọi câu SQL đều có `WHERE user_id = <id trong phiên>` |
| Đánh cắp phiên | Cookie phiên được ký bằng `SECRET_KEY`, gắn cờ `HttpOnly`, `Secure`, `SameSite=Lax`, hết hạn sau 8 giờ. Phiên được tạo mới khi đăng nhập (chống session fixation) |
| CSRF | Request ghi phải có header `X-Requested-With`. Form của trang lạ không đặt được header này |
| XSS | Giao diện chỉ dùng `textContent`, không dùng `innerHTML` với dữ liệu người dùng |
| Dò mật khẩu | Nginx giới hạn 10 lần/phút/IP cho `/api/login` và `/api/register`. App ghi log `login failed ... ip=<IP thật>` |
| Lộ thông tin khi lỗi | Lỗi 500 chỉ trả `{"error":"Lỗi máy chủ"}`. Traceback ghi vào journald |

**IP thật của client.** Đứng sau Nginx thì Flask chỉ thấy kết nối từ `127.0.0.1`. Nginx gửi kèm `X-Forwarded-For` và `X-Forwarded-Proto`, và app dùng `ProxyFix(x_for=1, x_proto=1)`, tức chỉ tin **đúng một** lớp proxy. Nhờ đó log và giới hạn tần suất dùng đúng IP người dùng, còn client không giả được IP bằng cách tự chèn header.

**Gói phần mềm.** Flask, psycopg2 và gunicorn được cài từ **apt** của Ubuntu 22.04 (Flask 2.0.1, psycopg2 2.9.2, gunicorn 20.1.0), không dùng pip/venv. Nhờ vậy bản vá bảo mật đến tự động qua `unattended-upgrades`.

**Kiểm thử.** `app/tests/test_app.py` có 37 ca chạy với PostgreSQL thật đã nạp `init.sql`: health, đăng ký/đăng nhập, CRUD, cách ly dữ liệu giữa hai user, CSRF và dữ liệu sai.

## 3.2 Dịch vụ systemd

Unit `config/systemd/app.service` được cài vào `/etc/systemd/system/app.service`. Các dòng chính:

```ini
[Unit]
After=network.target postgresql.service
Wants=postgresql.service

[Service]
User=todo
Group=todo
WorkingDirectory=/opt/todo-app
EnvironmentFile=/etc/todo-app/app.env
EnvironmentFile=/etc/todo-app/secret.env
ExecStart=/usr/bin/gunicorn --bind 127.0.0.1:5000 --workers 2 --access-logfile - --error-logfile - todo:create_app()
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

| Thiết lập | Lý do |
|---|---|
| `User=todo` | User hệ thống riêng: không có shell (`/usr/sbin/nologin`), không có home, **không sở hữu code**. Role `app` cài code vào `/opt/todo-app` với chủ `root`, nên app bị chiếm cũng không sửa được chính nó |
| `After=` / `Wants=postgresql.service` | Khởi động sau PostgreSQL. Nếu PostgreSQL chưa sẵn sàng thì app vẫn chạy và `/health` trả 503, không làm hỏng cả chuỗi khởi động |
| `--bind 127.0.0.1:5000` | Chỉ Nginx trên cùng máy gọi được. Cổng 5000 không có trong SG, NACL hay UFW |
| `--workers 2` | Hai tiến trình xử lý song song. Một worker chết thì tiến trình chính (master) của gunicorn tự sinh lại worker mới |
| `--access-logfile -` / `--error-logfile -` | Ghi ra stdout/stderr → systemd chuyển vào **journald** (`journalctl -u app`). App không tự ghi file log |
| `Restart=on-failure`, `RestartSec=3` | Tiến trình thoát với mã khác 0 hoặc bị giết bằng tín hiệu (vd. `SIGKILL`) → systemd chạy lại sau 3 giây. `systemctl stop` thì không chạy lại |
| `WantedBy=multi-user.target` | `systemctl enable` → tự chạy khi máy khởi động |

**Gia cố (sandbox).** Unit thêm các giới hạn để app có bị chiếm thì cũng hạn chế được thiệt hại:
- `NoNewPrivileges=yes`, `CapabilityBoundingSet=` (rỗng): không leo quyền được, kể cả qua chương trình setuid.
- `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`: toàn bộ hệ thống tệp chỉ đọc, không thấy `/home`, có `/tmp` riêng.
- `PrivateDevices`, `ProtectKernel*`, `ProtectControlGroups`, `ProtectClock`, `ProtectHostname`: không chạm được vào thiết bị, kernel, đồng hồ hay hostname.
- `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`, `RestrictNamespaces`, `RestrictSUIDSGID`, `LockPersonality`, `SystemCallArchitectures=native`: thu hẹp các system call được dùng.

> 📷 *Hình 3.1 — `systemctl status app`: `active (running)`, `enabled`, master gunicorn + 2 worker.*

## 3.3 Bí mật trong EnvironmentFile

Mã nguồn không chứa bí mật nào. Role `app` sinh ra hai file:

| File | Nội dung | Chủ : nhóm | Quyền |
|---|---|---|---|
| `/etc/todo-app/` (thư mục) | — | `root:todo` | `0750` |
| `/etc/todo-app/app.env` | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (lấy từ Ansible Vault) | `root:todo` | `0640` |
| `/etc/todo-app/secret.env` | `SECRET_KEY` (sinh một lần bằng `openssl rand -hex 32`) | `root:todo` | `0640` |

- Chỉ `root` được ghi và chỉ nhóm `todo` được đọc. User khác trên máy không đọc được, còn tiến trình app đọc được nhưng không sửa được.
- Thiếu `DB_PASSWORD` hoặc `SECRET_KEY` thì app dừng ngay khi khởi động, nên systemd báo `failed` rõ ràng thay vì app chạy với cấu hình sai.
- File cấu hình nằm ngoài thư mục code, nên `deploy.sh` (TV5) không ghi đè và gói backup web cũng không mang bí mật đi.

> 📷 *Hình 3.2 — `ls -l /etc/todo-app/`: `-rw-r----- root todo app.env`, `secret.env`; thử `cat` bằng user không thuộc nhóm `todo` → `Permission denied`.*

## 3.4 Trình diễn

**Đầu–cuối** (curl → NLB → Nginx → Flask → PostgreSQL):
```bash
U=https://app.linux.thanhdu.click; H='X-Requested-With: XMLHttpRequest'
curl -s $U/health                                                         # {"db":"up","status":"ok"}
curl -s -c c.txt -H "$H" -H 'Content-Type: application/json' \
     -d '{"username":"demo","password":"<mật khẩu>"}' $U/api/login
curl -s -b c.txt -H "$H" -H 'Content-Type: application/json' -d '{"title":"Demo đồ án"}' $U/api/todos
curl -s -b c.txt $U/api/todos                                             # thấy todo vừa thêm
```

> 📷 *Hình 3.3 — Kết quả các lệnh curl, và todo vừa thêm hiện trên giao diện web.*

**Tự khởi động lại khi sập:**
```bash
sudo systemctl kill -s KILL app.service        # giết master + worker bằng SIGKILL
journalctl -u app -n 20 --no-pager
```
Trong journal thấy lần lượt: `Main process exited, code=killed, status=9/KILL` → `Failed with result 'signal'` → `Scheduled restart job, restart counter is at 1` → `Started Todo app` → `Listening at: http://127.0.0.1:5000`. Sau khoảng 3 giây `/health` lại trả 200.

> 📷 *Hình 3.4 — journalctl cho thấy app bị kill và được systemd khởi động lại.*

**Chỉ nghe localhost:** `ss -tlnp | grep 5000` chỉ cho thấy `127.0.0.1:5000`.

> 📷 *Hình 3.5 — Output `ss -tlnp` cho cổng 5000 và 5432.*

## 3.5 Bằng chứng kiểm thử

| Kịch bản | Kết quả |
|---|---|
| `python3 -m pytest` (37 ca) trong container Ubuntu 22.04, PostgreSQL 14, schema từ `init.sql` | Đạt cả 37 ca: health, đăng ký/đăng nhập, CRUD, cách ly dữ liệu giữa hai user, CSRF, dữ liệu sai |
| Đăng nhập + thêm todo qua `https://app.linux.thanhdu.click` sau khi chạy `site.yml` | Đạt: request đi qua NLB → Nginx → Flask → PostgreSQL |
| `systemctl kill -s KILL app.service` → systemd khởi động lại | Chưa chạy trên AWS |
| Quyền `/etc/todo-app/*.env`; user ngoài nhóm `todo` đọc file | Chưa chụp trên AWS |

**Trạng thái bằng chứng:**
- Hai dòng đầu là kết quả lần triển khai ngày 2026-11-25 (`architecture.md` mục 11, v2.0).
- Hai dòng cuối và các ảnh 3.1–3.5 sẽ được bổ sung từ lần chạy trên VM của nhóm trước buổi demo.
