# spec-guard

Plugin Claude Code giúp viết spec trước, code sau, và khóa spec đã duyệt để Claude không tự ý sửa.

## Vấn đề

Test do Claude viết **sau** khi code chỉ xác nhận code đang làm gì, không chứng minh code làm đúng yêu cầu. Khi đáp án của test được suy ra từ chính code, test không còn giá trị kiểm chứng.

## Cách tiếp cận

1. Người dùng mô tả yêu cầu bằng lời tự do qua `/spec-guard:spec`. Claude chuyển thành spec có cấu trúc trong `specs/draft/`, nêu các điểm chưa rõ, rồi dừng chờ.
2. Người dùng trả lời câu hỏi, sau đó **tự chuyển** file sang `specs/locked/`. Thao tác này là bước duyệt.
3. Claude tạo test qua `/spec-guard:test`. Test đọc input và đáp án trực tiếp từ file YAML đã khóa, nên trong file test không có đáp án nào để sửa. Test phải fail trước khi viết code.
4. Claude không có quyền ghi vào `specs/locked/`. Khi code không khớp spec, Claude phải sửa code, không sửa spec hay file test.

## Cài đặt

### Cài plugin (một lần trên mỗi máy)

Từ GitHub:

```text
/plugin marketplace add <owner>/spec_guard
/plugin install spec-guard@truncus-lab
```

### Khởi tạo cho project (một lần trên mỗi project)

```text
/spec-guard:init
```

Lệnh này tạo `specs/draft/`, `specs/locked/` và `specs/fixtures/`, thêm luật khóa vào `.claude/settings.json` và thêm quy tắc test vào `CLAUDE.md`. Mở lại phiên Claude Code sau khi chạy để luật khóa có hiệu lực.

## Sử dụng

```text
/spec-guard:spec <mô tả yêu cầu>
```

Sau khi trả lời các câu hỏi làm rõ, duyệt spec bằng cách tự chuyển file:

```text
! mv specs/draft/SPEC-001.yaml specs/locked/
```

Lệnh bắt đầu bằng `!` do người dùng chạy nên không bị luật khóa chặn. Cùng lệnh đó nếu do Claude chạy sẽ bị từ chối.

Khi spec đã vào `specs/locked/`, tạo test trước khi viết code:

```text
/spec-guard:test SPEC-001
```

Claude nhận diện framework test của project (pytest, vitest, jest, go test...), viết file test đọc đáp án từ YAML, chạy để xác nhận test fail, rồi dừng lại cho người dùng xem. Sau đó Claude mới viết code cho tới khi test xanh.

Mỗi example trong spec phải kiểm tra được bằng máy: `input` là giá trị cụ thể, `expect`/`checks` là dữ liệu đo được. Ngữ nghĩa so khớp được ghi ở đầu `templates/spec.yaml`.

## Cấu trúc

```text
spec-guard/
├── .claude-plugin/
│   ├── plugin.json          Thông tin plugin
│   └── marketplace.json     Khai báo marketplace để cài bằng /plugin
├── skills/
│   ├── init/SKILL.md        /spec-guard:init: khởi tạo project
│   ├── spec/SKILL.md        /spec-guard:spec: yêu cầu tự do → spec nháp
│   └── test/SKILL.md        /spec-guard:test: spec đã khóa → file test
├── templates/
│   ├── spec.yaml            Mẫu spec
│   └── CLAUDE-snippet.md    Quy tắc test chép vào CLAUDE.md của project
├── _later/                  Bản nháp các phần làm sau, chưa dùng
├── PLAN.md                  Kế hoạch triển khai
└── README.md
```

## Giới hạn

- Luật khóa nhằm chặn việc ghi nhầm, không chống được việc cố tình lách. Ví dụ, ghi file bằng `python -c` hoặc chuyển hướng đầu ra của shell vẫn không bị chặn.
- Phép so sánh trong file test do Claude viết. Việc so lỏng hơn quy định chỉ được ngăn bằng quy tắc trong skill và bảng tự kiểm tra, người dùng nên xem file test trước khi cho viết code.
- `specs/fixtures/` chưa bị khóa.
