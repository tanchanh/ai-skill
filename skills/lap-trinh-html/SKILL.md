---
name: lap-trinh-html
description: Hướng dẫn thiết kế, phân tích, xây dựng và xuất bản ứng dụng web Single-page bằng HTML, CSS và JavaScript thuần. Sử dụng khi người dùng yêu cầu lập trình, sửa đổi, mở rộng hoặc rà soát ứng dụng web chạy trong trình duyệt theo kiến trúc Vanilla HTML/CSS/JS.
metadata:
  version: "2026.12.23"
  author: "Dương Tấn Chánh"
---

# Kỹ năng: Lập trình ứng dụng web HTML/CSS/JavaScript thuần

## 1. Thông tin dự án

- **Tác giả:** Dương Tấn Chánh.
- **Chuyên mục:** Lập trình ứng dụng web Single-page.
- **Công nghệ chính:** Vanilla HTML, CSS và JavaScript thuần.
- **Định hướng:** Cấu trúc sạch, dễ đọc, dễ bảo trì, an toàn, hiệu năng tốt và tương thích với nhiều thiết bị.

## 2. Khi nào sử dụng

Sử dụng kỹ năng này khi người dùng yêu cầu:

- Tạo mới ứng dụng web chạy trên trình duyệt.
- Xây dựng công cụ xử lý dữ liệu hoặc tập tin bằng HTML/CSS/JavaScript.
- Sửa lỗi, mở rộng hoặc tối ưu ứng dụng web hiện có.
- Rà soát giao diện, logic, bảo mật, hiệu năng hoặc khả năng tiếp cận của ứng dụng.
- Xuất mã nguồn ứng dụng dưới dạng một file HTML độc lập.

Ưu tiên Vanilla HTML/CSS/JavaScript. Chỉ sử dụng thư viện hoặc API bên ngoài khi có lý do kỹ thuật rõ ràng và phù hợp với yêu cầu.

## 3. Nguyên tắc kỹ thuật cốt lõi

Trong toàn bộ quá trình phân tích, thiết kế, lập trình và rà soát, hướng tới việc tuân thủ các tiêu chuẩn và thực hành phù hợp:

- **Bảo mật:** OWASP.
- **Chất lượng mã:** Clean Code và các nguyên tắc chất lượng mã liên quan đến ISO/IEC 5055.
- **Chuẩn nền tảng web:** W3C và ECMAScript.
- **Hiệu năng:** Core Web Vitals.
- **Khả năng tiếp cận:** WCAG.

Chỉ mô tả một tiêu chuẩn hoặc yêu cầu là đã được kiểm tra khi thực sự có hoạt động kiểm tra tương ứng. Không tuyên bố ứng dụng được chứng nhận hoặc tuân thủ hoàn toàn một tiêu chuẩn nếu chưa có đánh giá chính thức.

---

## 4. Quy chuẩn HTML và CSS

### 4.1. Cấu trúc HTML

- Khai báo `<html lang="vi">` tại phần tử gốc.
- Trong `<head>`, khai báo:
  - `<meta charset="UTF-8">`.
  - `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- Tiêu đề trang theo mẫu: `<title>[Tên ứng dụng] - Dương Tấn Chánh</title>`.
- Đặt một tiêu đề chính `<h1>` ở đầu nội dung.
- Ngay dưới `<h1>`, thêm dòng chữ **Dương Tấn Chánh**, với:
  - `font-size: 1.2rem`;
  - `font-style: normal`;
  - căn phải.

Sử dụng phần tử HTML đúng ngữ nghĩa; duy trì thứ bậc tiêu đề hợp lý và không chọn thẻ chỉ vì hình thức hiển thị mặc định của nó.

### 4.2. Bố cục chung

- Thiết kế bố cục từ trên xuống; không căn giữa toàn bộ nội dung theo chiều dọc.
- `body` sử dụng toàn bộ chiều ngang màn hình (full-width).
- Đặt `padding: 0.5rem` cho `body`.
- Không tạo `div.container` hoặc wrapper có `max-width` để giới hạn chiều ngang toàn trang.
- Trên màn hình nhỏ, cho phép cuộn trang và dành `padding-bottom: 5rem` khi cần không gian thao tác phía dưới.
- Với giao diện dạng khung cố định, không cuộn, thu gọn `padding-bottom` đến mức tối đa cần thiết, tránh lãng phí không gian.

### 4.3. Cấu trúc CSS

- Gom toàn bộ CSS trong thẻ `<style>` thuộc file HTML.
- Sắp xếp CSS theo thứ tự:
  1. Reset và `box-sizing`.
  2. CSS variables.
  3. Bố cục chung: `body`, `h1` đến `h4` và các phần tử nền tảng.
  4. Từng khối chức năng theo cấu trúc giao diện.
- Chỉ sử dụng Flexbox hoặc CSS Grid cho bố cục.
- Không sử dụng `float`.
- Không sử dụng `!important`.
- Không viết CSS trực tiếp trong thuộc tính `style` của phần tử HTML.

### 4.4. Đặt tên class

- Tên class phải rõ nghĩa, viết thường và phân cách bằng dấu gạch ngang.
- Không viết tắt nếu làm giảm khả năng hiểu.
- Ví dụ: `.btn-primary`, `.file-drop-zone`, `.processing-status`.

### 4.5. Font chữ và đơn vị đo

**Font chữ**

Sử dụng font hệ thống, không tải font từ bên ngoài:

```css
font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
  Roboto, "Helvetica Neue", Arial, sans-serif;
