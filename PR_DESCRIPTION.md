# PR: PIN tự chọn độ dài, gỡ cảm xúc của tôi, lối tắt Tài liệu của tôi, alias trong nhóm

## Tóm tắt

Gói thay đổi gồm 4 phần cho Zalux (`zalux-r`) và sửa 3 test lỗi nền:

1. **App Lock:** PIN do người dùng tự chọn độ dài (4–12 chữ số), màn mở khoá vẽ đúng số chấm.
2. **Reactions:** nút "X" gỡ cảm xúc của chính mình trong cửa sổ chi tiết cảm xúc.
3. **Thanh rail:** nút lối tắt "Tài liệu của tôi" mở hội thoại Cloud.
4. **Nhóm chat:** hiển thị tên gợi nhớ (alias) do người dùng đặt thay cho tên Zalo gốc.

## Chi tiết thay đổi

### 1. App Lock — PIN tự chọn độ dài

- `src/app/app_lock.rs`: thay hằng `DIGITS = 6` bằng `MIN_PIN = 4` và `MAX_PIN = 12`; `valid_pin` chấp nhận chuỗi chữ số có độ dài trong khoảng này.
- Tệp `app-lock.json` lưu thêm `digits: Option<usize>` (độ dài PIN). Tệp cũ không có trường này vẫn mở được; giá trị ngoài khoảng 4–12 được coi như chưa biết (không chặn người dùng).
- `Outcome::Locked(IdleTimer, Option<usize>)` mang độ dài về `AppLock.pin_len`; thêm `max_input()` và `dot_count()` để UI vẽ chấm và giới hạn số chữ số nhập.
- `src/ui/app_lock.rs`:
  - Màn **thiết lập**: chỉ vẽ chấm theo số chữ số đã gõ; gợi ý "Nhập 4–12 chữ số tuỳ ý rồi bấm ✓". Bước xác nhận vẽ số ô bằng độ dài PIN đã nhập lần đầu.
  - Màn **mở khoá / tắt khoá**: vẽ đúng số chấm theo độ dài PIN đã lưu, giới hạn nhập bằng độ dài đó (không biết độ dài thì dùng tối đa 12).
  - Nút ✓ bật khi đã nhập tối thiểu 4 chữ số; dãy chấm thu nhỏ để vừa 12 chữ số.
- `src/ui/settings.rs`: bỏ chữ "6 số" trong mô tả.
- **Không đổi** PIN của hội thoại ẩn (vẫn đúng 4 chữ số như Zalo gốc).

### 2. Gỡ cảm xúc của tôi

- `src/ui/menu.rs` (`render_reaction_detail`): dòng của chính người dùng có nút "X" (tooltip "Gỡ cảm xúc của tôi") gọi `chat_actions::react_to(store, idx, "")`. Chỉ dòng của mình có nút. Biểu tượng 12px để căn giữa chính xác.

### 3. Lối tắt "Tài liệu của tôi"

- `src/ui/rail.rs`: thêm nút `rail-btn-my-documents` sau tab Thùng rác; bấm sẽ chuyển sang tab Tin nhắn và mở hội thoại Cloud. Không tìm thấy hội thoại Cloud thì hiện toast.

### 4. Tên gợi nhớ (alias) trong nhóm

- Alias chỉ dùng để **hiển thị**, không ghi vào `GroupMember.name`, `msg.sender` hay nội dung tin gửi đi (văn bản `@mention` vẫn là tên gốc).
- `AppStore.user_aliases: Arc<HashMap<uid, alias>>` cùng `alias_of(uid, global)`, `set_user_aliases`, `patch_user_alias` và hàm `alias_lookup`.
- Nguồn dữ liệu: `api::user_aliases()` (bọc `cached_aliases_for_session`, nay `pub`). Việc đọc map chạy trong `spawn_bg`, sau đó đẩy vào store; không đọc đĩa trên luồng UI.
- Cập nhật map khi: tải danh bạ (2 nơi), tải hội thoại, lưu alias, và sự kiện `alias-changed` (vá từng mục tại chỗ).
- Nơi hiển thị alias:
  - nhãn người gửi tin trong nhóm (`bubbles.rs`) và tên người trong khung trích dẫn;
  - `resolve_person_identity` (`common.rs`), dùng cho cửa sổ cảm xúc;
  - danh sách thành viên nhóm (`info.rs`);
  - gợi ý `@mention` (`composer.rs`): hiển thị và tìm theo alias, nhưng chèn tên gốc;
  - thông báo tin nhắn nhóm (`events.rs`).
- Chưa làm: tiền tố "người gửi:" của tin cuối trong sidebar.

### Sửa test lỗi nền

- `src/ui/profile.rs`: `identity_sub` và `person_sub` nhận thêm tham số `lang`, test kiểm cả `Vi` và `En` (không còn phụ thuộc cấu hình ngôn ngữ trên đĩa).
- `src/system/appicon.rs`: `data_dir_respects_xdg_and_home` chỉ chạy trên Linux (đúng với phạm vi của code XDG).

## Kiểm thử

- `cargo check`
- `cargo test` (352 test đạt)
- `cargo test -p zalo-app`
- `cargo clippy --bin zalux-r -- -D clippy::correctness -D clippy::let_underscore_future`
- Test mới/đổi: PIN độ dài tuỳ chọn (4/6/12 hợp lệ, 3/13 không), tệp không có `digits` vẫn mở được PIN 10 số, `digits` ngoài khoảng được bỏ qua, `alias_of` (khớp uid/global, bỏ alias rỗng).
- Đã thử tay: alias trong nhóm, màn khoá PIN.
- Chưa thử tay: nút "X" gỡ cảm xúc ở máy bên kia, nút "Tài liệu của tôi" khi không có hội thoại Cloud, gửi `@mention` với alias.

## Lưu ý khi merge

- Người dùng đã tạo PIN 6 số trước đây vẫn mở được bằng PIN cũ; tệp được ghi từ nay có thêm trường `digits`.
- Màn khoá hiển thị độ dài PIN (lưu trong `app-lock.json`).
