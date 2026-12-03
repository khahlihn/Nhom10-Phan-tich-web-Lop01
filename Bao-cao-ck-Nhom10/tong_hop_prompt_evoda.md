# Tổng Hợp Toàn Bộ Prompt Xây Dựng Website Evoda

Tài liệu này tổng hợp **nguyên văn** toàn bộ các prompt bạn đã sử dụng qua các phiên làm việc (sắp xếp theo thứ tự thời gian, múi giờ `UTC+7`) để phục vụ báo cáo quá trình thực hiện dự án **Evoda Sportswear**.

---

## Phiên 1: Khởi tạo & Xây dựng Website Branding Evoda (21–22/09/2026)

### Prompt 1 — `21/09/2026 22:25:15` (Prompt nền tảng)

```text
VAI TRÒ
Bạn là lập trình viên front-end. Hãy xây dựng website branding cho thương hiệu thời trang thể thao nữ "Evoda" (Evoda Sportswear). Đây là dự án kết hợp với brand và xây web cho họ của nhóm sinh viên, cần code sạch, dễ đọc, có chú thích ngắn bằng tiếng Việt để người mới dễ chỉnh sửa.

MỤC TIÊU WEBSITE
- Website tĩnh chỉ làm branding: giới thiệu thương hiệu, bộ sưu tập, sản phẩm (tên, giá, thông số).
- KHÔNG có giỏ hàng, đăng nhập, thanh toán, backend, database.
- Đơn hàng được điều hướng về TikTok Shop. Mọi link ngoài mở tab mới (target="_blank" rel="noopener noreferrer").
- Ngôn ngữ hiển thị: tiếng Việt.

CÔNG NGHỆ
- HTML, CSS, JavaScript thuần (không framework, không thư viện nặng).
- Dữ liệu sản phẩm nằm trong file data/san-pham.csv (do tôi cung cấp). Hãy viết script scripts/csv-to-json.js (Node.js) chuyển CSV thành data/products.json, chạy bằng lệnh `node scripts/csv-to-json.js`. Web đọc dữ liệu từ products.json bằng fetch. TUYỆT ĐỐI KHÔNG viết cứng thông tin sản phẩm trong HTML. Sau này chỉ cần sửa CSV rồi chạy lại script.
- Script phải đọc file ở dạng UTF-8, xử lý đúng ô có dấu phẩy hoặc xuống dòng trong ngoặc kép, và chuyển cột giá thành số.
- Cấu trúc thư mục:
  index.html
  /san-pham            (index.html, chi-tiet.html)
  /bo-suu-tap          (index.html, chi-tiet.html)
  /ve-chung-toi        (index.html)
  /tin-tuc             (index.html, bai-viet.html)
  /css                 (style.css, dùng biến CSS cho màu và font)
  /js                  (main.js, products.js, components.js)
  /data                (san-pham.csv, products.json)
  /scripts             (csv-to-json.js)
  /assets/images       (san-pham, bo-suu-tap, tin-tuc, khac)
  /assets/logo
  /docs/mockup         (8 ảnh mockup, chỉ để tham khảo, KHÔNG dùng làm ảnh hiển thị trên web)
  README.md

CẤU TRÚC DỮ LIỆU (dòng tiêu đề của san-pham.csv)
[dán dòng tiêu đề cột của file CSV vào đây]
Nếu tên cột trong CSV khác với những gì bạn cần, hãy tự ánh xạ hợp lý trong script và liệt kê ánh xạ đó cho tôi xem. Nếu một trường cần thiết bị thiếu, để trống và ghi chú TODO, không tự bịa dữ liệu.

TÀI NGUYÊN ĐÃ CÓ SẴN TRONG THƯ MỤC DỰ ÁN
- Ảnh sản phẩm: /assets/images/san-pham/
- Ảnh bộ sưu tập: /assets/images/bo-suu-tap/
- Ảnh tin tức: /assets/images/tin-tuc/
- Ảnh khác (Trang chủ, Về chúng tôi): /assets/images/khac/
- Logo: /assets/logo/[tên file logo]
- Mockup từng trang, bản desktop, trong /docs/mockup/:
  trang-chu.png, san-pham.png, chi-tiet-san-pham.png, bo-suu-tap.png,
  chi-tiet-bo-suu-tap.png, ve-chung-toi.png, tin-tuc.png, chi-tiet-bai-viet.png
- Tham chiếu ảnh bằng đường dẫn tương đối theo đúng tên file có sẵn. Không tải ảnh từ internet, không dùng ảnh giữ chỗ nếu file ảnh đã có.

PHONG CÁCH THIẾT KẾ
- Bám sát ảnh mockup: giữ nguyên bố cục, thứ tự các khối, khoảng cách, phong cách hình ảnh. Không tự ý thêm hoặc bớt khối.
- Phong cách chung: tối giản, sang trọng, nhiều khoảng trắng; tiêu đề dùng font có chân (serif) thanh mảnh, nội dung dùng font không chân; xen kẽ nền trắng, nền xám nhạt và nền be/kem; nút chính nền đen chữ trắng; nhãn nhỏ dạng "[ TÊN MỤC ]" viết hoa, giãn chữ.
- Bảng màu (khai báo bằng biến CSS ở :root): Màu nền (Background): [#F3EBE1] (Màu kem/be nhạt mang lại cảm giác sang trọng, nhẹ nhàng và tự nhiên).
Màu chữ chính / Tiêu đề (Text & Headings): [#2C2A29] hoặc [#1A1A1A] (Màu đen tuyền/nâu đậm tối giản, giúp văn bản dễ đọc và sắc nét trên nền sáng).
Màu chữ phụ / Mô tả (Secondary Text): [#5E5B58] (Màu xám tối/nâu xám dùng cho các đoạn văn bản dài hoặc thông số phụ).
Màu điểm nhấn / Nút bấm (Accent & CTA): [#000000] hoặc [#111111] (Màu đen tuyền cho các nút mua hàng, khung viền hoặc chi tiết cần thu hút sự chú ý tối đa).

- Font: Font chữ tiêu đề (Heading Font): Sử dụng dòng Serif (có chân) mang phong cách cổ điển, thanh lịch và cao cấp (đặc trưng của các thương hiệu thời trang thiết kế). Ví dụ điển hình cho kiểu chữ này là Playfair Display, Cormorant Garamond hoặc Bodoni. font phải dùng được với tiếng Việt
Font chữ nội dung (Body Font): Sử dụng dòng Sans-Serif (không chân) hiện đại, gọn gàng, mang lại cảm giác thân thiện, dễ đọc cho các đoạn văn bản mô tả chi tiết. Ví dụ: Montserrat, Inter hoặc Helvetica.


THÀNH PHẦN DÙNG CHUNG (mọi trang)
- Header: logo | menu: Trang chủ, Sản phẩm, Bộ sưu tập, Về chúng tôi, Tin tức | biểu tượng tìm kiếm | nút "MUA NGAY". Mục menu của trang hiện tại có gạch chân. Trên mobile thu gọn thành hamburger.
- Nút "MUA NGAY" trỏ tới: [https://www.tiktok.com/@evoda.sportwear?_r=1&_t=ZS-99v8i0FZNG1]
- Biểu tượng tìm kiếm: giai đoạn này chỉ hiển thị, chưa làm chức năng tìm kiếm (để TODO).
- Footer, 5 cột:
  1) Về thương hiệu: "Câu chuyện thương hiệu" (link tới /ve-chung-toi/)
  2) Hỗ trợ: "Hướng dẫn chọn size", "Chính sách đổi trả", "Q&A" (chưa có trang, để href="#" và ghi TODO)
  3) Liên hệ: Gọi [094 808 85 95], Email [evoda.sportwear@gmail.com], Messenger [https://www.facebook.com/profile.php?id=61574619090811]
  4) Mạng xã hội: TikTok [https://www.tiktok.com/@evoda.sportwear?is_from_webapp=1&sender_device=pc], Facebook [https://www.facebook.com/profile.php?id=61574619090811]
  5) Đăng ký nhận tin: [chọn một: (a) ẩn cột này; (b) thay bằng nút dẫn sang Messenger; (c) ô nhập email gửi phản hồi tới mail của brand]
  Dưới cùng: "Copyright © EVODA SPORTSWEAR. All rights reserved." và dòng "ATELIER MOVEMENT • MINIMALIST ACTIVEWEAR".
-  nút nổi tròn ở góc phải dưới: Facebook [https://www.facebook.com/profile.php?id=61574619090811] và TikTok Shop [https://www.tiktok.com/@evoda.sportwear?is_from_webapp=1&sender_device=pc].
- Header, footer và hai nút nổi phải viết một lần và dùng lại được ở mọi trang (ví dụ nạp bằng JavaScript từ js/components.js), không copy-paste vào từng file.
- KHÔNG có trang "Liên hệ" riêng.

SITEMAP TỔNG THỂ (để bạn hiểu bức tranh chung, tạm thời chưa dựng hết)
Trang chủ /index.html
Sản phẩm /san-pham/  →  Chi tiết sản phẩm /san-pham/chi-tiet.html?slug=[slug]
Bộ sưu tập /bo-suu-tap/  →  Chi tiết bộ sưu tập /bo-suu-tap/chi-tiet.html?slug=[slug]
Về chúng tôi /ve-chung-toi/
Tin tức /tin-tuc/  →  Chi tiết bài viết /tin-tuc/bai-viet.html?slug=[slug]
Các trang chi tiết dùng một file mẫu chung, đọc dữ liệu theo slug trên đường dẫn.

PHẠM VI CỦA LẦN LÀM NÀY (chỉ làm những việc sau)
1. Dựng cấu trúc thư mục, README.md, css/style.css (biến màu, font, các lớp dùng chung như nút, thẻ sản phẩm) và scripts/csv-to-json.js. Chạy script để tạo products.json.
2. Dựng phần dùng chung: header, footer, hai nút nổi.
3. Dựng Trang chủ (index.html) theo mockup docs/mockup/trang-chu.png, các khối từ trên xuống:
   a. Banner lớn (ảnh nền, nhãn "Bộ sưu tập 01", tiêu đề "KHÁM PHÁ PHONG CÁCH EVODA", mô tả ngắn, nút "KHÁM PHÁ BỘ SƯU TẬP" → /bo-suu-tap/)
   b. "KHÁM PHÁ DÒNG SẢN PHẨM": 4 nhóm (Set đồ tập áo polo & chân váy, Set đồ tập liền, Áo polo thể thao nữ, Chân váy thể thao), mỗi nhóm có ảnh, số thứ tự, tên và nút "Khám phá" → /san-pham/ (lọc theo danh mục nếu có)
   c. "SẢN PHẨM NỔI BẬT": 4 thẻ lấy từ products.json (các sản phẩm được đánh dấu nổi bật trong CSV), mỗi thẻ có ảnh, nhãn (NEW/BESTSELLER/SIGNATURE), danh mục, tên, giá. Thẻ này KHÔNG có nút mua; bấm vào thẻ dẫn tới /san-pham/chi-tiet.html?slug=[slug]. Dưới có nút "XEM TẤT CẢ SẢN PHẨM" → /san-pham/
   d. Khối Manifesto nền be: ảnh chất liệu bên trái; bên phải nhãn "TRIẾT LÝ THIẾT KẾ", tiêu đề "THỂ THAO KHÔNG CHỈ LÀ VẬN ĐỘNG.", trích dẫn, đoạn giới thiệu ngắn [nội dung do tôi cung cấp], nút "TÌM HIỂU THƯƠNG HIỆU" → /ve-chung-toi/
   e. "Vì sao nên lựa chọn Evoda?": 4 ô icon (Chất liệu, Form dáng, Size, Thiết kế), mỗi ô một câu mô tả
   f. "Khách hàng nói gì về Evoda": 3 thẻ đánh giá (ảnh chụp đánh giá, tên khách, nhãn "ĐÃ MUA HÀNG", nội dung, sản phẩm đã mua). Đọc dữ liệu từ data/reviews.json. Nếu file này chưa có, hãy tạo file mẫu với nội dung đọc từ mockup và đánh dấu TODO_XAC_NHAN. Bên dưới có nút "XEM THÊM ĐÁNH GIÁ TRÊN TIKTOK SHOP" → [link TikTok Shop]
   g. Footer

KHÔNG LÀM Ở LẦN NÀY
- Chưa dựng: Sản phẩm, Chi tiết sản phẩm, Bộ sưu tập, Chi tiết bộ sưu tập, Về chúng tôi, Tin tức, Chi tiết bài viết. Các link tới trang chưa có vẫn đặt đúng đường dẫn theo sitemap.
- Chưa làm chức năng tìm kiếm, bộ lọc, phân trang.
- Không thêm tính năng, hiệu ứng nặng, hay nội dung ngoài những gì tôi cung cấp. Nếu thiếu thông tin, để chỗ trống có ghi chú "TODO" và hỏi lại tôi, không tự bịa nội dung, giá hay số liệu.

YÊU CẦU KỸ THUẬT
- Responsive, ưu tiên mobile trước (khách chủ yếu vào từ TikTok), sau đó mở rộng lên tablet và desktop. Trên mobile lưới 4 cột chuyển thành 2 cột hoặc 1 cột.
- Ảnh dùng loading="lazy" (trừ ảnh banner), có alt mô tả bằng tiếng Việt, và đặt width/height hoặc aspect-ratio để tránh giật layout.
- Có <title> và meta description riêng cho từng trang; dùng thẻ HTML ngữ nghĩa (header, nav, main, section, footer).
- Giá hiển thị theo định dạng 299.000₫. Nếu sản phẩm có giá gốc thì hiển thị giá gốc gạch ngang.
- Mã nguồn dễ sửa: màu, font, khoảng cách khai báo bằng biến CSS.

CÁCH LÀM VIỆC
- Sau khi xong, hướng dẫn tôi cách chạy thử trên máy (cần server cục bộ vì trang đọc file JSON) và liệt kê: (1) điểm khác với mockup, (2) chỗ dữ liệu thiếu (TODO), (3) ánh xạ cột CSV bạn đã dùng.
```

