# TV3 — Ứng dụng & systemd: demo và vấn đáp

> Người phụ trách: Đăng (TV3). Báo cáo: [`report/03-ung-dung-systemd.md`](report/03-ung-dung-systemd.md).
> Code app ban đầu do Dự dựng sẵn (PR #5) để không chặn tiến độ. TV3 sở hữu, bảo trì và bảo vệ phần này.

## 1. Bản đồ file

| File | Nội dung |
|---|---|
| `app/todo/__init__.py` | `create_app()`: đọc cấu hình từ biến môi trường, cookie phiên, ProxyFix, chống CSRF, `/health`, xử lý lỗi |
| `app/todo/db.py` | Kết nối PostgreSQL theo từng request (`flask.g`), hàm `query()` có tham số `%s` |
| `app/todo/auth.py` | `/api/register`, `/api/login`, `/api/logout`, `/api/me`; decorator `login_required` |
| `app/todo/todos.py` | CRUD `/api/todos`; mọi câu SQL đều lọc theo `user_id` |
| `app/todo/manage.py` | Lệnh `set-password` (Ansible dùng để tạo tài khoản `demo`); mật khẩu đọc từ stdin |
| `app/static/` | Giao diện (Nginx tự phục vụ); chỉ dùng `textContent` |
| `app/tests/test_app.py` | 37 ca test với PostgreSQL thật |
| `config/systemd/app.service` | Unit systemd |
| `ansible/roles/app/` | Cài gói apt, user `todo`, chép code, sinh `/etc/todo-app/*.env`, bật unit, đợi `/health`, tạo tài khoản demo |

Đường dẫn trên VM1:
- `/opt/todo-app/todo/`: code, chủ `root`, quyền `755`.
- `/etc/todo-app/{app,secret}.env`: cấu hình, `root:todo 0640`.
- `/var/www/app/`: giao diện.
- `/etc/systemd/system/app.service`: unit.

## 2. Kịch bản demo (phút 2–5)

Chuẩn bị:
- Bật NAT + NLB, chạy `site.yml`.
- Xin Dự mật khẩu tài khoản `demo` (nằm trong vault).
- Thành viên `dang` phải có trong `members.yml`. Gửi Dự SSH key + WireGuard key theo `ssh-access.md`.

```bash
# --- Từ máy cá nhân: đầu–cuối qua NLB → Nginx → Flask → PostgreSQL ---
U=https://app.linux.thanhdu.click; H='X-Requested-With: XMLHttpRequest'; J='Content-Type: application/json'
curl -sI http://app.linux.thanhdu.click | head -3            # 301 → https
curl -s $U/health                                             # {"db":"up","status":"ok"}
curl -s -c /tmp/c -H "$H" -H "$J" -d '{"username":"demo","password":"<mk>"}' $U/api/login
curl -s -b /tmp/c -H "$H" -H "$J" -d '{"title":"Demo trước hội đồng"}' $U/api/todos   # GHI → 201
curl -s -b /tmp/c $U/api/todos                                # ĐỌC → thấy todo vừa thêm
# (mở trình duyệt cùng địa chỉ, đăng nhập demo → thấy todo)

# --- Trên VM1: ssh lp-web1 ---
systemctl status app --no-pager            # active (running) + enabled; master + 2 worker
systemctl is-enabled app                   # enabled
ss -tlnp | grep -E ':5000|:5432'           # chỉ 127.0.0.1
sudo systemctl kill -s KILL app.service    # mô phỏng sập
sleep 4; systemctl status app --no-pager   # đã chạy lại, PID mới
journalctl -u app -n 20 --no-pager         # code=killed, status=9/KILL → Scheduled restart job → Started
curl -s http://127.0.0.1:5000/health       # lại ok
```

Câu nên nói khi kill: *"SIGKILL không bắt được nên app chết ngay. Systemd coi đây là thoát bất thường, và vì có `Restart=on-failure` nên sau `RestartSec=3` giây nó khởi động lại. Nếu em dùng `systemctl stop` thì systemd coi là dừng có chủ đích nên sẽ không chạy lại."*

## 3. Câu hỏi vấn đáp (kèm ý trả lời)

**Luồng & kiến trúc**

1. **Một request `POST /api/todos` đi qua những đâu?**
   1. Trình duyệt gửi tới NLB (TCP 443, NLB không giải mã).
   2. Nginx trên VM1 giải mã TLS, khớp `location /api/` và `proxy_pass` tới `127.0.0.1:5000`, kèm các header `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`.
   3. Gunicorn chuyển request cho một worker Flask.
   4. Flask lần lượt chạy `csrf_guard` → `login_required` (đọc cookie phiên, tra bảng `users`) → `INSERT INTO todos ... RETURNING` qua psycopg2 tới `127.0.0.1:5432` bằng `app_user`, rồi commit.
   5. Flask trả JSON `201`, Nginx chuyển về cho client.
2. **Vì sao Flask chỉ nghe `127.0.0.1`?** Chỉ Nginx trên cùng máy cần gọi app. Nghe `0.0.0.0` thì người ta có thể đi vòng qua Nginx, tức là bỏ qua TLS, giới hạn tần suất và header. Đây là phòng thủ nhiều lớp: dù SG/UFW có mở nhầm thì cổng 5000 vẫn không ra được ngoài.
3. **Gunicorn là gì, sao không dùng `flask run`?** `flask run` là server dành cho phát triển: một tiến trình, không bền, chính Flask cảnh báo không dùng cho production. Gunicorn là WSGI server có tiến trình master quản lý nhiều worker; worker chết thì master sinh lại.
4. **Kill một worker và kill master khác nhau thế nào?** Kill worker thì **gunicorn master** tự sinh worker mới, systemd không hay biết. Kill master (hoặc `systemctl kill`, giết cả cgroup) thì **systemd** khởi động lại cả dịch vụ.

**systemd**

5. **`Restart=on-failure` khác `Restart=always` thế nào?** `on-failure` chạy lại khi mã thoát khác 0, khi chết vì tín hiệu bất thường, timeout hoặc watchdog. `always` chạy lại cả khi app thoát bình thường (mã 0). App web không bao giờ tự thoát với mã 0, nên `on-failure` đủ dùng mà vẫn tôn trọng việc dừng có chủ đích.
6. **App crash liên tục thì sao?** Mặc định systemd chỉ cho khởi động tối đa 5 lần trong 10 giây (`StartLimitBurst`/`StartLimitIntervalSec`). Vượt ngưỡng thì unit chuyển sang `failed` và thôi thử. Với `RestartSec=3` thì 10 giây chỉ có khoảng 3 lần nên không chạm ngưỡng. Lúc đó health-check của TV5 sẽ thấy `app.service` lỗi và gửi mail.
7. **`After=` khác `Wants=` thế nào?** `After=` chỉ quy định **thứ tự** khởi động. `Wants=` là **kéo theo** (khởi động app thì khởi động luôn PostgreSQL), nhưng PostgreSQL lỗi cũng không chặn app. `Requires=` thì chặt hơn: PostgreSQL dừng thì app bị dừng theo. Nhóm chọn `Wants=` để app vẫn sống và trả 503 có ý nghĩa.
8. **Log đi đâu?** Gunicorn ghi access log và error log ra stdout/stderr. Systemd bắt hai luồng này vào journald, xem bằng `journalctl -u app` (thêm `-f` để theo dõi trực tiếp, `--since "10 min ago"` để lọc thời gian). Journald tự xoay vòng theo dung lượng, nên app không cần tự quản file log.
9. **`enable` khác `start` thế nào?** `start` chạy ngay bây giờ. `enable` tạo symlink vào `multi-user.target.wants/` để tự chạy khi máy khởi động. Demo cần thấy cả `active` lẫn `enabled`.
10. **Vì sao cần `daemon-reload`?** Sửa file unit xong, systemd vẫn giữ bản cũ trong bộ nhớ. `daemon-reload` bắt systemd đọc lại.
11. **`ProtectSystem=strict` làm gì?** Gắn toàn bộ hệ thống tệp ở chế độ chỉ đọc đối với tiến trình app (trừ `/dev`, `/proc`, `/sys` và `/tmp` riêng của `PrivateTmp`). App bị chiếm cũng không ghi được backdoor vào `/etc` hay `/usr`. Kiểm tra mức gia cố bằng `systemd-analyze security app.service`.

**Bí mật & quyền**

12. **Vì sao EnvironmentFile là `root:todo 0640` chứ không phải `todo:todo 0600`?**
    - Chủ là `root` nên app **không sửa được** file cấu hình của chính nó. Với `todo:todo 0600`, app bị chiếm có thể ghi đè file cấu hình.
    - Systemd (chạy bằng root) đọc EnvironmentFile **trước khi** hạ quyền xuống `todo`, rồi truyền giá trị vào môi trường của tiến trình. Vì vậy app thực ra không cần quyền đọc file. Quyền đọc của nhóm `todo` chỉ để tiện khi chạy lệnh thủ công bằng user `todo`.
    - Muốn chặt nhất thì dùng `root:root 0600`, app vẫn chạy bình thường.
    - User khác trên máy không có quyền gì với file này.
13. **Biến môi trường có an toàn tuyệt đối không?** Không. Root và chính tiến trình đó đọc được `/proc/<pid>/environ`. Nhưng so với hard-code thì tốt hơn hẳn: bí mật không nằm trong git, không nằm trong gói backup web, và đổi mật khẩu không phải sửa code. Muốn mạnh hơn thì dùng `LoadCredential=` của systemd hoặc một secret manager.
14. **Vì sao `SECRET_KEY` sinh trên máy chứ không để trong vault?** Key này dùng để ký cookie phiên. Sinh một lần bằng `openssl rand -hex 32`, không rời khỏi máy và không cần ai biết. Đổi key thì mọi người bị đăng xuất, nên role chỉ tạo khi file chưa tồn tại (`creates:`).

**Bảo mật app**

15. **Chống SQL injection thế nào? Sao vẫn có f-string trong SQL?** Mọi giá trị đi qua `%s` + tham số, psycopg2 tự escape. Phần f-string chỉ ghép **tên cột cố định viết trong code** (`COLUMNS`, `"title = %s"`), không bao giờ ghép dữ liệu người dùng.
16. **Mật khẩu người dùng lưu thế nào?** `generate_password_hash` của werkzeug: pbkdf2-sha256 với salt ngẫu nhiên và nhiều vòng lặp. Lộ DB thì cũng không đọc ngược ra mật khẩu, và hai người trùng mật khẩu vẫn ra hash khác nhau.
17. **`_DUMMY_HASH` để làm gì?** User không tồn tại mà trả lời ngay thì nhanh hơn user có thật (vì không phải tính hash). Kẻ tấn công đo thời gian là biết tên nào có tồn tại. Luôn so với một hash (thật hoặc giả) thì thời gian trả lời như nhau.
18. **Chống CSRF bằng `X-Requested-With` hoạt động ra sao?** Trang lạ dùng form HTML không thể đặt header tuỳ ý. Còn dùng `fetch` với header tuỳ ý sang domain khác thì trình duyệt phải gửi CORS preflight trước, mà app không trả header CORS nên trình duyệt chặn. Thêm `SameSite=Lax` thì cookie cũng không đi kèm POST từ trang khác.
19. **User A có xem được todo của user B không?** Không. Mọi câu SQL đều có `AND user_id = %s` lấy từ phiên. Đoán `id` của B thì nhận 404, không phải 403, nên cũng không lộ việc todo đó tồn tại.
20. **ProxyFix `x_for=1` nghĩa là gì?** Tin đúng **một** giá trị cuối trong `X-Forwarded-For`, chính là giá trị Nginx thêm vào. Client tự chèn `X-Forwarded-For: 1.2.3.4` thì giá trị đó nằm ở đầu chuỗi và bị bỏ qua.

**CSDL (liên quan app)**

21. **Vì sao app không tự tạo bảng?** Theo nguyên tắc đặc quyền tối thiểu, `app_user` chỉ có `SELECT/INSERT/UPDATE/DELETE`. App bị chiếm cũng không `DROP TABLE` hay sửa schema được. Schema do `init.sql` (chạy bằng `postgres`) quản lý.
22. **`/health` kiểm tra gì, ai dùng?** Chạy `SELECT 1` tới DB, trả 200 hoặc 503. Có 3 nơi dùng: NLB health check (qua `default_server` của Nginx), trang `status.*` và `healthcheck.sh` của TV5 (VM1 gọi trực tiếp, VM2 gọi chéo).
23. **Lúc restore DB thì app ra sao?** `restore.sh` của TV4 đọc `APP_SERVICE=app.service` trong `/etc/lab-backup.conf`, dừng app để không còn kết nối giữ DB, `dropdb` rồi `pg_restore`, xong bật lại app (đặt trong `trap EXIT` nên lỗi giữa chừng vẫn bật lại).
