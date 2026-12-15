# .dev — quy ước làm việc

Thư mục này chứa mọi thứ **phục vụ quá trình làm** dự án: yêu cầu, kế hoạch, tài liệu tham khảo, trạng thái.

> [!IMPORTANT]
> **Kết quả công việc KHÔNG nằm trong `.dev/`.**
> Code, tài liệu gửi cho người khác, báo cáo, file xuất ra… luôn tạo và lưu **bên ngoài** `.dev/`, ở gốc dự án.
> Nếu xóa toàn bộ `.dev/` mà dự án mất đi thứ cần giao cho ai đó, thì thứ đó đã đặt sai chỗ.

## Kết quả để ở đâu

Tự hỏi: **"Cái này có phải thứ mình giao cho người khác (hoặc chạy/dùng thật) không?"**

- **Có** → bên ngoài `.dev/`.
- **Không**, nó chỉ giúp mình làm → trong `.dev/`.

| Loại | Đặt ở | Ví dụ |
|---|---|---|
| Mọi kết quả không phải code | `data/` | Báo cáo, hướng dẫn, đề xuất, tài liệu bàn giao, bộ dữ liệu đã xử lý, hình ảnh |
| File xuất ra để gửi | `data/_export/` | `bao-cao-q4.docx`, `de-xuat.pdf` |
| Code, script | `code/` | Ứng dụng, công cụ, plugin |
| Yêu cầu, kế hoạch, trạng thái | `.dev/specs/`, `.dev/plans/`, `.dev/state/` | Spec tính năng, plan tuần này, STATUS |
| Tài liệu đầu vào | `.dev/docs/` | Tài liệu của dự án gốc, API bên thứ ba, ADR |
| Nháp, thử nghiệm | `.dev/local/` (không track) | Bản nháp, output thử của AI |

Một bản nháp trong `.dev/local/` khi đã hoàn thiện thì **chuyển ra** chỗ của nó bên ngoài, đừng để kết quả nằm lại trong `.dev/`.

Phân biệt `data/` và `.dev/docs/`:

- `data/` là **đầu ra**: thứ mình làm ra cho người khác (khách hàng, người dùng, đội khác).
- `.dev/docs/` là **đầu vào**: tài liệu mình đọc để làm, kể cả tài liệu kéo từ nguồn ngoài.

Tổ chức bên trong `data/`:

- Mặc định để **phẳng**. Khi vượt ~8–10 file hoặc có từ 2 sản phẩm trở lên thì tách theo **sản phẩm / loại**: `data/playbook/`, `data/user-guide/`, `data/reports/`… Mọi thứ trong `data/` đều là đầu ra, nên không cần thư mục kiểu `data/deliverables/`.
- Bản build (HTML của gitbook, PDF, DOCX…) vào `data/_export/` (nhiều sản phẩm thì `data/_export/<sản-phẩm>/`), không để lẫn với nguồn.
- Tiền tố `_` chỉ dành cho thư mục **đặc biệt**, không phải nhóm nội dung: `_export/` (tự sinh từ nguồn), `_shared/` (tài nguyên dùng chung nhiều sản phẩm, như hình ảnh). Quy ước này áp dụng cả ở `.dev/` (`specs/_shared/`).

**Khi làm cùng AI:** yêu cầu AI ghi rõ đường dẫn file kết quả, ví dụ *"viết báo cáo vào `data/reports/bao-cao-q4.md`"*, thay vì để AI tự chọn chỗ.

## Cấu trúc

| Thư mục | Chứa gì | Track git |
|---|---|---|
| `specs/` | Cần làm **cái gì**: yêu cầu, phạm vi, tiêu chí nghiệm thu. Tương đối ổn định. | ✅ |
| `plans/` | Làm **thế nào, theo thứ tự nào**: kế hoạch cho một đợt việc cụ thể. | ✅ |
| `docs/` | Tài liệu đầu vào: tài liệu của dự án gốc / bên thứ ba, tham khảo, giải thích, quyết định (ADR). Nguồn ngoài: mỗi nguồn một thư mục `docs/<nguồn>/` kèm `SOURCE.md` (URL, version, ngày lấy). | ✅ |
| `handoff/` | Ghi chú bàn giao giữa các phiên làm việc / người / máy. | ✅ |
| `state/` | Trạng thái hiện tại của dự án, sửa tại chỗ (xem bên dưới). | ✅ |
| `local/` | Nháp, dữ liệu tạm, thứ không cần track. | ❌ (gitignored) |

### `state/`

- `STATUS.md` — dự án đang ở đâu: đã xong gì, đang làm gì, vướng gì.
- `TODO.md` — việc lẻ chưa thuộc plan nào. Việc đã có plan thì ghi trong plan.
- `DEBT.md` — nợ kỹ thuật: chỗ nào làm tạm, đi đường tắt, cần quay lại.

## Spec, plan và thiết kế

Ba câu hỏi, mỗi câu một chỗ:

| Câu hỏi | Viết ở | Đổi khi nào |
|---|---|---|
| Cần **cái gì**, thế nào là xong? | `specs/` | Yêu cầu đổi |
| Giải quyết **kỹ thuật** ra sao? | Mục *Thiết kế* trong spec. Quyết định có đánh đổi thì viết ADR ở `docs/adr/`. | Thiết kế đổi |
| Làm **theo thứ tự nào**, tới đâu rồi? | `plans/` | Theo từng đợt việc |

Quy tắc:

1. **Spec là nguồn gốc.** Plan link tới spec, không chép lại yêu cầu. Khi nhắc tới yêu cầu thì trỏ theo mục (`spec §3`) hoặc mã nghiệm thu (`E6`).
2. **Đầu mỗi plan** có dòng `Trạng thái: … · Spec: [link](…)`. Trạng thái là một trong: `chưa bắt đầu`, `đang làm`, `xong`, `bỏ` (ghi lý do).
3. **Yêu cầu đổi thì sửa spec trước.** Đang làm mà thấy yêu cầu sai hoặc thiếu: sửa spec, cùng commit với thay đổi của plan. Không để yêu cầu mới chỉ nằm trong plan.
4. **Việc nào trong plan cũng có cột "Xong khi"** và phải kiểm chứng được. Nếu spec đã có tiêu chí thì trỏ về mã đó, không viết lại.
5. **Thiết kế kỹ thuật viết trong spec**, ngay cạnh yêu cầu mà nó phục vụ. Khi có nhiều phương án và phải chọn một, viết ADR ghi bối cảnh, các phương án, lý do chọn, rồi từ spec link sang ADR.
6. **Câu hỏi chưa có lời đáp** ghi vào `specs/open-questions.md` (đã tách domain thì `specs/_shared/open-questions.md`), không bỏ lửng trong plan. Trả lời xong thì đưa câu trả lời vào spec liên quan.
7. **Chọn theo cỡ việc**:
   - Việc lẻ, không đổi hành vi bên ngoài → một dòng trong `state/TODO.md`.
   - Việc mà spec hiện có đã mô tả đủ → chỉ cần plan.
   - Tính năng mới hoặc đổi hành vi → viết hoặc sửa spec trước, rồi mới lập plan.
8. **Plan xong**: đánh dấu `xong` ở đầu file, không xóa file. Trước khi đánh dấu, kiểm tra chỗ nào làm khác spec thì đã sửa spec cho khớp, hoặc đã ghi vào `state/DEBT.md`.

## Mở rộng theo domain

Mặc định `specs/`, `plans/`, `docs/` để **phẳng**. Khi dự án lớn thì tách theo domain:

```
specs/<domain>/...      plans/<domain>/YYYY-MM-DD-<chủ-đề>.md      docs/<domain>/...
specs/_shared/...       plans/_shared/...                          # việc chạm nhiều domain
```

Quy tắc:

1. **Khi nào tách**: một thư mục vượt ~8–10 file, hoặc dự án có từ 2 domain rõ ràng trở lên.
2. **Danh sách domain khai báo duy nhất ở bảng bên dưới.** Muốn thêm domain thì thêm vào bảng trước. Cả `specs/`, `plans/`, `docs/` dùng chung một bộ tên.
3. **Đã tách thì tách hết**: không để lẫn file phẳng ở gốc thư mục, trừ `_shared/`.
4. **`state/` và `handoff/` luôn để phẳng**: gắn tag domain trong nội dung (`- [billing] ...`) hoặc trong tên file (`handoff/YYYY-MM-DD-billing-<chủ-đề>.md`).
5. **Domain quá lớn** thì chia tầng con (`specs/billing/invoice/`), áp dụng lại đúng các quy tắc trên.
6. **Khi tách**: dời file và sửa toàn bộ link nội bộ trong **cùng một commit**.

### Domain

Chưa tách — dự án đang dùng cấu trúc phẳng.

<!-- Khi tách, thay dòng trên bằng bảng:
| Domain | Mô tả | Code |
|---|---|---|
| `_shared` | Việc chạm nhiều domain | |
| `auth` | ... | `code/...` |
-->

## Đặt tên

- Plan: `plans/YYYY-MM-DD-<chủ-đề>.md` (hoặc `plans/<domain>/...` khi đã tách). Việc lớn thì tách thành thư mục `plans/YYYY-MM-DD-<chủ-đề>/`.
- Handoff: `handoff/YYYY-MM-DD-<chủ-đề>.md`.
- ADR trong docs: `docs/adr/NNNN-<chủ-đề>.md`.

## Quy tắc

- Kết thúc một phiên làm việc: cập nhật `state/STATUS.md`.
- Làm tạm hoặc bỏ qua thứ gì: ghi vào `state/DEBT.md`.
- Bàn giao (đổi phiên, đổi người): viết file trong `handoff/`.
- Spec và plan: theo mục [Spec, plan và thiết kế](#spec-plan-và-thiết-kế).