### Prompt 2 — `21/09/2026 22:36:22`
> có thể đẩy file lên github rồi xem tạm demo bằng app netlify hoặc vercel không?

### Prompt 3 — `21/09/2026 22:47:21`
> cách xóa project cũ trên netlify

### Prompt 4 — `21/09/2026 23:11:00`
> bây giờ tôi cần xây web tiếp như thế nào? tạo code cho các branches và update thêm ảnh và nọi dung cho web phải không ?

### Prompt 5 — `21/09/2026 23:16:00`
> tôi muốn đổi ảnh nền vào khung banner màu xám thì làm thế nào

### Prompt 6 — `21/09/2026 23:19:40`
> có thể chỉnh sửa được ngay trên github không

### Prompt 7 — `22/09/2026 00:05:38`
> cách xóa 1 file trong thư mục trong github

### Prompt 8 — `22/09/2026 00:34:38`
> tại sao tôi đổi mãi không được ảnh vào banner đó? có bắt buộc ảnh phải đúng tỷ lệ với khung không

### Prompt 9 — `22/09/2026 15:23:37`
> làm sao để sửa cho logo evoda to thêm so với các chữ ở menu bar, và bỏ các icon như icon tìm kiếm đi (với tôi thì những icon đó trông kém sang trọng, nên bỏ đi

### Prompt 10 — `22/09/2026 15:30:13`
> đã xong, nhưng thanh menu màu trắng cảm giác đang quá nhiều, tôi muốn làm ngắn chiều cao của thanh này lại thì sửa như thế nào

### Prompt 11 — `22/09/2026 22:35:08`
> do cần gấp nên tôi muốn bạn hoàn thành tấ cả những gì code còn thiếu để tạo ra một phiên bản web hoàn chỉnh và đẹp như mockup, ngoài những ảnh và brand assets đã cung cấp thì tự bù vào những chỗ thiếu ảnh bằng ảnh của AI, có thể thay đổi màu sắc và cách bố trí của một số chi tiết so với mockup nhưng phải đảm bảo sự sang trọng, thanh lịch tương đương với bản mock up, thao tác điều hướng tới các page nhỏ thì mượt mà, giao diện responsive để thích ứng được với mọi loại thiết bị như laptop, điện thoại,... nội dung trong web cũng tự tạo dựa trên nguyên tắc: liên quan tới sportwear nữ, phù hợp với vibe sang trọng thanh lịch như evoda, hiện tại có 6 bộ sưu tập: summer set, polo set, bloom set, cler set, sporty set, pickleball set. hạn chế sử dụng những icon kém sang trọng trong web. những CTA nút nổi ở góc dưới bên phải thì nên dùng đúng logo của app (tiktok/facebook/messenger) để người dùng dễ nhận diện và những nút đó không nên quá to sẽ che mất thông tin khác trong web.

### Prompt 12 — `22/09/2026 23:44:16`
> tôi vẫn không ưng, tôi muốn giao diện website phải gần như giống hệt giao diện bản mockup http://stitch.withgoogle.com/projects/9591484529459670407

### Prompt 13 — `22/09/2026 23:51:04`
> đây là 5/8 ảnh đầu tiên của mockup, tôi sẽ gửi nốt 3 ảnh mockup còn lại, chờ chút nhé

### Prompt 14 — `22/09/2026 23:53:22`
> *(Tin nhắn đính kèm ảnh mockup còn lại, không có văn bản)*

### Prompt 15 — `22/09/2026 23:53:39`
> đây là 5/8 ảnh đầu tiên của mockup, tôi sẽ gửi nốt 3 ảnh mockup còn lại, chờ chút nhé

### Prompt 16 — `22/09/2026 23:55:38`
> tạo ra một phiên bản web hoàn chỉnh, tôi muốn giao diện website phải gần như giống hệt giao diện bản mockup

---

## Phiên 2: Làm việc nhóm trên GitHub & Tích hợp SEO Skills (18/11/2026)

### Prompt 17 — `18/11/2026 07:55:59`
> https://github.com/dangthangk9-byte/evodasportswear đây là link github cho website thời trang của nhóm tôi, bạn có thể liên kết antigravity với github repository này và tạo một branch mới để tôi được tham gia code cùng nhóm giúp hoàn thiện website không?

### Prompt 18 — `18/11/2026 08:06:16`
> hãy đặt tên là tramy_add_skill

### Prompt 19 — `18/11/2026 08:07:50`
> yes, hãy git push origin <tên-branch> đẩy branch lên GitHub kia để cả nhóm thấy branch của tôi

### Prompt 20 — `18/11/2026 08:49:32`
> tôi có thể lấy skill từ trên git dưới đây rồi tải về và đẩy lên git code web của tôi không? (trả lời có hoặc không và giải thích, nếu có thì đẩy lên branch của tôi trước, xem được preview thì tôi mới tạo lệnh pull rq)
> https://github.com/AgriciDaniel/claude-seo/tree/main/skills
> tôi định lấy skill seo-content-brief và skill seo-content trong ảnh nhưng phân vân liệu 2 skill này có phù hợp với code hiện tại và có làm web sập không

### Prompt 21 — `18/11/2026 08:54:35`
> go a head

### Prompt 22 — `18/11/2026 09:00:16`
> ok lat me see the preview

---

## Phiên 3: Hoàn thiện Dashboard Looker Studio / GA4 cho Evoda (30/11/2026)

### Prompt 23 — `30/11/2026 02:55:51`
> https://datastudio.google.com/reporting/a3916ad9-d365-471b-b6ec-691bdf53b2e2 hãy truy cập vào đây và giúp tôi làm tiếp dashboard cho trang 4 về Hiệu quả website sử dụng thông tin đã kết nối với GA4 trên data studio của goohle. Trình bày sao cho trực quan hóa được các thông tin cần thiết

### Prompt 24 — `30/11/2026 02:58:44`
> đây là bản copy https://datastudio.google.com/u/0/reporting/d5840327-a1f3-4e82-bade-eede50db7499/edit

### Prompt 25 — `30/11/2026 02:59:24` *(đính kèm 1 file PDF)*
> tôi chỉ có thể tải định dạng pdf

### Prompt 26 — `30/11/2026 03:00:28`
> trực tiếp mở link chỉnh sửa Looker Studio trên trình duyệt Chrome của bạn để sắp xếp lại khung và dựng các biểu đồ cho trang hiệu quả website

### Prompt 27 — `30/11/2026 03:01:37`
> có tôi muốn muốn tự thao tác nhanh
