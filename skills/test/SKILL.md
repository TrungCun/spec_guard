---
name: test
description: Tạo file test cho một spec đã khóa trong specs/locked/. Test đọc input và đáp án trực tiếp từ file YAML lúc chạy, không chép đáp án vào file test. Dùng ngay sau khi spec vào specs/locked/, trước khi viết code.
argument-hint: <SPEC-xxx>
---

# Tạo test từ spec đã khóa

Spec cần tạo test: $ARGUMENTS

Đáp án chỉ nằm trong `specs/locked/SPEC-xxx.yaml`, file mà Claude không sửa được. File test chỉ làm ba việc: đọc YAML, gọi code với `input` lấy từ YAML, so kết quả với `expect`/`checks` cũng lấy từ YAML.

## Quy tắc bắt buộc

- **Chỉ làm với spec trong `specs/locked/`.** Spec còn ở `specs/draft/` thì dừng lại và báo người dùng.
- **Không có đáp án trong file test.** Không viết cứng giá trị nào của `input`, `expect` hoặc `checks`. Mọi giá trị đều đọc từ YAML lúc chạy.
- **Đủ example.** Mỗi example sinh đúng một test case, tên theo dạng `SPEC-xxx/<example id>`. Test lặp qua toàn bộ `examples` trong file YAML, không lọc bớt.
- **So đúng ngữ nghĩa trong mẫu** `${CLAUDE_PLUGIN_ROOT}/templates/spec.yaml`: so từng phần trên **mọi** khóa của `expect` và chạy **mọi** check. Không bỏ qua khóa, không ép kiểu, không so lỏng hơn mẫu quy định. Khi fail, thông báo lỗi phải nêu example id, đường dẫn, giá trị mong đợi và giá trị nhận được.
- **Không né lỗi:** không dùng skip, xfail, `.only`, hay try/except để nuốt lỗi.
- **Không sửa code tính năng** ở bước này.

## Các bước

1. **Đọc spec** `specs/locked/SPEC-xxx.yaml`. Kiểm tra mỗi example đều có `id`, có `input` cụ thể, và có `expect` hoặc `checks`. Nếu thiếu thì dừng lại và báo người dùng; không tự bổ sung.
2. **Nhận diện ngôn ngữ và framework test** của project (`pyproject.toml`, `pytest.ini`, `package.json`, `go.mod`...). Chưa rõ thì hỏi người dùng.
3. **Xác định điểm gọi code** ứng với `node` của spec: hàm, endpoint hay lệnh CLI. Chưa rõ thì hỏi người dùng. Nếu code chưa tồn tại, test vẫn gọi đúng tên dự kiến và sẽ fail. `input` là đường dẫn file thì đọc từ `specs/fixtures/`.
4. **Viết một file test cho spec,** đặt theo quy ước của framework, ví dụ `tests/spec/test_spec_001.py` hoặc `tests/spec/spec-001.test.ts`. Nếu project chưa có thư viện đọc YAML, dùng thư viện phổ biến của ngôn ngữ đó (PyYAML, `yaml` trên npm...) và báo người dùng việc thêm thư viện.
5. **Chạy test và xác nhận test fail.** Số test fail phải bằng số example. Nếu có test pass ngay, báo người dùng: có thể code đã làm đúng sẵn, hoặc test bị viết lỏng.
6. **Dừng lại và trình bày cho người dùng:**
   - Đường dẫn file test.
   - Danh sách test case, mỗi example một dòng.
   - Kết quả chạy lần đầu.
   - Bảng tự kiểm tra:

     ```text
     [ ] Không có giá trị input/expect/checks nào viết cứng trong file test
     [ ] Số test case = số example trong YAML
     [ ] So mọi khóa của expect, chạy mọi check, đúng ngữ nghĩa trong mẫu
     [ ] Không skip, xfail, .only hay nuốt lỗi
     [ ] Lần chạy đầu: mọi test đều fail
     ```

Chỉ bắt đầu viết code khi người dùng đã xem test. Sau đó code cho tới khi test xanh; không sửa file test chỉ để test pass.
