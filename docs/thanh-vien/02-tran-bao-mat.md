# TV2 — Trân: Reverse proxy & bảo mật host

> Tiêu chí: **Bảo mật 20%**. Kết quả Lynis: [`../lynis.md`](../lynis.md).

## 1. Vai trò trong một câu

Đứng ở **cửa vào** của hệ thống: Nginx nhận mọi request (TLS, 2 virtual host, chuyển tiếp tới Flask), và **gia cố từng máy** — tường lửa, SSH, fail2ban, auditd, kernel — rồi đo bằng Lynis.

## 2. Đã làm gì

| File trong repo (Trân sở hữu) | Đặt trên máy | Role cài |
|---|---|---|
| `config/nginx/app.conf.j2` | `/etc/nginx/sites-available/app.linux.thanhdu.click.conf` | `nginx` |
| `config/nginx/status.conf.j2`, `status.html.j2` | vhost `status…` + `/var/www/role2-status/index.html` | `nginx` |
| `config/nginx/default.conf.j2` | `/etc/nginx/sites-available/_default.conf` | `nginx` |
| `config/nginx/hardening.conf.j2` | `/etc/nginx/conf.d/role2-hardening.conf` | `nginx` |
| `config/ufw/rules.yml` | luật UFW trên cả 3 máy | `firewall` |
| `config/ssh/sshd-hardening.conf`, `sshd-private.conf`, `issue.net` | `/etc/ssh/sshd_config.d/`, `/etc/issue.net` | `ssh_hardening` |
| `config/fail2ban/role2-sshd.local`, `role2-nginx.local` | `/etc/fail2ban/jail.d/` | `fail2ban` |
| `config/audit/role2-identity.rules` | `/etc/audit/rules.d/` | `auditd` |
| `config/sysctl/99-role2-hardening.conf` | `/etc/sysctl.d/` | `os_hardening` |
| `config/modprobe/role2-blacklist.conf` | `/etc/modprobe.d/` | `os_hardening` |

## 3. Nginx — giải thích cấu hình

Nginx có **3 nhóm server**: vhost app, vhost status, và server mặc định.

### 3.1 Vhost app (`app.conf.j2`)

```nginx
limit_req_zone $binary_remote_addr zone=app_login:10m rate=10r/m;
```
Mỗi IP tối đa **10 lần đăng nhập/đăng ký mỗi phút** (vùng nhớ 10 MB lưu bộ đếm theo IP). Chống dò mật khẩu và tạo tài khoản hàng loạt ở **tầng web** (fail2ban lo tầng SSH).

```nginx
server {
    listen 443 ssl;
    ssl_certificate     /etc/ssl/...;     # Let's Encrypt (domain thật) hoặc tự ký (*.lab.local)
    server_name app.linux.thanhdu.click;
    root /var/www/app;                    # giao diện tĩnh (HTML/JS/CSS) do role app chép vào
```

```nginx
    proxy_set_header Host $host;                                    # tên miền khách gõ
    proxy_set_header X-Real-IP $remote_addr;                        # IP thật của khách
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;    # chuỗi IP qua các proxy
    proxy_set_header X-Forwarded-Proto $scheme;                     # khách vào bằng https
```
Không có các header này, Flask chỉ thấy request đến từ `127.0.0.1` qua `http` → log sai IP, cookie `Secure` không hoạt động. Phía Flask dùng `ProxyFix(x_for=1, x_proto=1)` để đọc lại (xem file của Đăng).

```nginx
    location /          { try_files $uri $uri/ /index.html; }   # file tĩnh: Nginx tự trả, không qua Flask
    location /api/      { proxy_pass http://127.0.0.1:5000; }   # API → Flask (chỉ nghe localhost)
    location ~ ^/api/(login|register)$ {
        limit_req zone=app_login burst=5 nodelay;               # cho dồn 5 request, vượt → 429
        limit_req_status 429;
        proxy_pass http://127.0.0.1:5000;
    }
    location = /health  { proxy_pass http://127.0.0.1:5000; }
}
server { listen 80; server_name app...; return 301 https://app...$request_uri; }   # HTTP → HTTPS
```

### 3.2 Vhost status (`status.conf.j2`)
Trang tĩnh giới thiệu hệ thống; ô "Trạng thái ứng dụng" gọi `/health` **cùng tên miền** — Nginx chuyển sang Flask nên không cần CORS. Đây là **virtual host thứ hai** đề yêu cầu (≥ 2 vhost trên cùng web server).

