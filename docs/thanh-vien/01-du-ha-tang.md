# TV1 — Dự: Hạ tầng AWS (Terraform + Ansible)

> Tiêu chí: **Hệ thống chạy được 30%** (cùng Đăng). Chi tiết bảng SG/NACL/route: [`../architecture.md`](../architecture.md).

## 1. Vai trò trong một câu

Dựng **toàn bộ máy và mạng** trên AWS bằng Terraform, rồi dùng Ansible **cài đặt và cấu hình** mọi thứ trên 3 máy — kể cả cài file cấu hình/script của 4 thành viên còn lại lên đúng chỗ, đúng quyền.

Phân lớp công cụ (câu hỏi vấn đáp hay gặp):

| Công cụ | Lo phần nào | Ví dụ |
|---|---|---|
| **Terraform** | Tài nguyên AWS (thứ có giá tiền, có ID) | VPC, subnet, SG, NACL, EC2, EBS, NLB, S3, IAM |
| **Ansible** | Trạng thái bên trong máy | user, sudo, gói, file cấu hình, service, timer |
| **Bash** (Duy, Hưng) | Việc vận hành lặp lại hằng ngày | backup, restore, deploy, health-check |

Ansible không dùng để deploy hằng ngày vì đề yêu cầu bộ công cụ Bash có menu (mục 5) — Ansible dựng nền, Bash vận hành.

## 2. Đã làm gì

| Phần | File trong repo | Kết quả trên AWS / trên máy |
|---|---|---|
| State Terraform | `terraform/bootstrap/` | S3 bucket chứa tfstate: versioning, mã hoá, chặn public, `prevent_destroy` |
| Tài nguyên sống lâu | `terraform/environments/shared/` + `modules/s3`, `modules/iam` | Bucket backup S3 (lifecycle 30 ngày) + IAM role cho VM2 ghi vào bucket |
| Môi trường lab | `terraform/environments/lab/` + `modules/vpc`, `nacl`, `security-group`, `ec2`, `nlb`, `route53` | VPC, 2 subnet, NAT, NLB, 3 EC2 + EBS, DNS, **sinh `ansible/inventory/hosts.ini`** |
| Inventory + biến | `ansible/inventory/`, `ansible/group_vars/` | Nhóm `bastion`, `web`, `backup`, `private`; bí mật trong `vault.yml` (mã hoá) |
| Thành viên | `ansible/group_vars/all/members.yml` | User, SSH key, sudo, VPN của cả nhóm — **một nguồn duy nhất** |
| Roles | `ansible/roles/*` | `common`, `storage`, `wireguard`, và phần triển khai của `os_hardening`, `ssh_hardening`, `auditd`, `firewall`, `fail2ban`, `nginx`, `postgresql`, `app`, `backup`, `toolkit` |
| Điều phối | `ansible/site.yml` | Thứ tự chạy các role |

## 3. Terraform — giải thích cấu trúc

```
terraform/
├── bootstrap/            # chạy 1 lần: tạo bucket chứa state (con gà – quả trứng)
├── modules/              # mỗi module = 1 dịch vụ AWS, tái sử dụng được
│   ├── vpc  nacl  security-group  ec2  nlb  route53  s3  iam
└── environments/
    ├── shared/           # sống lâu: bucket backup + IAM — KHÔNG destroy
    └── lab/              # dựng/huỷ được: mạng, máy, NLB; đọc shared qua terraform_remote_state
```

- **Vì sao bootstrap tách riêng?** Terraform cần sẵn một bucket để lưu state *trước khi* quản lý bất cứ thứ gì — bucket đó không thể nằm trong chính state nó lưu. Mất state → Terraform "quên" tài nguyên đang có, lần apply sau tạo trùng; vì vậy bucket bật versioning (quay lại bản cũ) và `prevent_destroy`.
- **Vì sao tách `shared` và `lab`?** `terraform destroy` môi trường `lab` cho tiết kiệm thì **bản sao lưu trên S3 vẫn còn** (nằm ở `shared`). Đây là lý do backup off-site có ý nghĩa.
- **Partial backend**: `backend.tf` không ghi cứng tên bucket; truyền lúc `terraform init -backend-config=...` → cùng code dùng được cho tài khoản AWS khác.
- **Bật/tắt theo chi phí** (`terraform.tfvars`):
  ```hcl
  enable_nat = false   # NAT Gateway ~0.059 USD/giờ — bật khi cần apt / gửi mail
  enable_nlb = false   # NLB ~0.025 USD/giờ — bật khi demo web qua domain
  admin_cidrs = [...]  # dải IP được SSH thẳng vào Bastion (dự phòng khi VPN hỏng)
  ```
  Tắt NAT: web vẫn chạy (NLB đi vào không cần NAT), SSH vẫn được, backup VM1→VM2 vẫn chạy (cùng subnet), VM2→S3 vẫn chạy (qua **S3 Gateway Endpoint**, không qua NAT). Không chạy: `apt`, gửi mail SMTP.
