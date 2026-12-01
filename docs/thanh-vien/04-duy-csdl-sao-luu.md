# TV4 — Duy: CSDL & sao lưu

> Tiêu chí: **Sao lưu & khôi phục 20%**. Hướng dẫn cài đặt + 10 câu vấn đáp chi tiết: [`../role4-db-backup.md`](../role4-db-backup.md). Báo cáo: [`../report/04-csdl-sao-luu.md`](../report/04-csdl-sao-luu.md).

## 1. Vai trò trong một câu

Giữ **dữ liệu** an toàn: PostgreSQL chỉ nghe localhost với role ứng dụng quyền tối thiểu; sao lưu tự động mỗi đêm ra **3 nơi** (VM1 → VM2 → S3) và khôi phục được **có kiểm chứng toàn vẹn**.

> Lưu ý đề (mục 10.1): *bản sao lưu không khôi phục được khi demo → không có điểm Sao lưu*, dù script trông tốt đến đâu.

## 2. Đã làm gì

| File trong repo (Duy sở hữu) | Đặt trên máy | Ghi chú |
|---|---|---|
| `config/postgresql/10-lab.conf` | `/etc/postgresql/14/main/conf.d/10-lab.conf` | Nghe localhost, SCRAM, log kết nối |
| `config/postgresql/pg_hba.conf` | `/etc/postgresql/14/main/pg_hba.conf` | Ai được vào DB nào, từ đâu |
| `config/postgresql/init.sql` | (Ansible chạy 1 lần, chạy lại vẫn an toàn) | DB `appdb`, role `app_user`, bảng |
| `scripts/backup.sh` | VM1 `/opt/lab-toolkit/scripts/` | Sao lưu + rsync + retention |
| `scripts/restore.sh` | VM1 | Khôi phục + kiểm chứng toàn vẹn |
| `scripts/backup-offsite.sh` | VM2 | Kiểm sha256 + retention + đẩy S3 |
| `scripts/lib/backup-common.sh` | VM1 + VM2 `lib/` | log, alert, trap, retention, fingerprint |
| `config/backup/lab-backup.conf` | `/etc/lab-backup.conf` (`root 0600`) | Tham số; Ansible điền IP VM2, tên bucket |
| `config/systemd/lab-backup.{service,timer}` | VM1 | 02:00 hằng ngày |
| `config/systemd/lab-offsite.{service,timer}` | VM2 | 02:30 hằng ngày |

## 3. PostgreSQL — giải thích cấu hình

### `10-lab.conf`
```ini
listen_addresses = 'localhost'          # chỉ 127.0.0.1 và ::1 — ngoài máy không kết nối được
password_encryption = 'scram-sha-256'   # thay md5 (md5 dễ bị replay/tấn công từ điển hơn)
log_connections = on                    # ghi ai kết nối / ngắt kết nối → truy vết
log_disconnections = on
log_line_prefix = '%m [%p] %q%u@%d '    # thời gian, PID, user@database
```
Thư mục dữ liệu nằm trên ổ EBS `/data/pgdata` (cluster tạo bằng `pg_createcluster 14 main -d /data/pgdata`) → tách dữ liệu khỏi ổ hệ điều hành.

### `pg_hba.conf` — đọc từ trên xuống, dòng khớp đầu tiên thắng
```
local   all     postgres                 peer            # quản trị: chỉ user Linux "postgres" qua socket
host    appdb   app_user  127.0.0.1/32   scram-sha-256   # app: chỉ DB appdb, chỉ từ máy này, bắt buộc mật khẩu
host    appdb   app_user  ::1/128        scram-sha-256
local   all     all                      reject          # còn lại: từ chối tường minh
host    all     all       0.0.0.0/0      reject
host    all     all       ::/0           reject
```
`peer` = PostgreSQL hỏi kernel "process này của user Linux nào" → chỉ ai `sudo -u postgres` được mới là admin DB. **Phòng thủ chiều sâu**: lỡ ai đổi `listen_addresses` thì `pg_hba` vẫn chặn mọi IP ngoài localhost; ngoài ra SG/NACL/UFW đều không mở 5432.