### 3.3 Server mặc định (`default.conf.j2`)
Nhận request có `Host` không khớp vhost nào — bot quét theo IP, và **health check của NLB** (Host = IP của VM1).
```nginx
server { listen 80  default_server; return 444; }      # 444 = đóng kết nối, không trả gì
server { listen 443 ssl default_server;
    location = /health { proxy_pass http://127.0.0.1:5000/health; }   # NLB hỏi app thật: app/DB chết → target unhealthy
    location /         { return 444; } }
```
Không lộ cho bot biết máy đang chạy vhost nào.

### 3.4 Gia cố chung (`hardening.conf.j2`, khối `http` — áp cho mọi vhost)

| Dòng | Tác dụng |
|---|---|
| `server_tokens off` | Không lộ phiên bản Nginx ở header `Server` và trang lỗi |
| `ssl_session_tickets off` | Khoá ticket TLS không bao giờ xoay vòng → tắt, dùng session cache phía server |
| `X-Content-Type-Options nosniff` | Trình duyệt không đoán kiểu file (chống chạy file upload như script) |
| `X-Frame-Options DENY` | Không cho trang khác nhúng site vào iframe (chống clickjacking) |
| `Referrer-Policy strict-origin-when-cross-origin` | Không gửi đường dẫn đầy đủ sang site khác |
| `Strict-Transport-Security` | **Chỉ khi dùng Let's Encrypt**: trình duyệt luôn dùng HTTPS. Không bật với cert tự ký vì trình duyệt sẽ chặn hẳn |
| `ssl_protocols TLSv1.2 TLSv1.3` (sửa trong `nginx.conf`) | Tắt TLS 1.0/1.1 cũ |

### 3.5 TLS — tự ký hay Let's Encrypt
- `nginx_tls_mode: auto`: tên miền `*.lab.local` → **tự ký** bằng `openssl` (đúng mục 6 của đề: VM lab không có tên miền công khai nên ACME không xác thực được); tên miền thật `*.linux.thanhdu.click` → **Let's Encrypt**.
- Let's Encrypt xác thực bằng **DNS** (bản ghi TXT trên Route 53), certbot chạy trên máy chạy Ansible → VM1 không cần mở thêm gì cho ACME. Private key không nằm trong repo.
- Báo cáo phải nêu được lập luận "vì sao tự ký trong lab" (đề cho điểm thưởng).

## 4. UFW (`config/ufw/rules.yml`)

Mặc định mọi máy: **deny incoming, allow outgoing, deny routed**. Chỉ mở:

| Máy | Cổng | Từ | Lý do |
|---|---|---|---|
| Bastion | UDP 51820 | mọi nơi | WireGuard — không có khoá thì không trả lời |
| Bastion | 22 | `10.8.0.0/24` (VPN), `admin_cidrs` | SSH của nhóm; dự phòng |
| VM1 | 22 | `10.0.1.10` (Bastion) | Quản trị chỉ qua Bastion |
| VM1 | 80, 443 | mọi nơi | NLB giữ IP khách → không giới hạn được nguồn; 443 còn cho health-check chéo từ VM2 |
| VM2 | 22 | `10.0.1.10`, `10.0.2.10` | Bastion + rsync backup từ VM1 |

Cổng 5000/5432 **không mở** — Flask và PostgreSQL chỉ nghe `127.0.0.1`. Kẻ tấn công lợi dụng được gì từ mỗi cổng: 22 → dò mật khẩu (đã tắt mật khẩu + fail2ban); 80/443 → tấn công web (rate-limit, header bảo mật, fail2ban nginx).

## 5. SSH (`sshd-hardening.conf`)

| Dòng | Ngăn chặn điều gì |
|---|---|
| `PermitRootLogin no` | Không ai vào thẳng root; mọi việc qua user riêng + sudo → có dấu vết ai làm gì |
| `PasswordAuthentication no`, `KbdInteractiveAuthentication no` | Chỉ dùng khoá → dò mật khẩu vô ích |
| `AllowUsers ...` (Ansible sinh từ `members.yml`, khác nhau mỗi máy) | Chỉ thành viên có quyền trên máy đó mới vào được |
| `MaxAuthTries 3` | Mỗi kết nối thử tối đa 3 khoá |
| `LogLevel VERBOSE` | Log ghi fingerprint khoá đã đăng nhập → biết chính xác **ai** vào |
| `X11Forwarding no`, `AllowAgentForwarding no` | Không mở kênh phụ có thể bị lợi dụng |
| `ClientAliveInterval 300`, `ClientAliveCountMax 2` | Phiên treo bị ngắt sau ~10 phút |
| `Banner /etc/issue.net` | Cảnh báo pháp lý trước khi đăng nhập |
| `AllowTcpForwarding no` (chỉ VM1/VM2) | Không ai dùng VM1/VM2 làm trạm trung chuyển. **Bastion giữ bật** vì ProxyJump cần |