- **`inventory.tf`** sinh `ansible/inventory/hosts.ini` từ output (IP, volume ID, tên bucket, domain) → Ansible luôn khớp hạ tầng thật, không ai sửa tay.

### Mạng — 3 lớp tường lửa

| Lớp | Ở đâu | Có trạng thái? | Dùng để |
|---|---|---|---|
| **NACL** | Cửa subnet | Không (stateless) → phải mở cả chiều về, dải ephemeral 1024–65535 | Chặn thô theo subnet |
| **Security Group** | Card mạng từng máy | Có (stateful) → chỉ cần mở chiều đi | Cho phép theo **SG nguồn** (vd `sg-vm1` chỉ nhận 80/443 từ `sg-nlb`) |
| **UFW** | Trong hệ điều hành | Có | Yêu cầu của đề; lớp cuối nếu AWS cấu hình sai |

- **Route table**: public subnet ra Internet qua IGW; private subnet ra qua NAT (khi bật) và có route tới S3 Gateway Endpoint. Hai subnet nói chuyện được với nhau nhờ route `local` của VPC (tự có).
- **Vì sao `nacl-private` phải mở 80/443 từ `0.0.0.0/0`?** NLB chuyển tiếp **giữ nguyên IP client** — gói tới VM1 có IP nguồn là IP người dùng trên Internet, không phải IP của NLB.
- **Cổng 5000 và 5432 không có trong SG nào** — hai dịch vụ này chỉ nghe localhost.
- **NLB thay ALB**: ALB bắt buộc 2 AZ, phải đưa chứng chỉ vào ACM và làm mất IP client (fail2ban/log Nginx thấy IP của ALB). NLB passthrough TCP → Nginx tự lo TLS, thấy IP thật.

## 4. Ansible — giải thích

### `site.yml` — vì sao thứ tự này

```
common → os_hardening, ssh_hardening, auditd, firewall → storage → postgresql → app → backup
       → wireguard (bastion) → nginx → toolkit → fail2ban (CUỐI CÙNG)
```

- `common` trước `ssh_hardening`: `AllowUsers` chỉ được chứa user đã tồn tại, nếu không sẽ tự khoá mình ngoài.
- `storage` trước `postgresql`: dữ liệu DB nằm trên `/data` (ổ EBS).
- `postgresql` trước `app`: app cần bảng do `init.sql` tạo.
- `backup` chạy **cùng lúc** trên VM1 + VM2: VM2 cần public key mà VM1 vừa sinh.
- `toolkit` sau `nginx`/`app`/`backup`: health-check kiểm tra các dịch vụ đó; script dùng chung thư mục `/opt/lab-toolkit/scripts`.
- `fail2ban` cuối cùng: jail đọc file log của dịch vụ (nginx…) — chạy trước khi có log thì fail2ban không khởi động được.
- Tag `users`: `ansible-playbook site.yml --tags users` chỉ chạy phần thêm/bớt thành viên (nhanh).

### `members.yml` + role `common` — quản lý người dùng

Một mục trong `members.yml`:

```yaml
- name: hung                      # user Linux
  ssh_key: "ssh-ed25519 AAAA..."  # chỉ đăng nhập bằng key (PasswordAuthentication no)
  wireguard: { ip: 10.8.0.4, public_key: "..." }   # có → được vào VPN
  access:
    bastion: login                # chỉ đi qua Bastion
    web: [nginx_deploy, healthcheck, backup_run]   # sudo giới hạn theo profile
    backup: [healthcheck]
```

