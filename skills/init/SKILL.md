---
name: init
description: Khởi tạo spec-guard cho project hiện tại, chạy một lần. Tạo specs/draft và specs/locked, khóa specs/locked bằng luật deny của Claude Code, và thêm quy tắc test vào CLAUDE.md.
---

# Khởi tạo spec-guard cho project

Thực hiện đúng 3 bước dưới đây, sau đó báo kết quả cho người dùng. Không làm thêm việc gì khác.

1. **Tạo thư mục** `specs/draft/` và `specs/locked/`, mỗi thư mục chứa một file `.gitkeep` rỗng. Nếu thư mục đã tồn tại thì giữ nguyên.

2. **Khóa `specs/locked/`.** Mở (hoặc tạo) file `.claude/settings.json` của project. Thêm các luật sau vào `permissions.deny`, giữ nguyên nội dung hiện có, không thêm luật trùng:

   ```json
   "Edit(/specs/locked/**)",
   "Bash(mv *specs*locked*)",
   "Bash(cp *specs*locked*)",
   "Bash(rm *specs*locked*)",
   "PowerShell(Move-Item *specs*locked*)",
   "PowerShell(Copy-Item *specs*locked*)",
   "PowerShell(Remove-Item *specs*locked*)"
   ```

   Luật `Edit(...)` chặn mọi công cụ sửa file của Claude. Các luật `Bash` và `PowerShell` chặn việc chuyển, chép, xóa file vào vùng khóa bằng lệnh.

3. **Thêm quy tắc vào CLAUDE.md.** Chép nội dung `${CLAUDE_PLUGIN_ROOT}/templates/CLAUDE-snippet.md` vào cuối file `CLAUDE.md` của project (tạo file nếu chưa có). Nếu đã có mục "Test và spec (spec-guard)" thì bỏ qua bước này.

Cuối cùng, báo ngắn gọn cho người dùng:

- Các file đã tạo hoặc sửa.
- Cần **mở lại phiên Claude Code** để luật khóa chắc chắn có hiệu lực.
- Cách kiểm tra: yêu cầu Claude "tạo file specs/locked/test.yaml"; yêu cầu này phải bị từ chối.