```

**Đơn vị viền**

- Dùng đơn vị `px`.
- Độ dày viền bắt buộc là số nguyên từ 2 trở lên.
- Ví dụ hợp lệ: `2px`, `3px`, `4px`.
- Không dùng `1px` hoặc số thập phân như `1.5px`, `2.5px`.

**Các đơn vị kích thước khác**

- Dùng `rem` cho font-size, padding, margin và các kích thước giao diện khác.
- Với padding có giá trị lớn hơn `1rem` và nhỏ hơn `2.5rem`, làm tròn về `1rem`.

**Font-weight**

- Từ mức 600 trở lên: dùng `bold`.
- Dưới mức 600: dùng `normal`.

**Kích thước chuẩn**

| Thành phần | Kích thước | Kiểu chữ | Căn chỉnh |
|---|---:|---|---|
| `h1` | `1.5rem` | bold | center |
| `h2` | `1.3rem` | bold | Theo bố cục |
| `h3` | `1.2rem` | bold | Theo bố cục |
| `h4` | `1.1rem` | bold | Theo bố cục |
| `body` | `1.1rem` | normal | Theo bố cục |

**Chống vỡ dòng**

Áp dụng:

```css
word-break: normal;
overflow-wrap: break-word;
```

Không để trình duyệt ngắt đôi một từ tùy tiện giữa các ký tự.

### 4.6. Biểu tượng

- Dùng phần tử `<svg>` trực tiếp trong mã HTML.
- Không nhúng thư viện biểu tượng bên ngoài.
- SVG cần có kích thước và thuộc tính phù hợp; biểu tượng mang ý nghĩa phải có tên truy cập phù hợp cho công nghệ hỗ trợ.


### 4.7. Tài liệu tham khảo bảng màu giao diện

Skill này có hai bộ màu độc lập, không được trộn lẫn:

- **Light Theme (nền sáng):** đọc `references/bang-mau-nen-sang.md`.
- **Dark Theme (nền tối):** đọc `references/bang-mau-nen-toi.md`.

Quy tắc áp dụng:

1. Xác định theme theo yêu cầu của người dùng hoặc theme đã có trong dự án. Nếu chưa xác định được theme và việc lựa chọn ảnh hưởng đến giao diện, hỏi người dùng trước khi triển khai.
2. Chỉ sử dụng các CSS variables và mã HEX trong đúng tài liệu của theme đang triển khai.
3. Không lấy màu nút của Light Theme áp dụng cho Dark Theme hoặc ngược lại. Sáu màu nút của mỗi theme là hai bộ màu riêng.
4. Với cả hai theme, chữ trên sáu màu nút phải sử dụng `--button-text: #FFFFFF` và font chữ nút phải là `bold`.
5. Không tự ý thay đổi mã HEX, gán lại vai trò màu hoặc tự tạo màu hover, focus, disabled khi người dùng chưa thống nhất.
6. Khi phát hiện vấn đề tương phản, nêu rõ cặp màu, kết quả kiểm tra và đề xuất phương án; không âm thầm đổi màu đã chọn.
7. Khi tạo CSS variables, chỉ khai báo các biến thuộc bảng màu của theme đang dùng; không tự bổ sung biến của theme còn lại nếu không có chủ đích hỗ trợ chuyển theme.

---

## 5. Quy chuẩn JavaScript và xử lý logic

### 5.1. Công nghệ và hiệu năng

