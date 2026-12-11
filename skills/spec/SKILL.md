---
name: spec
description: Chuyển yêu cầu dạng tự do của người dùng thành file spec có cấu trúc (given/when/then, ví dụ thật, câu hỏi làm rõ) trong specs/draft/, rồi dừng chờ duyệt. Dùng khi người dùng nêu tính năng mới hoặc thay đổi hành vi, trước khi viết code.
argument-hint: <mô tả yêu cầu>
---

# Viết spec từ yêu cầu dạng tự do

Yêu cầu của người dùng: $ARGUMENTS

## Quy tắc bắt buộc

- **Không suy đáp án từ code hiện tại.** Nội dung `then` và `expect` phải đến từ lời người dùng, tài liệu nghiệp vụ, hoặc dữ liệu thật đã được người dùng xác nhận.
- **Không viết code tính năng** ở bước này.
- **Chỉ ghi vào `specs/draft/`.** Không ghi vào `specs/locked/` (Claude Code sẽ chặn).
- Điểm nào phải phỏng đoán thì ghi vào `clarifications`, tối đa 3 câu hỏi.

## Các bước

1. **Xác định số hiệu:** xem các file `SPEC-xxx.yaml` trong `specs/draft/` và `specs/locked/`, chọn số tiếp theo.
2. **Viết `specs/draft/SPEC-xxx.yaml`** theo mẫu `${CLAUDE_PLUGIN_ROOT}/templates/spec.yaml`:
   - `original_request`: chép nguyên văn yêu cầu.
   - Mỗi rule mô tả một hành vi quan sát được, theo dạng given/when/then.
   - Mỗi rule có ít nhất 1 example dùng input thật. Nếu chưa có input thật, ghi rõ cần người dùng cung cấp.
3. **Dừng lại và trình bày ngắn gọn cho người dùng:** các rule (mỗi rule một dòng), các example và các câu hỏi làm rõ.
4. **Sau khi người dùng trả lời đủ:** cập nhật bản nháp, đặt `status: locked`, rồi nhắc người dùng tự chuyển file:

   ```text
   ! mv specs/draft/SPEC-xxx.yaml specs/locked/
   ```

   Chỉ bắt đầu viết code khi file đã nằm trong `specs/locked/`.
