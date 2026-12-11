## Test và spec (spec-guard)

1. **Đáp án không lấy từ code.** Đáp án của test phải đến từ người dùng, tài liệu nghiệp vụ, hoặc dữ liệu thật đã kiểm tra.
2. **Spec trước, code sau.** Yêu cầu mới phải qua `/spec-guard:spec` trước. Chỉ viết code khi spec đã nằm trong `specs/locked/`.
3. **Không sửa `specs/locked/`.** Khi test theo spec đã khóa bị fail, sửa code. Nếu cho rằng đáp án trong spec sai, dừng lại và báo người dùng.
4. **Test Claude tự viết sau khi code là snapshot:** chỉ báo hiệu có thay đổi, không chứng minh tính đúng. Được phép sinh lại, nhưng phải cho người dùng xem diff.
