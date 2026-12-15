# vl-doctor

Trang tải **`vl`**: công cụ tạo dự án làm việc với AI theo chuẩn chung của đội.

`vl` làm hai việc:

- **Kiểm tra máy** (`vl doctor`): đã có đủ git, Node.js, Python đúng version chưa; thiếu thì gợi ý lệnh cài. Báo luôn khi `vl` có bản mới.
- **Tạo dự án mới** (`vl init`): dựng sẵn bộ khung chuẩn (`AGENTS.md`, `data/`, `.dev/`…) để làm việc với AI.

Cài một lần, dùng mãi. Không cần quyền admin, không cần đăng nhập GitHub.

## Tải về

Vào **[Releases → bản mới nhất](https://github.com/vietlac/vl-doctor/releases/latest)**, tải file zip đúng máy của bạn:

| Máy | File |
|---|---|
| Windows | `vl_doctor_<version>_windows_amd64.zip` |
| macOS chip Apple (M1, M2…) | `vl_doctor_<version>_darwin_arm64.zip` |
| macOS chip Intel | `vl_doctor_<version>_darwin_amd64.zip` |
| Ubuntu / Linux | `vl_doctor_<version>_linux_amd64.zip` (máy ARM: `linux_arm64`) |

Không biết máy Mac dùng chip gì? Bấm logo Apple ở góc trên bên trái → **About This Mac**: dòng *Chip* ghi *Apple M…* là chip Apple, ghi *Intel* là chip Intel.

## Cài đặt

1. **Giải nén** file zip (Windows: chuột phải → **Extract All**).
2. Trong thư mục vừa giải nén, **nhấp đúp `vl_doctor`** (`vl_doctor.exe` trên Windows). Ubuntu: mở terminal ở đó, chạy `./vl_doctor`.
3. Lần đầu, hệ điều hành cảnh báo vì file tải từ mạng và chưa ký số:
   - **Windows**: *"Windows protected your PC"* → bấm **More info** → **Run anyway**.
   - **macOS**: *"cannot be opened"* / *"Apple could not verify…"* → bấm **Done**, mở **System Settings → Privacy & Security**, kéo xuống, bấm **Open Anyway** cạnh dòng `vl_doctor`, rồi nhấp đúp lại.
4. Cửa sổ hiện ra tự làm hết: cài `vl`, thêm vào PATH, thêm menu chuột phải **Khởi tạo dự án VLAI** (Windows), rồi kiểm tra máy. Đọc phần **Tiếp theo** ở cuối, nhấn **Enter** để đóng.

Xong thì xóa file zip và thư mục giải nén được.

## Dùng lần đầu

Mở một cửa sổ terminal **mới** (cửa sổ cũ chưa nhận PATH mới):

```sh
vl doctor             # kiểm tra máy và bản mới của vl
vl init ten-du-an     # tạo dự án mới
```

Trên Windows có thể không cần terminal: chuột phải trong File Explorer → **Khởi tạo dự án VLAI** (Windows 11: chọn **Show more options** trước).

## Hướng dẫn chi tiết

Trong file zip có sẵn hai hướng dẫn:

- `huong-dan-su-dung.md`: cài, tạo dự án, làm việc với AI, lỗi thường gặp.
- `huong-dan-cai-dat-cong-cu.md`: cài git, Node.js, Python khi `vl doctor` báo thiếu.

## Cập nhật

```sh
vl update
```

`vl` kiểm tra bản mới, hỏi xác nhận, tự tải và thay bản cũ. Chỉ muốn xem có bản mới không: `vl update --check` (hoặc dòng cuối của `vl doctor`). Các dự án đã tạo không bị ảnh hưởng.

`vl update` báo lỗi thì cập nhật bằng tay: tải zip mới ở trang Releases, nhấp đúp `vl_doctor` như lúc cài. Bản mới tự đè lên bản cũ.

## Gỡ cài đặt

```sh
vl uninstall
```

Lệnh này xóa `vl`, menu chuột phải và thiết lập PATH. Các dự án đã tạo không bị ảnh hưởng.

---

Repo này chỉ chứa bản phát hành. Có lỗi hay góp ý thì báo trong nhóm của đội.