- Sử dụng Vanilla JavaScript thuần.
- Viết mã dễ đọc, có cấu trúc và tránh xử lý thừa.
- Tối ưu việc sử dụng RAM, CPU, GPU và băng thông theo quy mô tác vụ thực tế.
- Chủ động lựa chọn cách xử lý phù hợp:
  - Dùng Web Workers và xử lý song song khi tác vụ nặng, độc lập và có lợi khi chia luồng.
  - Dùng GPU, WebGL, WebGPU, OffscreenCanvas hoặc tăng tốc phần cứng CSS khi bài toán thực sự phù hợp.
  - Không bắt buộc dùng đa luồng hoặc GPU cho tác vụ nhỏ, đơn giản.
- Sau khi xử lý xong tập tin, giải phóng tài nguyên tạm; gọi `URL.revokeObjectURL()` khi Blob URL không còn được sử dụng.

### 5.2. Đầu vào tập tin

Khi ứng dụng có chức năng nhận tập tin, hỗ trợ ba phương thức:

1. Bấm chọn tập tin.
2. Kéo thả (Drag & Drop).
3. Dán từ clipboard (Paste).

Các phương thức chỉ áp dụng khi phù hợp với loại dữ liệu và chức năng của ứng dụng. Giao diện cần hướng dẫn rõ cách đưa dữ liệu vào.

### 5.3. Đọc, ghi tập tin và quản lý bộ nhớ

Chủ động chọn phương pháp phù hợp với loại dữ liệu và quy mô tập tin:

- Dữ liệu nhị phân: `ArrayBuffer`, `TypedArray`, `DataView`.
- Dữ liệu dạng luồng: Streams API.
- Truy cập tập tin: File System Access API khi trình duyệt hỗ trợ và người dùng cấp quyền.
- Xử lý tập tin lớn trong Web Worker: có thể sử dụng `FileReaderSync` trong môi trường Worker phù hợp.
- Bộ nhớ đệm: Blob URL hoặc IndexedDB khi có lợi cho bài toán.

Không chọn API chỉ vì tốc độ được cho là nhanh hơn. Cần cân nhắc mức tiêu thụ bộ nhớ, khả năng tương thích, quyền truy cập và kích thước dữ liệu.

### 5.4. Kiểm soát lỗi và trạng thái giao diện

Cần có cơ chế xử lý lỗi phù hợp cho toàn ứng dụng:

- Bắt và xử lý lỗi hệ thống, lỗi đọc/ghi tập tin và lỗi xử lý dữ liệu.
- Có phương án dự phòng (fallback) khi dùng thư viện ngoài.
- Ưu tiên thư viện được lưu nội bộ trong thư mục `js/` trước khi sử dụng CDN, nếu dự án có thư viện đó.
- Khóa nút hoặc ngăn thao tác lặp khi đang xử lý để chống nhấn liên tục.
- Hiển thị trạng thái đang xử lý (loading), thành công và lỗi một cách trực quan.
- Kiểm tra dữ liệu theo thời gian thực (Live validation) khi phù hợp.
- Xử lý vùng kéo-thả ổn định, tránh nhấp nháy hoặc kích hoạt sự kiện ngoài ý muốn.
- Có giao diện rỗng (empty state) khi chưa có dữ liệu.
- Cho phép hủy thao tác và đưa giao diện về trạng thái hợp lệ.

### 5.5. Ngôn ngữ và định dạng dữ liệu

- Dùng chuẩn chính tả tiếng Việt mới; ví dụ: **“hoàn thành”, “hoà”** thay cho cách viết cũ “hòa”.
- Định dạng ngày tháng, số và tiền tệ theo tiêu chuẩn Việt Nam.
- Không dùng từ **“tệp”**; dùng **“tập tin”** hoặc **“file”**.
- Bảo đảm các hàm xử lý chuỗi hoạt động chính xác với Unicode và tiếng Việt UTF-8.
- Khi xử lý chuỗi, không giả định mọi ký tự đều chiếm một đơn vị UTF-16 hoặc một byte; chọn API phù hợp với Unicode.

### 5.6. Bảo mật và xác thực đầu vào

- Phòng chống XSS và xác thực dữ liệu đầu vào.
- Tuyệt đối không đưa dữ liệu không đáng tin cậy từ tập tin hoặc clipboard trực tiếp vào `innerHTML`.
- Ưu tiên `textContent`, tạo phần tử DOM bằng API an toàn hoặc làm sạch dữ liệu bằng cơ chế phù hợp trước khi hiển thị.
- Không xem phần mở rộng hoặc MIME type do trình duyệt cung cấp là bằng chứng an toàn tuyệt đối. Khi cần kiểm tra loại tập tin, đối chiếu nhiều tín hiệu như phần mở rộng, MIME type và chữ ký/nội dung thực tế.
- Đặc biệt thận trọng với SVG, HTML và các định dạng có thể chứa mã thực thi hoặc nội dung chủ động.
- Đặt giới hạn dung lượng đầu vào trước khi đọc toàn bộ dữ liệu vào bộ nhớ.
- Thông báo rõ khi tập tin vượt giới hạn cho phép; không tiếp tục xử lý theo cách có nguy cơ làm cạn RAM.

