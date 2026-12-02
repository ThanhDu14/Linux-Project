# Đồ án thực hành Linux — Hệ thống web hợp nhất trên AWS

> Môn **Hệ điều hành Linux & Ứng dụng** — ĐH KHTN, ĐHQG-HCM. Đề: [`docs/Do_An_Thuc_Hanh_Linux.pdf`](docs/Do_An_Thuc_Hanh_Linux.pdf).
> Chủ sở hữu tài liệu: Mai Thúc Hải Đăng (TV3). Quyết định kiến trúc và bảng luật chi tiết nằm ở [`docs/architecture.md`](docs/architecture.md), README không lặp lại mà chỉ trỏ tới.

---

## 1. Hướng đồ án đã chọn

**Dự án hợp nhất** gồm đủ 3 thành phần bắt buộc của đề:

1. **Hạ tầng, Web & Bảo mật:** Nginx reverse proxy với 2 virtual host và HTTPS; UFW, gia cố SSH, fail2ban, auditd, Lynis.
2. **Ứng dụng & CSDL:** app todo viết bằng Flask, chạy bằng gunicorn dưới dạng dịch vụ systemd; PostgreSQL 14 chỉ nghe localhost.
3. **Vận hành & Tự động hóa:** bộ công cụ Bash có menu để deploy/rollback, backup/restore, health-check kèm cảnh báo mail, xoay vòng log.

**Môi trường:** Ubuntu 22.04 LTS trên **AWS EC2**, thay cho VirtualBox/VMware. Toàn bộ yêu cầu của đề được giữ nguyên. Hạ tầng tạo bằng Terraform, cấu hình bằng Ansible, vận hành hằng ngày bằng Bash.

## 2. Sơ đồ hệ thống

![Kiến trúc AWS](docs/images/aws-architecture.png)

| Máy | Subnet | IP private | Vai trò |
|---|---|---|---|
| `bastion-01` | public `10.0.1.0/24` | `10.0.1.10` (VPN `10.8.0.1`) | Cửa vào quản trị duy nhất: WireGuard VPN + SSH ProxyJump |
| `web-app-db-01` (VM1) | private `10.0.2.0/24` | `10.0.2.10` | Nginx (80/443) → Flask `127.0.0.1:5000` → PostgreSQL `127.0.0.1:5432`; dữ liệu trên EBS `/data` |
| `backup-01` (VM2) | private `10.0.2.0/24` | `10.0.2.20` | Nhận backup (rsync) vào EBS `/backup`, đẩy lên S3, health-check chéo VM1 |

**Luồng request:** Trình duyệt → NLB (TCP 80/443) → Nginx trên VM1 (giải mã TLS, 80 → 301 → 443) → Flask (gunicorn, systemd) → PostgreSQL.

**Luồng sao lưu:**
- 02:00, VM1: `pg_dump` + nội dung web → `.tar.gz` có timestamp → `rsync` sang VM2 (key bị giới hạn bằng `rrsync`).
- 02:30, VM2: áp retention → đẩy lên S3.

**Hai virtual host:**
- `app.linux.thanhdu.click`: ứng dụng.
- `status.linux.thanhdu.click`: trang trạng thái.

Khi không có tên miền thì dùng `app.lab.local` và `status.lab.local`.

**Tường lửa ba lớp:** NACL (subnet) → Security Group (máy) → UFW (hệ điều hành).

Chi tiết: [`docs/architecture.md`](docs/architecture.md); giải thích từng tầng hạ tầng: [`docs/infrastructure.md`](docs/infrastructure.md).

## 3. Phân công

| # | Thành viên | MSSV | Vai | File sở hữu chính |
|---|---|---|---|---|
| 1 | Nguyễn Thành Dự | 24120288 | Hạ tầng AWS (Terraform + Ansible) | `terraform/`, `ansible/` |
| 2 | Âu Bảo Trân | 24120468 | Reverse proxy & bảo mật host | `config/nginx/`, `config/ssh/`, `config/ufw/`, `config/fail2ban/`, `config/audit/`, `config/sysctl/` |
| 3 | Mai Thúc Hải Đăng | 24120276 | Ứng dụng & systemd; ghép báo cáo, README | `app/`, `config/systemd/app.service`, `README.md` |
| 4 | Nguyễn Đức Duy | 24120294 | CSDL & sao lưu | `config/postgresql/`, `config/backup/`, `scripts/backup*.sh`, `scripts/restore.sh` |
| 5 | Lê Quốc Hưng | 24120184 | Bash toolkit & cảnh báo | `scripts/` (trừ backup/restore), `config/toolkit/`, `config/msmtp/` |

Kế hoạch phân vai: [`docs/team.md`](docs/team.md). Mỗi người làm gì, giải thích cấu hình và câu hỏi vấn đáp: [`docs/thanh-vien/`](docs/thanh-vien/README.md). Kịch bản demo 15 phút: [`docs/demo.md`](docs/demo.md).

## 4. Cấu trúc repo

```
terraform/   bootstrap (bucket tfstate) · modules/ (vpc, nacl, security-group, ec2, nlb, s3, iam, route53)
             environments/shared (S3 backup + IAM, sống lâu) · environments/lab (mạng + máy, dựng/huỷ)
ansible/     site.yml + roles/ (common, os_hardening, ssh_hardening, auditd, firewall, storage, postgresql,
             app, backup, wireguard, nginx, toolkit, fail2ban) · group_vars/ (thành viên, vault)
config/      file cấu hình THẬT của từng dịch vụ — role Ansible chỉ chép/render từ đây
app/         ứng dụng Flask (todo/), giao diện tĩnh (static/), test (tests/)
scripts/     bộ công cụ Bash: toolkit.sh (menu), deploy.sh, healthcheck.sh, logrotate.sh, backup.sh, restore.sh, ...
docs/        kiến trúc, tài liệu từng thành viên (thanh-vien/), kịch bản demo, báo cáo LaTeX (report/latex/)
```