### `init.sql` — đặc quyền tối thiểu
```sql
ALTER ROLE app_user WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION CONNECTION LIMIT 20 PASSWORD :'app_password';
CREATE DATABASE appdb OWNER postgres ...;         -- app_user KHÔNG sở hữu DB
REVOKE ALL ON DATABASE appdb FROM PUBLIC;
GRANT CONNECT, TEMPORARY ON DATABASE appdb TO app_user;
REVOKE ALL ON SCHEMA public FROM PUBLIC;          -- PG14 mặc định cho mọi người CREATE trong public → thu hồi
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES ... GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;   -- cả bảng tạo sau
```
→ `app_user` chỉ đọc/ghi dữ liệu; **không** tạo/xoá/sửa bảng, không vào DB khác. App bị chiếm thì kẻ tấn công cũng không `DROP TABLE` được. Mật khẩu truyền bằng `-v app_password=...` từ Ansible Vault, không nằm trong file. Chạy lại script không lỗi (`IF NOT EXISTS`, `\gexec` có điều kiện).

Bảng: `users` (username UNIQUE, password_hash) và `todos` (`user_id` khoá ngoại `ON DELETE CASCADE`, `title` có `CHECK` không rỗng).

## 4. Sao lưu — giải thích luồng

```
VM1 02:00  backup.sh
  1. kiểm tra dung lượng: cần (DB + web) × 2 + MIN_FREE_MB, thiếu → dừng, exit 1, cảnh báo
  2. pg_dump -Fc appdb  +  manifest.txt (mỗi bảng: số dòng + md5 nội dung)
  3. tar -czf lab-backup-YYYYMMDD-HHMMSS.tar.gz  (dump + manifest + /var/www)  → mv (nguyên tử) + .sha256
  4. rsync → rbackup@VM2  (key bị khoá rrsync -wo: chỉ GHI vào /backup/incoming)
  5. retention cục bộ: xoá bản > 7 ngày  — làm SAU rsync
VM2 02:30  backup-offsite.sh
  6. kiểm sha256 từng bản  → retention 7 ngày  → aws s3 sync (qua S3 Gateway Endpoint, quyền từ IAM role)
S3         lifecycle (Terraform) xoá object > 30 ngày
```

### `lab-backup.conf`
```bash
DB_NAME=appdb
WEB_DIR=/var/www            # nội dung web (giao diện app + trang status)
BACKUP_DIR=/data/backup     # trên ổ EBS dữ liệu
RETENTION_DAYS=7
MIN_FREE_MB=200             # chừa lại ít nhất 200 MB sau khi sao lưu
REMOTE=rbackup@10.0.2.20    # Ansible điền từ inventory
SSH_KEY=/root/.ssh/backup_ed25519
S3_BUCKET=...               # Ansible điền (chỉ dùng trên VM2)
```

### Những điểm thiết kế đáng nói
- **`pg_dump -Fc` thay vì copy thư mục dữ liệu**: copy file khi DB đang chạy cho bản không nhất quán; `pg_dump` chạy trong một snapshot transaction → nhất quán mà không phải dừng DB. `-Fc` đã nén và `pg_restore` chọn lọc được.
- **`mv` nguyên tử**: file nén được tạo trong thư mục tạm rồi `mv` (cùng filesystem) → không bao giờ có file `lab-backup-*` dở dang.
- **`umask 077`**: bản sao lưu chứa toàn bộ dữ liệu → chỉ root đọc được.
- **Retention sau rsync**: VM2 hỏng → script dừng trước bước retention → **không xoá bản cũ** khi chưa có bản mới ở nơi khác.
- **Retention tính theo phút**: `find -mmin +$((DAYS*1440))`, chính xác hơn `-mtime`.
- **`rrsync -wo`** (`authorized_keys` trên VM2):
  ```
  command="/usr/bin/rrsync -wo /backup/incoming",restrict ssh-ed25519 AAAA... root@web-app-db-01
  ```
  Key của VM1 chỉ chạy được rsync, chỉ **ghi**, chỉ trong `/backup/incoming`, cấm forward/PTY. VM1 bị chiếm (kể cả ransomware) cũng **không đọc/xoá được** bản sao cũ trên VM2.
