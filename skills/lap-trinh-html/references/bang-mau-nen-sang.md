# BỘ MÀU NỀN SÁNG — v261223

**Phạm vi sử dụng:** Giao diện phần mềm sử dụng Light Theme (nền sáng).

**Phiên bản:** v261223 (23/12/2026)

**Trạng thái:** Bộ màu nền sáng do người dùng cung cấp và lựa chọn.

Tài liệu này quy định các CSS variables và mã HEX dành riêng cho Light Theme của Skill `lap-trinh-html`. Khi xây dựng giao diện nền sáng, sử dụng đúng tên biến, mã màu và vai trò được chỉ định. Không tự ý thay đổi hoặc gán lại vai trò màu.

---

## 1. Nền

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--bg-main` | `#F5F5F5` | Nền chính toàn trang |
| `--surface` | `#FFFFFF` | Nền nổi: card, panel, iframe |

## 2. Chữ

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--text-main` | `#171717` | Chữ chính |
| `--text-muted` | `#666666` | Chữ phụ |

## 3. Viền và phân cách

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--border` | `#D9D9D9` | Viền nhẹ |
| `--border-strong` | `#8A8A8A` | Viền rõ |

## 4. Editor

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--editor-bg` | `#171717` | Nền khối soạn thảo |
| `--editor-text` | `#F5F5F5` | Chữ trên editor |
| `--editor-border` | `#505050` | Viền editor |

## 5. Sáu màu nút

**Quy ước:** Chữ nút màu trắng (`--button-text`); font chữ nút `bold`.

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--blue` | `#0040B0` | Nút chính |
| `--purple` | `#500090` | Tím |
| `--olive` | `#485800` | Xanh ô-liu |
| `--maroon` | `#800000` | Đỏ đô |
| `--teal` | `#006060` | Xanh teal |
| `--red` | `#D00020` | Đỏ — Danger |
| `--button-text` | `#FFFFFF` | Chữ nút |

### Khai báo CSS variables

`````css
:root {
  /* Nền */
  --bg-main: #F5F5F5;
  --surface: #FFFFFF;

  /* Chữ */
  --text-main: #171717;
  --text-muted: #666666;

  /* Viền và phân cách */
  --border: #D9D9D9;
  --border-strong: #8A8A8A;

  /* Editor */
  --editor-bg: #171717;
  --editor-text: #F5F5F5;
  --editor-border: #505050;

  /* Sáu màu nút và chữ nút */
  --blue: #0040B0;
  --purple: #500090;
  --olive: #485800;
  --maroon: #800000;
  --teal: #006060;
  --red: #D00020;
  --button-text: #FFFFFF;
}
`````

## 6. Quy ước áp dụng

1. Chỉ sử dụng bộ sáu màu nút này cho **Light Theme**.
2. Chữ trên cả sáu màu nút phải dùng `--button-text: #FFFFFF`.
3. Font chữ trên nút phải là `bold`.
4. Ưu tiên `--blue` cho hành động chính và `--red` cho hành động nguy hiểm (Danger).
5. Không dùng sáu màu nút của Light Theme cho Dark Theme; Dark Theme có bảng màu riêng tại `references/bang-mau-nen-toi.md`.
6. Không tự tạo hoặc thay đổi màu hover, focus, disabled khi chưa có quy định hoặc chưa được người dùng thống nhất.
7. Nếu phát hiện vấn đề tương phản, cần nêu rõ cặp màu và kết quả kiểm tra; không âm thầm thay đổi màu đã chọn.

---

## 7. Phạm vi theme

Tài liệu này chỉ quy định **bộ màu nền sáng v261223**. Khi thiết kế Dark Theme, phải đọc và sử dụng tài liệu `references/bang-mau-nen-toi.md`, không suy diễn màu tối từ bảng màu nền sáng.
