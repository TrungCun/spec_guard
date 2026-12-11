---
name: init
description: Khởi tạo spec-guard cho project hiện tại, chạy một lần. Tạo specs/draft, specs/locked và specs/fixtures, khóa specs/locked bằng luật deny của Claude Code, và thêm quy tắc test vào CLAUDE.md.
---

# Khởi tạo spec-guard cho project

Thực hiện đúng 3 bước dưới đây (chạy lại nhiều lần vẫn an toàn), sau đó báo kết quả cho người dùng. Không làm thêm việc gì khác.

1. **Tạo thư mục** `specs/draft/`, `specs/locked/` và `specs/fixtures/`, mỗi thư mục chứa một file `.gitkeep` rỗng. Nếu thư mục đã tồn tại thì giữ nguyên.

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

3. **Thêm hoặc cập nhật quy tắc trong CLAUDE.md.** Đọc nội dung `${CLAUDE_PLUGIN_ROOT}/templates/CLAUDE-snippet.md`, rồi xử lý `CLAUDE.md` của project theo đúng một trong ba trường hợp:
   - **Đã có đoạn từ dòng `<!-- spec-guard:start` đến dòng `<!-- spec-guard:end -->`:** thay toàn bộ đoạn đó (gồm cả hai dòng mốc) bằng nội dung mới.
   - **Có mục `## Test và spec (spec-guard)` nhưng không có dấu mốc** (cài từ bản 0.1): thay từ dòng tiêu đề đó đến trước tiêu đề `## ` kế tiếp (hoặc đến hết file) bằng nội dung mới.
   - **Chưa có gì:** thêm nội dung mới vào cuối file (tạo file nếu chưa có).

   Không đụng tới phần còn lại của CLAUDE.md. Cho người dùng xem phần thay đổi trước khi ghi.

Cuối cùng, báo ngắn gọn cho người dùng:

- Các file đã tạo hoặc sửa.
- Cần **mở lại phiên Claude Code** để luật khóa chắc chắn có hiệu lực.
- Cách kiểm tra: yêu cầu Claude "tạo file specs/locked/test.yaml"; yêu cầu này phải bị từ chối.