- `full` = sudo đầy đủ **có nhập mật khẩu** (hash trong vault); `login` = chỉ đăng nhập; danh sách = **sudo giới hạn**, mỗi profile định nghĩa trong `roles/common/defaults/main.yml` thành một dòng sudoers liệt kê đúng lệnh (đường dẫn tuyệt đối).
- Không cho sudo với editor/pager/`tar`/`find`/`rsync`, vì các lệnh đó thoát ra được shell root.
- Script được sudo phải **do root sở hữu, người khác không ghi được** — nếu không, người dùng sửa script rồi chạy bằng root. Role `backup`/`toolkit` cài script `root:root 0755`.
- Xoá người: chuyển tên sang `removed_members` → gỡ user, home, sudoers trên mọi máy.

### Role `storage` — ổ dữ liệu EBS

- Tìm ổ qua `/dev/disk/by-id/nvme-Amazon_Elastic_Block_Store_<volume-id>`: tên `/dev/nvme1n1` có thể đổi sau mỗi lần khởi động.
- Ghi `/etc/fstab` theo **UUID**, tuỳ chọn `defaults,nofail,noatime`: `nofail` để ổ hỏng không làm máy kẹt ở boot (vẫn SSH vào sửa được); `noatime` giảm ghi khi đọc file.
- VM1 mount `/data` (PostgreSQL + bản sao lưu cục bộ), VM2 mount `/backup`.

### Role `wireguard` — VPN của nhóm (trên Bastion)

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
[Peer]               # mỗi thành viên có khoá → 1 peer, sinh từ members.yml
PublicKey = ...
AllowedIPs = 10.8.0.4/32
```

- **Vì sao VPN?** Nhà mạng đổi IP liên tục nên danh sách IP được phép không giữ được. WireGuard **im lặng với gói không có khoá hợp lệ** → quét cổng không thấy gì.
- Không bật IP forwarding: VPN chỉ tới được chính Bastion; vào VM1/VM2 vẫn bằng SSH ProxyJump qua Bastion (mọi phiên đều có log trên Bastion).
- SSH thẳng qua `admin_cidrs` giữ lại làm đường **dự phòng** và cho lần cài WireGuard đầu tiên.

### Cách các role cài file của người khác

Mẫu chung (role `backup`, `toolkit`): kiểm tra file của chủ sở hữu có đủ không → chép nguyên văn → **chỉ thay giá trị lấy từ hạ tầng** bằng `regex_replace` (IP VM2, tên bucket, domain). Ví dụ trong role `toolkit`:

```yaml
regex_replace('(?m)^HC_REMOTE_URL=.*$', 'HC_REMOTE_URL=https://' ~ <IP VM1> ~ '/health')
```

→ chủ file sửa nội dung qua PR, Dự không phải đụng vào logic.

## 5. Kiểm tra / demo

```bash
# Hạ tầng
cd terraform/environments/lab && terraform plan          # "No changes" = đúng trạng thái
# Cấu hình máy: chạy 2 lần, lần 2 changed=0 (idempotent)
cd ansible && ansible-playbook site.yml --vault-password-file ~/.ansible/linux-project.vault_pass
# SSH qua Bastion
ssh lp-web1 'hostnamectl --static; findmnt /data; grep /data /etc/fstab'
```

## 6. Vấn đáp

1. **Route table khác SG/NACL thế nào?** Route table quyết định gói *đi đường nào* (IGW, NAT, endpoint); SG/NACL quyết định gói *có được phép* hay không.
2. **Tắt NAT thì cái gì còn chạy?** Xem mục 3 — web, SSH, rsync, S3 vẫn chạy; apt và mail thì không.
3. **Mất file tfstate thì sao?** Bucket có versioning → khôi phục bản trước; tệ nhất `terraform import` lại từng tài nguyên.
4. **Destroy `lab` thì backup còn không?** Còn — bucket ở `shared`, lifecycle giữ 30 ngày.
5. **Vì sao NAT Gateway thay NAT instance?** AWS quản lý, không phải vá, không phải một máy nữa để gia cố; bật/tắt bằng 1 biến.
6. **Ansible chạy lại có phá gì không?** Không — mọi task idempotent; lần chạy thứ hai `changed=0`.