Đánh đổi: không đổi cổng 22 (đổi cổng chỉ giảm log rác, không tăng bảo mật thật khi đã tắt mật khẩu); chọn `AllowUsers` thay thế — đề yêu cầu ít nhất một trong hai.

## 6. fail2ban

```ini
[sshd]                      # role2-sshd.local
enabled = true
backend = systemd           # đọc journald, không đọc file auth.log
journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd   # Ubuntu tên unit là ssh.service (mặc định fail2ban tìm sshd.service → không thấy log)
maxretry = 5                # 5 lần sai
findtime = 10m              # trong 10 phút
bantime  = 10m              # → chặn IP 10 phút
```
```ini
[nginx-botsearch]           # role2-nginx.local — bot dò /wp-admin, /phpmyadmin...
logpath = /var/log/nginx/access.log /var/log/nginx/error.log
maxretry = 3   bantime = 1h
```
`ignoreip` (role sinh ra): `127.0.0.1`, `::1`, và trên VM1/VM2 thêm `10.0.1.10` (Bastion) — nếu không, một người gõ sai khoá trên Bastion làm **cả nhóm** bị chặn khỏi VM1.

## 7. auditd (`role2-identity.rules`)

```
-w /etc/passwd -p rwa -k role2_passwd
-w /etc/shadow -p rwa -k role2_shadow
```
`-w` theo dõi file; `-p rwa` ghi lại khi **đọc** (r), **ghi** (w), **đổi thuộc tính** (a); `-k` gắn nhãn để tìm. Xem: `sudo ausearch -k role2_shadow -i` → thấy `auid` (user đăng nhập gốc, kể cả khi đã sudo), lệnh (`exe`), thời gian.

## 8. Kernel (`sysctl`, `modprobe`)

- `kernel.kptr_restrict=2`, `dmesg_restrict=1`: user thường không đọc được địa chỉ kernel/nhật ký kernel (thông tin giúp khai thác lỗ hổng).
- `accept_redirects=0`, `send_redirects=0`: không ai đổi đường đi của máy bằng gói ICMP redirect giả.
- `log_martians=1`: ghi log gói có địa chỉ nguồn vô lý (dấu hiệu giả mạo).
- `fs.protected_fifos/regular=2`: chặn lừa root mở file giả trong `/tmp`.
- Blacklist `dccp sctp rds tipc usb-storage`: giao thức ít dùng, từng có lỗ hổng; EC2 không có USB.

## 9. Lynis

| Máy | Trước | Sau |
|---|---|---|
| bastion-01 | 61 | 70 |
| web-app-db-01 | 65 | 76 |
| backup-01 | 61 | 71 |

Khắc phục ≥ 3 mục (FIRE-4512 tường lửa, SSH-7408 SSH, KRNL-6000 kernel, …) — chi tiết từng mục ở [`../lynis.md`](../lynis.md).

## 10. Kiểm tra / demo

```bash
curl -sk -H 'Host: status.linux.thanhdu.click' https://10.0.2.10/ | head   # từ VM2
curl -sI -H 'Host: app.linux.thanhdu.click' http://127.0.0.1/             # trên VM1: 301 (từ VM2 cổng 80 bị SG chặn)
sudo ufw status verbose
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'
sudo fail2ban-client status sshd
sudo cat /etc/shadow >/dev/null; sudo ausearch -k role2_shadow -i --start recent
```

## 11. Vấn đáp

1. **Một request đi qua Nginx thế nào?** NLB → `:443` → Nginx chọn server theo SNI/`Host` → `location` khớp → file tĩnh trả ngay, `/api/` chuyển `proxy_pass` tới `127.0.0.1:5000` kèm 4 header.
2. **Vì sao `return 444` mà không 404?** 404 vẫn trả lời (bot biết có web server); 444 đóng kết nối, không lộ gì.
3. **fail2ban ban bằng cách nào?** Đọc journald, đếm dòng khớp regex theo IP, vượt `maxretry` trong `findtime` → thêm luật chặn IP vào firewall trong `bantime`.
4. **auditd khác log thường?** Ghi ở tầng kernel (syscall), user không tắt/sửa được từ ứng dụng; có `auid` biết người thật đằng sau `sudo`.
5. **Vì sao HSTS chỉ bật với Let's Encrypt?** Với cert tự ký + HSTS, trình duyệt không cho bấm "vẫn tiếp tục" → khoá luôn người dùng ngoài.
