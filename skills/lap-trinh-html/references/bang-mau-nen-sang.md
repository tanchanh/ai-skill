# Bộ màu giao diện nền sáng — v261223

**Phạm vi sử dụng:** Giao diện phần mềm sử dụng theme nền sáng.

**Phiên bản:** v261223 (23/12/2026)

**Trạng thái:** Bộ màu nền sáng đã chọn.

Tài liệu này là tài liệu tham khảo thiết kế giao diện cho Skill `lap-trinh-html`. Khi xây dựng giao diện nền sáng, ưu tiên sử dụng đúng các mã màu bên dưới. Không tự ý thay đổi mã HEX hoặc gán lại vai trò màu nếu chưa có yêu cầu.

---

## 1. Nền, chữ, viền và editor

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--bg-main` | `#F5F5F5` | Nền chính toàn trang |
| `--surface` | `#FFFFFF` | Nền nổi: card, panel, iframe |
| `--text-main` | `#171717` | Chữ chính |
| `--text-muted` | `#666666` | Chữ phụ |
| `--border` | `#D9D9D9` | Viền nhẹ |
| `--border-strong` | `#8A8A8A` | Viền rõ |
| `--editor-bg` | `#171717` | Nền khối soạn thảo |
| `--editor-text` | `#F5F5F5` | Chữ trên editor |
| `--editor-border` | `#333333` | Viền editor |

### Khai báo CSS variables

`````css
:root {
  --bg-main: #F5F5F5;
  --surface: #FFFFFF;
  --text-main: #171717;
  --text-muted: #666666;
  --border: #D9D9D9;
  --border-strong: #8A8A8A;
  --editor-bg: #171717;
  --editor-text: #F5F5F5;
  --editor-border: #333333;
}
`````

## 2. Sáu màu nút

**Quy ước:** Chữ trắng, kích thước 14px, font-weight bold.

| CSS variable | HEX | Vai trò |
|---|---|---|
| `--blue` | `#0040B0` | Nút chính |
| `--purple` | `#500090` | Tím |
| `--olive` | `#485800` | Xanh ô-liu |
| `--maroon` | `#800000` | Đỏ đô |
| `--teal` | `#006060` | Xanh teal |
| `--red` | `#D00020` | Đỏ — Danger |

### Khai báo CSS variables

`````css
:root {
  --blue: #0040B0;
  --purple: #500090;
  --olive: #485800;
  --maroon: #800000;
  --teal: #006060;
  --red: #D00020;
}
`````

### Quy ước sử dụng

- `--blue`: nút hành động chính.
- `--purple`, `--olive`, `--maroon`, `--teal`: các nút chức năng hoặc nhóm hành động phụ theo ngữ cảnh.
- `--red`: hành động nguy hiểm (Danger), chẳng hạn xóa hoặc thao tác có tác động khó hoàn tác.
- Chữ trên các nút màu được quy định là màu trắng.
- Chưa quy định màu hover, focus hoặc disabled. Không tự tạo mã màu trạng thái này nếu chưa có yêu cầu hoặc chưa được thống nhất.

## 3. Kiểm tra tương phản màu

Các tỷ lệ dưới đây được tính theo công thức tương phản WCAG, với màu nền đúng như mã HEX đã chọn.

### 3.1. Chữ và nền

| Cặp màu | Tỷ lệ tương phản | Kết quả |
|---|---:|---|
| `--text-main` trên `--bg-main` | 16,44:1 | AAA |
| `--text-muted` trên `--bg-main` | 5,27:1 | AA |
| `--text-main` trên `--surface` | 17,93:1 | AAA |
| `--text-muted` trên `--surface` | 5,74:1 | AA |
| `--editor-text` trên `--editor-bg` | 16,44:1 | AAA |

### 3.2. Chữ trắng trên sáu màu nút

| Màu nút | Tỷ lệ tương phản với trắng | Kết quả cho chữ thông thường |
|---|---:|---|
| Blue `#0040B0` | 8,90:1 | AAA |
| Purple `#500090` | 12,04:1 | AAA |
| Olive `#485800` | 7,86:1 | AAA |
| Maroon `#800000` | 10,95:1 | AAA |
| Teal `#006060` | 7,39:1 | AAA |
| Red `#D00020` | 5,67:1 | AA |

**Ghi chú:** Với chữ 14px bold, áp dụng ngưỡng chữ thông thường của WCAG: tối thiểu 4,5:1 cho AA và 7:1 cho AAA. Cả sáu màu nút đều đạt AA; riêng màu đỏ đạt AA nhưng chưa đạt AAA.

Các tỷ lệ là kết quả tính toán cho đúng cặp mã màu được liệt kê. Khi thay đổi màu nền, màu chữ, độ trong suốt hoặc trạng thái hiển thị, cần tính lại tương phản.

---

## 4. Quy tắc áp dụng cho giao diện nền sáng

1. Dùng `--bg-main` làm nền chính toàn trang.
2. Dùng `--surface` cho card, panel và các vùng nội dung nổi.
3. Dùng `--text-main` cho nội dung chính; dùng `--text-muted` cho nội dung phụ.
4. Dùng `--border` cho đường viền nhẹ và `--border-strong` khi cần phân tách rõ.
5. Dùng nhóm `--editor-*` cho khu vực soạn thảo hoặc hiển thị mã.
6. Dùng sáu màu nút theo vai trò đã mô tả; ưu tiên `--blue` cho hành động chính và `--red` cho hành động nguy hiểm.
7. Không tự ý đổi mã màu đã chọn. Nếu phát hiện vấn đề tương phản hoặc trạng thái giao diện chưa có màu quy định, hãy báo rõ và đề xuất phương án để người dùng quyết định.

## 5. Phạm vi theme

Tài liệu này chỉ quy định **bộ màu nền sáng v261223**.

Bộ màu nền tối sẽ được lưu thành tài liệu riêng sau khi người dùng hoàn tất lựa chọn. Không suy diễn hoặc tự tạo bảng màu tối từ bảng màu nền sáng này.
