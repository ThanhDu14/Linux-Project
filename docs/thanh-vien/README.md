# Tài liệu từng thành viên

Mỗi file giải thích **một phần** của hệ thống: người đó làm gì, file nào là của họ, từng dòng cấu hình quan trọng có ý nghĩa gì và **vì sao chọn như vậy**, cách kiểm tra, câu hỏi vấn đáp hay gặp.

Đề chấm điểm cá nhân và giảng viên hỏi **bất kỳ ai về bất kỳ phần nào** (mục 1.2 của đề) — nên mỗi người đọc kỹ file của mình và đọc lướt 4 file còn lại.

| # | Thành viên | Vai | File | Tiêu chí chính |
|---|---|---|---|---|
| 1 | Dự | Hạ tầng AWS — Terraform + Ansible | [01-du-ha-tang.md](01-du-ha-tang.md) | Hệ thống 30% |
| 2 | Trân | Reverse proxy & bảo mật host | [02-tran-bao-mat.md](02-tran-bao-mat.md) | Bảo mật 20% |
| 3 | Đăng | Ứng dụng & systemd | [03-dang-ung-dung.md](03-dang-ung-dung.md) | Hệ thống 30% |
| 4 | Duy | CSDL & sao lưu | [04-duy-csdl-sao-luu.md](04-duy-csdl-sao-luu.md) | Sao lưu 20% |
| 5 | Hưng | Bash toolkit & cảnh báo | [05-hung-tu-dong-hoa.md](05-hung-tu-dong-hoa.md) | Tự động hóa 15% |

## Bức tranh chung (ai cũng phải vẽ lại được)

```
Trình duyệt ──HTTPS──► NLB (public subnet, TCP passthrough)
                         │
                         ▼
   VM1 web-app-db-01 (private 10.0.2.10) ── UFW ──────────────────────────────┐
   │ Nginx :443 (TLS, 2 vhost)  ──proxy_pass──►  Flask/gunicorn 127.0.0.1:5000  │  ← Trân → Đăng
   │                                                   │                         │
   │                                                   ▼                         │
   │                                     PostgreSQL 127.0.0.1:5432 (/data)       │  ← Duy
   │ toolkit: deploy · backup · restore · healthcheck · logrotate · cảnh báo    │  ← Hưng
   └──────────── rsync (key khoá rrsync, chỉ ghi) ──► VM2 backup-01 (10.0.2.20) ──► S3
                                                                                   ← Duy
Nhóm quản trị ──WireGuard──► Bastion (10.8.0.1) ──SSH ProxyJump──► VM1 / VM2       ← Dự
Terraform dựng toàn bộ hạ tầng AWS · Ansible cài mọi thứ trên máy                 ← Dự
```

## Quy ước chung

- File cấu hình nằm trong `config/`, script trong `scripts/`, app trong `app/`. **Chủ file** sửa nội dung; Dự viết role Ansible **chỉ chép/điền giá trị**, không tự sửa nội dung file của người khác.
- Trên máy, mọi người dùng **user riêng** (không root/ubuntu). Quyền sudo của từng người: [`../ssh-access.md`](../ssh-access.md).
- Kịch bản demo: [`../demo.md`](../demo.md). Kiến trúc chi tiết: [`../architecture.md`](../architecture.md).
