# AGENTS.md — ai-project-init-release

Quy ước làm việc cho mọi AI (Claude Code, Codex, Cursor, Gemini…) trong dự án này. Chi tiết: [.dev/README.md](.dev/README.md).

## Đầu phiên

- Đọc `.dev/state/STATUS.md` và file mới nhất trong `.dev/handoff/` (nếu có).

## Cuối phiên

- Cập nhật `.dev/state/STATUS.md`.
- Chỗ nào làm tạm, đi đường tắt: ghi vào `.dev/state/DEBT.md`.

## Kết quả để ở đâu

- **Kết quả công việc luôn tạo và lưu bên ngoài `.dev/`**: mọi kết quả không phải code (tài liệu, báo cáo, dữ liệu, hình ảnh…) ở `data/`, file xuất ra để gửi ở `data/_export/`, code ở `code/`.
- `.dev/` chỉ chứa thứ phục vụ quá trình làm: yêu cầu (`specs/`), kế hoạch (`plans/`), tài liệu tham khảo (`docs/`), trạng thái (`state/`), bàn giao (`handoff/`).
- Khi tạo file kết quả, báo rõ đường dẫn đã lưu. Không chắc nên đặt ở đâu thì hỏi, đừng mặc định đặt vào `.dev/`.
- Nháp và dữ liệu tạm đặt trong `.dev/local/` (không track); hoàn thiện rồi thì chuyển ra chỗ của nó bên ngoài.

## Version

- Version hiện tại nằm trong file `VERSION` (semver). Ghi thay đổi vào `CHANGELOG.md`.
