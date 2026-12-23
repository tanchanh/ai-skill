# BỘ MÀU NỀN TỐI — v261223

**Phạm vi sử dụng:** Giao diện phần mềm sử dụng Dark Theme (nền tối).

**Phiên bản:** v261223 (23/12/2026)

**Trạng thái:** Bộ màu nền tối do người dùng cung cấp và lựa chọn.

Tài liệu này quy định các CSS variables và mã HEX dành riêng cho Dark Theme của Skill `lap-trinh-html`. Khi xây dựng giao diện nền tối, sử dụng đúng tên biến, mã màu và vai trò được chỉ định. Không tự ý thay đổi hoặc gán lại vai trò màu.

---

## 1. Nền

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--bg-main` | `#141414` | Nền chính toàn trang |
| `--surface` | `#202020` | Nền nổi: card, panel, iframe |
| `--surface-raised` | `#2A2A2A` | Nền cấp cao hơn: toolbar, khu vực nổi |
| `--surface-overlay` | `#353535` | Nền overlay: dropdown, popover, modal |

## 2. Chữ

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--text-main` | `#FFFFFF` | Chữ chính |
| `--text-muted` | `#BDBDBD` | Chữ phụ |
| `--text-subtle` | `#B3B3B3` | Chữ chú thích |
| `--text-disabled` | `#999999` | Chữ vô hiệu hóa |

## 3. Viền và phân cách

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--border` | `#505050` | Viền nhẹ |
| `--border-strong` | `#808080` | Viền rõ |
| `--divider` | `#444444` | Đường phân cách |

## 4. Sáu màu nút

**Quy ước:** Chữ nút màu trắng (`--button-text`); font chữ nút `bold`.

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--blue` | `#0030F0` | Nút chính |
| `--purple` | `#7300D0` | Tím |
| `--olive` | `#637900` | Xanh ô-liu |
| `--maroon` | `#C85000` | Cam cháy |
| `--teal` | `#007070` | Xanh teal |
| `--red` | `#E01C1C` | Đỏ — Danger |
| `--button-text` | `#FFFFFF` | Chữ nút |

### Khai báo CSS variables

`````css
:root {
  /* Nền */
  --bg-main: #141414;
  --surface: #202020;
  --surface-raised: #2A2A2A;
  --surface-overlay: #353535;

  /* Chữ */
  --text-main: #FFFFFF;
  --text-muted: #BDBDBD;
  --text-subtle: #B3B3B3;
  --text-disabled: #999999;

  /* Viền và phân cách */
  --border: #505050;
  --border-strong: #808080;
  --divider: #444444;

  /* Sáu màu nút và chữ nút */
  --blue: #0030F0;
  --purple: #7300D0;
  --olive: #637900;
  --maroon: #C85000;
  --teal: #007070;
  --red: #E01C1C;
  --button-text: #FFFFFF;
}
`````

## 5. Quy ước áp dụng

1. Chỉ sử dụng bộ sáu màu nút này cho **Dark Theme**.
2. Chữ trên cả sáu màu nút phải dùng `--button-text: #FFFFFF`.
3. Font chữ trên nút phải là `bold`.
4. Ưu tiên `--blue` cho hành động chính và `--red` cho hành động nguy hiểm (Danger).
5. Không dùng sáu màu nút của Dark Theme cho Light Theme; Light Theme có bảng màu riêng tại `references/bang-mau-nen-sang.md`.
6. Không tự tạo hoặc thay đổi màu hover, focus, disabled khi chưa có quy định hoặc chưa được người dùng thống nhất.
7. Nếu phát hiện vấn đề tương phản, cần nêu rõ cặp màu và kết quả kiểm tra; không âm thầm thay đổi màu đã chọn.

---

## 6. Phạm vi theme

Tài liệu này chỉ quy định **bộ màu nền tối v261223**. Khi thiết kế Light Theme, phải đọc và sử dụng tài liệu `references/bang-mau-nen-sang.md`, không suy diễn màu sáng từ bảng màu nền tối.