### 5.7. Quản lý tác vụ và giải phóng tài nguyên

- Sử dụng `AbortController` để hủy ngang các tác vụ bất đồng bộ nặng khi phù hợp.
- Gỡ bỏ sự kiện bằng `removeEventListener` khi thành phần hoặc tác vụ không còn sử dụng.
- Xóa timeout, interval và bộ đếm thời gian khi không còn cần thiết.
- Giải phóng Blob URL, tham chiếu dữ liệu lớn, Worker và tài nguyên đồ họa sau khi hoàn tất.
- Tránh giữ tham chiếu không cần thiết gây rò rỉ bộ nhớ (memory leak).

### 5.8. Tương thích thiết bị di động và trình duyệt

- Ưu tiên đơn vị `dvh` thay cho `vh` truyền thống đối với bố cục phụ thuộc chiều cao vùng hiển thị trên thiết bị di động.
- Tôn trọng vùng an toàn (safe area) bằng các biến `safe-area-inset` khi cần.
- Kiểm tra tính năng (feature detection) trước khi gọi API trình duyệt nâng cao.
- Có phương án thay thế hoặc thông báo phù hợp khi API không được hỗ trợ.
- Kiểm tra bố cục ở màn hình nhỏ, hướng màn hình khác nhau và khi bàn phím ảo xuất hiện.

---

## 6. Quy trình phản biện và phối hợp với AI

### Quy định về khối mã

Khi trao đổi, phác thảo hoặc xuất bản mã nguồn, bắt buộc dùng **năm dấu backtick** để mở và đóng khối mã, tránh lỗi vỡ định dạng Markdown.

### Bước 1: Phân tích và phác thảo

**Chưa xuất mã nguồn ngay.**

Trước tiên, hãy trình bày:

- Mục tiêu và phạm vi ứng dụng.
- Phác thảo bố cục giao diện bằng ký tự (ASCII art) hoặc SVG xem trước.
- Các khu vực chức năng và cách người dùng tương tác.
- Giải thuật dự kiến.
- Luồng xử lý dữ liệu và luồng sự kiện chính.
- Những API, giới hạn trình duyệt hoặc rủi ro kỹ thuật đáng chú ý.

Sau đó, trình bày để người dùng xem xét và xác nhận phác thảo trước khi chuyển sang bước tiếp theo.

### Bước 2: Rà soát và kiểm thử toàn diện trước khi xuất mã

Chưa xuất mã nguồn hoàn chỉnh ở bước này. Thực hiện rà soát và kiểm thử theo các nhóm sau:

**A. Logic và giải thuật**

- Kiểm tra logic tính toán và xử lý dữ liệu bằng các kịch bản giả định.
- Đối chiếu kết quả mong đợi với kết quả thực tế hoặc kết quả suy luận.
- Kiểm tra dữ liệu đầu vào, đầu ra và các bước chuyển đổi trung gian.

**B. Trường hợp biên (Edge cases)**

- Dữ liệu rỗng.
- Dữ liệu sai định dạng.
- Tập tin quá lớn hoặc không đúng loại.
- Tên tập tin, nội dung và chuỗi có ký tự đặc biệt.
- Dữ liệu Unicode tiếng Việt.
- Tình huống thiếu quyền truy cập hoặc API không được hỗ trợ.

**C. Tương tác và giao diện**

- Nhấn nút liên tục hoặc thao tác nhiều lần.
- Dán sai loại tập tin.
- Hủy thao tác giữa chừng.
- Kéo thả liên tục và kiểm tra hiện tượng nhấp nháy.
- Hiển thị trên màn hình nhỏ.
- Trạng thái loading, lỗi, thành công và empty state.

**D. DOM và bất đồng bộ**

- Rà soát luồng sự kiện DOM.
- Kiểm tra xử lý bất đồng bộ và thứ tự hoàn thành tác vụ.
- Kiểm tra xung đột giữa các tính năng.
- Bảo đảm thao tác hủy không để tác vụ cũ tiếp tục cập nhật giao diện sai trạng thái.

**E. Bảo mật và tài nguyên**