- **Không có access key AWS trên máy**: VM2 ghi S3 bằng IAM instance profile (Terraform tạo).
- **3-2-1**: 3 bản (VM1, VM2, S3), 2 loại lưu trữ (EBS, S3), 1 bản off-site.

### systemd timer thay cron
```ini
[Timer]
OnCalendar=*-*-* 02:00:00   # VM2: 02:30 — đợi bản mới về tới
Persistent=true              # máy tắt lúc 02:00 → chạy bù ngay khi bật
```
Service: `Requires=postgresql.service` (DB phải chạy), `Nice=10` + `IOSchedulingPriority=7` (không làm chậm web). Log ở `journalctl -u lab-backup`, lịch xem bằng `systemctl list-timers`.

## 5. Khôi phục — `restore.sh`

```
chọn bản (mặc định mới nhất, -f FILE, -l liệt kê) → kiểm sha256 → hỏi xác nhận (-y bỏ qua)
→ giải nén → dừng app → dump trạng thái HIỆN TẠI ra pre-restore-*.dump (lỡ khôi phục nhầm còn quay lại)
→ dropdb --force + pg_restore --create → rsync web → tính lại fingerprint, so với manifest
→ khớp 100% mới báo "TOÀN VẸN OK" → bật lại app
```
`-c db|web|all` chọn phần cần khôi phục. File nén bị sửa → sha256 chặn **trước** khi đụng vào dữ liệu.

Quyền: chỉ Duy (profile `backup_source`) và Dự được sudo `restore.sh`. Hưng chạy được `backup.sh` nhưng **không** chạy được restore (ghi đè dữ liệu thật).

## 6. Kiểm tra / demo

```bash
ss -tlnp | grep 5432                                                   # 127.0.0.1:5432, [::1]:5432
sudo -u postgres psql -d appdb -c "SELECT id, title, done FROM todos ORDER BY id"
sudo touch -d '10 days ago' /data/backup/lab-backup-20000101-020000.tar.gz
sudo /opt/lab-toolkit/scripts/backup.sh && sudo ls -l /data/backup/         # bản mới có, bản cũ bị xoá
ssh lp-backup 'sudo ls -l /backup/incoming'
sudo -u postgres psql -d appdb -c "DELETE FROM todos"                  # phá dữ liệu
sudo /opt/lab-toolkit/scripts/restore.sh                                # → TOÀN VẸN OK
```
Thử quyền tối thiểu: đăng nhập bằng `app_user` rồi `CREATE TABLE x(i int);` → `permission denied for schema public`.

## 7. Vấn đáp (tóm tắt — đầy đủ ở `role4-db-backup.md` mục 5)

1. **2 giờ sáng đĩa đầy thì sao?** Kiểm tra trước khi ghi → dừng, exit 1, unit `failed`, mail cảnh báo; đầy giữa chừng thì `set -e` + `trap` dừng và dọn thư mục tạm.
2. **Chứng minh toàn vẹn thế nào?** Manifest số dòng + md5 từng bảng lúc sao lưu, so lại sau khôi phục; thêm sha256 cả file nén.
3. **`set -Eeuo pipefail` cứu ở đâu?** `pg_dump` lỗi (DB tắt) → dừng ngay, không tạo bản rỗng để rồi retention xoá mất bản tốt.
4. **Vì sao cần `pg_hba.conf` khi đã `listen_addresses='localhost'`?** Phòng thủ chiều sâu + giới hạn `app_user` chỉ vào `appdb`.
5. **Khôi phục ngay trước mặt GV từ bản cũ hơn?** `restore.sh -l` để liệt kê, `restore.sh -f /data/backup/lab-backup-<thời điểm>.tar.gz`.
