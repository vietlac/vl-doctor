# ai-project-init-release

## Cấu trúc

```
data/          ← KẾT QUẢ: mọi thứ làm ra (tài liệu, báo cáo, dữ liệu, hình ảnh…)
data/_export/  ← KẾT QUẢ: file xuất ra để gửi (DOCX, PDF…)
code/          ← KẾT QUẢ: code
AGENTS.md      ← quy ước cho mọi AI
.dev/          ← QUÁ TRÌNH: yêu cầu, kế hoạch, tài liệu tham khảo, trạng thái, nháp
```

> [!IMPORTANT]
> **Luôn tạo và lưu kết quả công việc bên ngoài `.dev/`.**
>
> `.dev/` chỉ chứa những gì giúp mình làm: yêu cầu, kế hoạch, tài liệu tham khảo, trạng thái, bản nháp.
> Mẹo kiểm tra: **xóa `.dev/` đi mà dự án vẫn còn đủ thứ cần giao** là đặt đúng chỗ.

## Làm việc với AI

- Mở thư mục dự án bằng editor/AI tool bạn dùng. AI tự đọc `AGENTS.md`.
- Đầu buổi: *"Đọc `.dev/state/STATUS.md` rồi tóm tắt dự án đang ở đâu."*
- Giao việc thì nói rõ lưu kết quả vào đâu, ví dụ: *"Viết báo cáo vào `data/bao-cao.md`."*
- Cuối buổi: *"Cập nhật `.dev/state/STATUS.md`."*

Quy ước chi tiết: [.dev/README.md](.dev/README.md).