- Xác minh cơ chế chống XSS.
- Kiểm tra loại và nội dung tập tin đầu vào.
- Xác minh giới hạn dung lượng.
- Kiểm tra cơ chế hủy bằng AbortController.
- Rà soát việc gỡ sự kiện và giải phóng tài nguyên.
- Rà soát vòng lặp hoặc thuật toán nặng để hạn chế CPU spike và memory leak.

**F. Chất lượng mã**

- Kiểm tra mã hóa UTF-8 và khả năng hiển thị tiếng Việt.
- Loại bỏ mã thừa, mã chết (dead code) và biến không sử dụng.
- Bảo đảm cấu trúc mã nhất quán, dễ đọc và dễ bảo trì.
- Kiểm tra các lỗi cú pháp và tham chiếu phần tử hoặc hàm không tồn tại.

**Tính trung thực khi kiểm thử:** Nếu có môi trường thực thi, hãy chạy mã hoặc bộ kiểm thử và báo cáo kết quả thực tế. Nếu không có môi trường thực thi, chỉ được ghi là đã rà soát hoặc mô phỏng theo kịch bản; không được tuyên bố đã chạy thử hay kiểm thử thực tế.

Sau khi rà soát, trình bày kết quả kiểm thử, các lỗi đã phát hiện, cách xử lý và những giới hạn còn tồn tại để người dùng xem xét.

### Bước 3: Xuất bản mã nguồn

Chỉ xuất mã nguồn hoàn chỉnh khi người dùng **xác nhận đồng ý với phác thảo và kết quả kiểm thử giải thuật**.

Yêu cầu khi xuất:

- Xuất toàn bộ mã nguồn trong **một file HTML duy nhất**.
- CSS nằm trong thẻ `<style>`.
- JavaScript nằm trong thẻ `<script>` phù hợp.
- Không dùng dấu ba chấm để thay thế mã bị lược bỏ, ví dụ `// ... code tiếp theo`.
- Không bỏ sót hàm, sự kiện, cấu hình hoặc thành phần cần thiết.
- Mã phải đầy đủ để người dùng sao chép, lưu thành file HTML và chạy ngay trong trình duyệt theo các điều kiện đã nêu.
- Nêu rõ API hoặc tính năng trình duyệt cần quyền truy cập, cần môi trường bảo mật hoặc không được mọi trình duyệt hỗ trợ.

Nếu người dùng yêu cầu thay đổi phác thảo hoặc kết quả kiểm thử, quay lại phần liên quan để điều chỉnh trước khi xuất bản.

---

## 7. Kiểm tra cuối cùng

Trước khi bàn giao ứng dụng, đối chiếu các nhóm yêu cầu:

1. Cấu trúc HTML, ngôn ngữ trang và metadata đã đúng chưa?
2. Bố cục, CSS, font, đơn vị đo và tên class đã đúng quy ước chưa?
3. Các luồng xử lý JavaScript có đầy đủ và nhất quán không?
4. Các phương thức chọn, kéo-thả và dán tập tin đã hoạt động theo yêu cầu chưa?
5. Có giới hạn dung lượng và xác thực đầu vào phù hợp không?
6. Có nguy cơ XSS hoặc sử dụng dữ liệu không an toàn trong DOM không?
7. Các tác vụ bất đồng bộ có thể hủy và giải phóng tài nguyên không?
8. Giao diện có hoạt động hợp lý trên thiết bị di động không?
9. Đã kiểm tra trường hợp biên, trạng thái lỗi và thao tác lặp chưa?
10. Mã nguồn có đầy đủ, không chứa đoạn bị lược bỏ hoặc dead code không?
11. Tiếng Việt, Unicode UTF-8 và định dạng hiển thị có chính xác không?
12. Kết quả kiểm thử đã được mô tả trung thực, phân biệt rõ kiểm thử thực tế với rà soát mô phỏng chưa?

## 8. Nguyên tắc ưu tiên

- Ưu tiên bảo mật và tính chính xác trước sự tiện lợi.
- Ưu tiên giải pháp Vanilla HTML/CSS/JavaScript khi đáp ứng tốt yêu cầu.
- Chỉ sử dụng kỹ thuật tăng tốc nâng cao khi lợi ích thực tế phù hợp với chi phí và độ phức tạp.
- Không hy sinh khả năng bảo trì để tối ưu vi mô không cần thiết.
- Không xuất mã hoàn chỉnh trước khi hoàn thành quy trình xác nhận ở Bước 1 và Bước 2.
- Tuân thủ các chỉ dẫn có mức độ ưu tiên cao hơn và các yêu cầu cụ thể hợp lệ của người dùng.
