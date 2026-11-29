# Báo cáo kỹ thuật — ghép & xuất PDF

> Người ghép: **Mai Thúc Hải Đăng** (TV3). Đề mục 7: **6–12 trang không kể phụ lục**, PDF; mọi khẳng định về bảo mật, sao lưu, tự động hóa phải có **ảnh chụp có chú thích** hoặc file cấu hình thật trong bài nộp.

## 1. Thứ tự & người viết

| File | Mục | Người viết | Trạng thái |
|---|---|---|---|
| `01-tong-quan.md` | 1. Tổng quan: hướng đã chọn, sơ đồ 3 máy + mạng, bảng phân công, lý do chọn AWS | Dự (+ Đăng) | ❌ chưa có |
| `02-bao-mat.md` | 2. Bảo mật: tường lửa 3 lớp và lý do mở từng cổng, gia cố SSH và đánh đổi, fail2ban, auditd, TLS (vì sao Let's Encrypt chạy được trên AWS mà không chạy được trên VM lab), Lynis (nguồn: `docs/lynis.md`) | Trân (+ Dự) | ❌ chưa có |
| `03-ung-dung-systemd.md` | 3. Ứng dụng & systemd | Đăng | ✅ có, còn thiếu ảnh |
| `04-csdl-sao-luu.md` | 4. CSDL, sao lưu & khôi phục | Duy | ✅ có, còn thiếu ảnh, xem mục 3 bên dưới |
| `05-tu-dong-hoa.md` | 5. Vận hành & tự động hóa | Hưng | ✅ có, còn thiếu ảnh và output shellcheck |
| `06-cach-tai-tao.md` | 6. Cách tái tạo hệ thống | Dự | ⚠️ có thể lấy từ `README.md` mục 5 |
| Phụ lục | Output `shellcheck`, `lynis` (trích), `ufw status verbose`, `systemctl list-timers` | Từng người | ❌ |

Quy ước chung:
- Tiêu đề mức 1 `# <số>. <tên>`, mức 2 `## <số>.<số> ...`.
- Ảnh đặt tên `docs/report/img/<mục>-<số>.png`, ví dụ `3-1.png`. Chú thích dùng mẫu `*Hình 3.1 — ...*`.
- Nhắc tới file cấu hình thì ghi đường dẫn trong repo, ví dụ `config/ssh/sshd-hardening.conf`, để người chấm mở đúng file thật.
- Không chép lại lệnh dài: chỉ ghi quyết định cấu hình và lý do.

## 2. Ảnh cần chụp (trên AWS, trước buổi demo)

| Hình | Lệnh / màn hình | Ai |
|---|---|---|
| 3.1 | `systemctl status app` | Đăng |
| 3.2 | `ls -l /etc/todo-app/` | Đăng |
| 3.3 | curl đầu–cuối + giao diện web | Đăng |
| 3.4 | `sudo systemctl kill -s KILL app.service` rồi `journalctl -u app -n 20` | Đăng |
| 3.5 | `ss -tlnp` | Đăng |
| 4.1–4.6 | Xem `04-csdl-sao-luu.md` | Duy |
| 5.1–5.6 | Xem `05-tu-dong-hoa.md` | Hưng |
| 2.x | `ufw status verbose` (3 máy), `sshd -T`, `fail2ban-client status sshd` sau khi bị ban, `ausearch -k ...`, `curl -I` 80 → 301, Lynis trước/sau | Trân |

## 3. Chỗ cần sửa cho khớp trước khi ghép

- **`04-csdl-sao-luu.md` mục 4.4** vẫn ghi `DELETE FROM notes`. Bảng `notes` đã được thay bằng `users` + `todos` (`init.sql` hiện tại), nên cần chạy lại kịch bản với `todos` rồi sửa bảng kết quả. **Duy**
- **`docs/team.md` mục 2.3** ghi EnvironmentFile "quyền 600, chủ là user app". Thực tế hệ thống dùng `root:todo 0640`, chặt hơn vì app đọc được nhưng không sửa được (xem 3.3). Lời văn báo cáo đã theo thực tế.
- **`config/toolkit/lab-toolkit.conf`** đặt `APP_OWNER=todo:todo`, nên `deploy.sh` đổi chủ code `/opt/todo-app` thành `todo`. Điều này ngược với role `app` và với câu "code thuộc root" ở mục 3.2. Đề xuất đổi thành `APP_OWNER=root:todo`. **Hưng**
- **Bảng phân công** (`README.md` mục 3): cả nhóm kiểm tra lại họ tên và điền MSSV. Tên file nộp là `MSSV1_MSSV2_….tar.gz`.

## 4. Xuất PDF

Cần `pandoc` và một engine LaTeX hỗ trợ tiếng Việt (`texlive-xetex`, font có dấu):

```bash
sudo apt install pandoc texlive-xetex texlive-lang-other fonts-dejavu
cd docs/report
pandoc 0*.md -o bao-cao.pdf --pdf-engine=xelatex \
  -V mainfont="DejaVu Serif" -V monofont="DejaVu Sans Mono" -V geometry:margin=2cm \
  -V lang=vi --toc --toc-depth=2 -M title="Đồ án thực hành Linux — Báo cáo kỹ thuật" \
  --resource-path=.:..
```

Không có LaTeX thì: `pandoc 0*.md -s -o bao-cao.html` → mở bằng trình duyệt → In → Lưu PDF.

## 5. Đóng gói bài nộp

```bash
# Ở thư mục gốc repo, sau khi đã có docs/report/bao-cao.pdf
tar --exclude-vcs --exclude='.terraform' --exclude='*.tfstate*' --exclude='*.tfvars' \
    --exclude='inventory/hosts.ini' --exclude='__pycache__' \
    -czf ../MSSV1_MSSV2_MSSV3_MSSV4_MSSV5.tar.gz .
tar -tzf ../MSSV1_*.tar.gz | grep -E 'vault_pass|\.pem$|\.key$|tfstate'   # phải KHÔNG in ra gì
```