## 5. Cách tái tạo hệ thống

### 5.1 Chuẩn bị (máy quản trị)

- Terraform ≥ 1.10, ansible-core ≥ 2.14, AWS CLI v2 đã `aws configure` (IAM user có MFA).
- EC2 key pair:
  ```bash
  aws ec2 create-key-pair --key-name linux-project-key --query KeyMaterial --output text > ~/.ssh/linux-project-key.pem
  chmod 600 ~/.ssh/linux-project-key.pem
  ```
- File mật khẩu Ansible Vault: `~/.ansible/linux-project.vault_pass`, chmod 600, xin người quản trị. Không commit file này.

### 5.2 Tạo hạ tầng (Terraform)

```bash
# 1. Bucket chứa state — chạy MỘT lần cho mỗi tài khoản AWS
terraform -chdir=terraform/bootstrap init
terraform -chdir=terraform/bootstrap apply          # ghi lại output: tên bucket state

# 2. Môi trường shared (S3 backup + IAM) rồi lab (VPC, SG, NACL, EC2, NLB, Route 53)
export STATE_BUCKET=<bucket ở bước 1> AWS_REGION=ap-southeast-1
for env in shared lab; do
  cp terraform/environments/$env/terraform.tfvars.example terraform/environments/$env/terraform.tfvars
  # sửa terraform.tfvars: lab cần admin_cidrs (IP máy chạy Ansible), key_name, state_bucket, domain_name (nếu có)
  terraform -chdir=terraform/environments/$env init -reconfigure \
    -backend-config="bucket=$STATE_BUCKET" -backend-config="region=$AWS_REGION"
  terraform -chdir=terraform/environments/$env apply
done
```

`lab` sinh sẵn `ansible/inventory/hosts.ini` (IP các máy, ProxyJump qua Bastion, tên bucket backup, tên miền).

Trước khi chạy Ansible hoặc demo, cần đặt **`enable_nat = true`** (để máy private cài được gói) và **`enable_nlb = true`** (để Internet vào được web). Khi không dùng thì tắt cả hai để tiết kiệm.

### 5.3 Cài đặt và cấu hình (Ansible)

```bash
cd ansible
ansible-playbook site.yml --vault-password-file ~/.ansible/linux-project.vault_pass
```

`site.yml` chạy lần lượt các bước sau:
1. user, SSH key và sudo theo vai cho thành viên;
2. gia cố kernel/SSH, auditd, UFW;
3. mount EBS `/data`, `/backup` qua fstab;
4. PostgreSQL (`init.sql`), app todo + `app.service`;
5. backup VM1 → VM2 → S3 (timer);
6. WireGuard trên Bastion;
7. Nginx + TLS;
8. toolkit + timer health-check;
9. fail2ban.

Chạy lại nhiều lần vẫn an toàn (idempotent). Thêm thành viên thì sửa `group_vars/all/members.yml` rồi chạy `--tags users` (xem [`docs/ssh-access.md`](docs/ssh-access.md) mục 6).

### 5.4 Kiểm tra sau khi dựng

```bash
curl -I  http://app.linux.thanhdu.click                 # 301 → https
curl -s https://app.linux.thanhdu.click/health          # {"db":"up","status":"ok"}
curl -s https://status.linux.thanhdu.click/ | head      # vhost thứ hai

# Trên VM1 (ssh lp-web1 — đi xuyên Bastion, cấu hình ở docs/ssh-access.md mục 4)
systemctl status app nginx postgresql
ss -tlnp                                                # 5000, 5432 chỉ trên 127.0.0.1
sudo /opt/lab-toolkit/scripts/toolkit.sh               # menu vận hành
```

### 5.5 Vận hành và huỷ

- **Hằng ngày:** dùng menu `toolkit.sh` để deploy, backup, restore, health-check và xoay log. Xem [`docs/role5-toolkit.md`](docs/role5-toolkit.md) và [`docs/role4-db-backup.md`](docs/role4-db-backup.md).
- **Tiết kiệm chi phí:** `terraform -chdir=terraform/environments/lab destroy`. Môi trường `shared` vẫn giữ S3 backup và IAM, nên dựng lại `lab` rồi chạy `site.yml` là khôi phục được từ bản backup trên S3.

## 6. Bí mật

Repo **không chứa bí mật**:
- mật khẩu DB, mật khẩu tài khoản demo, hash sudo, khoá WireGuard, App Password mail đều nằm trong **Ansible Vault** (đã mã hoá);
- `*.tfvars`, `*.tfstate`, `inventory/hosts.ini`, `*.pem`, `*.key` nằm trong `.gitignore`.

Trên máy chủ, bí mật của app nằm ở `/etc/todo-app/*.env` với chủ `root:todo`, quyền `0640` (xem [`docs/thanh-vien/03-dang-ung-dung.md`](docs/thanh-vien/03-dang-ung-dung.md) mục 4).

## 7. Báo cáo

Báo cáo kỹ thuật (PDF): [`docs/report/latex/main.pdf`](docs/report/latex/main.pdf), mã nguồn LaTeX trong [`docs/report/latex/`](docs/report/latex/) (`main.tex` + `sections/`, ảnh minh chứng trong `images/`). Kết quả Lynis gốc trước/sau: [`docs/report/lynis/`](docs/report/lynis/).
