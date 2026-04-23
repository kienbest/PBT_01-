Câu A1

1. Các bước khi truy cập https://shopee.vn

Khi bạn gõ URL và nhấn Enter, trình duyệt sẽ thực hiện một chuỗi bước theo đúng thứ tự. Ít nhất 5 bước chính như sau:

DNS Lookup (Phân giải tên miền)
Trình duyệt hỏi DNS server để chuyển shopee.vn → địa chỉ IP (ví dụ: 103.x.x.x).
Thiết lập kết nối TCP
Trình duyệt tạo kết nối TCP với server (3-way handshake: SYN → SYN-ACK → ACK).
TLS Handshake (HTTPS)
Vì dùng HTTPS, trình duyệt và server thực hiện bắt tay TLS để mã hóa dữ liệu.
Gửi HTTP Request
Trình duyệt gửi request (GET /) tới server Shopee.
Server xử lý & trả về HTTP Response
Server trả về HTML (kèm status code như 200 OK).
Trình duyệt parse HTML
HTML được phân tích → tạo DOM (Document Object Model).
Tải tài nguyên phụ (CSS, JS, ảnh, font...)
Trình duyệt gửi thêm nhiều request để tải các file cần thiết.
Render (hiển thị trang)
Kết hợp DOM + CSS → tạo render tree → layout → paint → hiển thị lên màn hình.
2. Tab Network trong Chrome DevTools hiển thị gì?

Tab Network cho bạn thấy toàn bộ hoạt động mạng của trang web, bao gồm:

Danh sách tất cả các request (HTML, CSS, JS, ảnh…)
Status Code (200, 404, 500…)
Type (document, stylesheet, script…)
Size (dung lượng file)
Time (thời gian tải)
Waterfall (biểu đồ thời gian từng request)
Headers (Request/Response)
Payload (dữ liệu gửi đi)
Timing chi tiết (DNS, TCP, SSL…)
3. Hướng dẫn bạn tự chụp screenshot & đánh dấu

Mình không thể trực tiếp chụp màn hình máy bạn, nhưng bạn làm theo rất nhanh:

Bước 1: Mở DevTools
Nhấn F12 hoặc Ctrl + Shift + I
Chọn tab Network
Bước 2: Reload trang
Nhấn Ctrl + R (rất quan trọng để thấy request)
4. Những thứ bạn cần khoanh/đánh dấu
(1) Status Code của request đầu tiên
Dòng đầu tiên thường là:
Type: document
Status: 200
👉 Khoanh vào cột Status
(2) Tổng thời gian load trang
Nhìn góc dưới (bottom bar) sẽ thấy:
Finish: X ms hoặc Load: X s
👉 Khoanh vào dòng này
(3) Một request trả về file CSS
Tìm dòng có:
Type: stylesheet
👉 Khoanh vào dòng đó
5. Mẹo để dễ nhìn hơn
Tick vào "Disable cache"
Tick "Preserve log" nếu cần
Sort theo Time hoặc Name

Câu A2
1. Dùng <div> thay cho thẻ semantic
.header, .main, .footer đều dùng <div>
 Google không biết đâu là header, nội dung chính, hay footer

✔ Nên dùng:

<header>
<main>
<footer>
2. Menu không dùng <nav>
<div class="menu">

 Đây là khu vực điều hướng nhưng không dùng <nav> → mất ý nghĩa

3. Tiêu đề sản phẩm không dùng heading (<h1> → <h6>)
<div class="title">iPhone 16 Pro</div>

 Google không biết đây là tiêu đề quan trọng
 
4. Không có cấu trúc nội dung sản phẩm rõ ràng
<div class="product">

 Đây là một “article” độc lập nhưng không dùng <article>

5. Ảnh không có thuộc tính alt
<img src="iphone.jpg">

 Rất tệ cho SEO + accessibility

6. Logo không có ý nghĩa heading / branding
<div class="logo">ShopTLU</div>

 Nên dùng <h1> hoặc <a> để thể hiện thương hiệu chính

 code sau khi sửa là :
 <header>
    <h1 class="logo">ShopTLU</h1>
    <nav>
        <ul>
            <li><a href="/">Trang chủ</a></li>
            <li><a href="/products">Sản phẩm</a></li>
        </ul>
    </nav>
</header>

<main>
    <article class="product">
        <h2>iPhone 16 Pro</h2>
        <p class="price">25.990.000đ</p>
        <img src="iphone.jpg" alt="iPhone 16 Pro chính hãng">
    </article>
</main>

<footer>
    <p>© 2026 ShopTLU</p>
</footer>

Câu A3
text art
-----------------------------------------
| Hộp 1                                 |  <-- (Block)
-----------------------------------------
Text AText B                               <-- (Inline + Inline)
-----------------------------------------
| Hộp 2                                 |  <-- (Block)
-----------------------------------------
Text C**Text D**                           <-- (Inline + Inline)
-----------------------------------------
| Hộp 3                                 |  <-- (Block)
-----------------------------------------

giải thích chi tiết:
A. Block-level Elements (Phần tử dạng khối): <div>
Các thẻ <div> có thuộc tính display: block.
Đặc điểm: Luôn bắt đầu trên một dòng mới và kéo dài hết toàn bộ chiều ngang của vùng chứa (container).
Trong bài: "Hộp 1", "Hộp 2" và "Hộp 3" mỗi cái đứng riêng biệt trên một dòng và chiếm trọn chiều ngang.
B. Inline Elements (Phần tử dạng nội dòng): <span>, <strong>
Các thẻ <span> và <strong> có thuộc tính display: inline.
Đặc điểm: Không bắt đầu trên dòng mới. Chúng chỉ chiếm vừa đủ chiều ngang của nội dung bên trong và cho phép các phần tử inline khác nằm cùng hàng với mình.
Trong bài:
Text A và Text B đều là span, nên chúng nằm sát cạnh nhau trên cùng một dòng.
Text C và Text D (strong cũng là inline) nằm sát cạnh nhau trên cùng một dòng.
Tại sao Text A không nằm cùng dòng với Hộp 1? Vì Hộp 1 là div (block), nó ép mọi thứ sau nó phải xuống dòng.

Câu A4
1. Sự khác nhau giữa <thead>, <tbody>, và <tfoot>
Đây là các thẻ ngữ nghĩa (semantic tags) dùng để phân nhóm nội dung trong một bảng (<table>):

<thead> (Table Header): Dùng để chứa các dòng tiêu đề của bảng (thường chứa thẻ <th>). Nó giúp xác định nội dung của các cột phía dưới.
<tbody> (Table Body): Chứa phần dữ liệu chính của bảng. Đây là nơi chứa hầu hết nội dung thực tế. Một bảng có thể có nhiều <tbody> để phân đoạn dữ liệu.
<tfoot> (Table Footer): Dùng để chứa phần tổng kết, ghi chú cuối bảng hoặc tổng cộng các con số ở phía trên.
Lợi ích kỹ thuật:

Khi in ấn: Nếu bảng dài quá một trang, trình duyệt có thể tự động lặp lại <thead> và <tfoot> ở đầu và cuối mỗi trang giấy.
Cuộn trang: Trong một số giao diện CSS nâng cao, bạn có thể giữ cố định <thead> và cho phép <tbody> cuộn bên dưới nó.
2. Tại sao KHÔNG NÊN dùng <table> để tạo layout trang web?
Dùng bảng để chia cột, tạo sidebar hay header cho cả trang web là một cách làm cũ kỹ và có ít nhất 3 lý do quan trọng để tránh:

Lý do 1: Khả năng tiếp cận (Accessibility - ARIA)
Các trình đọc màn hình (Screen Reader) dành cho người khiếm thị sẽ đọc bảng theo cấu trúc hàng và cột (ví dụ: "Hàng 1, cột 1"). 
Nếu bạn dùng bảng để làm layout, trình đọc sẽ thông báo các thông tin kỹ thuật gây nhiễu, khiến người dùng không thể hiểu được trình tự nội dung thực tế của trang web.

Lý do 2: Không linh hoạt trên thiết bị di động (Lack of Responsiveness)
Bảng có cấu trúc rất cứng nhắc. Khi xem trên màn hình điện thoại nhỏ, các cột trong bảng không thể tự động "xếp chồng" lên nhau một cách dễ dàng như các thẻ <div> sử dụng Flexbox hay CSS Grid. Điều này làm trang web bị vỡ giao diện hoặc người dùng phải kéo ngang rất khó chịu.

Lý do 3: Tốc độ tải nội dung (Rendering Speed)
Trình duyệt thường xử lý bảng theo cách "đợi dữ liệu": Trong nhiều trường hợp, trình duyệt cần tải xong toàn bộ nội dung trong thẻ <table> thì mới bắt đầu hiển thị lên màn hình. Điều này khiến người dùng cảm thấy trang web tải chậm hơn đáng kể so với việc dùng HTML5 và CSS hiện đại.

Lý do 4: Tối ưu hóa công cụ tìm kiếm (SEO)
Các bot của Google hay Bing sử dụng cấu trúc HTML để hiểu đâu là nội dung quan trọng. Việc lồng ghép hàng tầng lớp lớp các thẻ <table>, <tr>, <td> chỉ để dàn trang khiến cấu trúc mã nguồn (HTML) trở nên rất cồng kềnh, làm "loãng" nội dung thực tế và gây khó khăn cho việc lập chỉ mục SEO.

Lời khuyên: Hãy sử dụng Flexbox hoặc CSS Grid để tạo layout, và chỉ dùng <table> khi bạn thực sự muốn hiển thị dữ liệu dạng bảng (như danh sách học sinh, bảng giá, báo cáo tài chính).

Câu C1
Cấu trúc HTML cho trang chi tiết sản phẩm (giống trang sản phẩm Shopee/Tiki). Trang bao gồm:
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Chi tiết sản phẩm</title>
</head>
<body>

    <!-- Header chứa logo và thanh điều hướng chính -->
    <header>
        <nav> <!-- nav: Khu vực điều hướng toàn trang -->
            <ul>
                <li><a href="/">Trang chủ</a></li>
                <li><a href="/category">Danh mục</a></li>
            </ul>
        </nav>
    </header>

    <!-- Breadcrumb: Chỉ dẫn vị trí của người dùng trong hệ thống website -->
    <nav aria-label="breadcrumb"> <!-- nav với aria-label để phân biệt với nav chính -->
        <ol> <!-- ol: Danh sách có thứ tự vì breadcrumb thể hiện phân cấp -->
            <li><a href="/">Trang chủ</a></li>
            <li><a href="/dien-thoai">Điện thoại</a></li>
            <li aria-current="page">iPhone 16</li> <!-- aria-current: Đánh dấu trang hiện tại -->
        </ol>
    </nav>

    <!-- Nội dung chính của trang web -->
    <main> <!-- main: Bao bọc nội dung quan trọng nhất và duy nhất của trang -->
        
        <!-- Article: Đại diện cho một đơn vị nội dung độc lập (ở đây là toàn bộ thông tin sản phẩm) -->
        <article itemscope itemtype="https://schema.org/Product"> 
            
            <div class="product-container">
                <!-- Khu vực hình ảnh -->
                <section id="image-gallery"> <!-- section: Phân đoạn nội dung có cùng chủ đề -->
                    <figure> <!-- figure: Bao bọc nội dung minh họa như ảnh, biểu đồ -->
                        <img src="main.jpg" alt="iPhone 16 mặt trước">
                        <figcaption>Ảnh mặt trước iPhone 16</figcaption> <!-- figcaption: Chú thích cho ảnh -->
                    </figure>
                    <div class="thumbnails">
                        <img src="img1.jpg" alt="Ảnh góc nghiên">
                        <img src="img2.jpg" alt="Ảnh mặt sau">
                        <img src="img3.jpg" alt="Ảnh cạnh bên">
                        <img src="img4.jpg" alt="Ảnh hộp đựng">
                    </div>
                </section>

                <!-- Thông tin chi tiết sản phẩm -->
                <section id="product-details">
                    <h1 itemprop="name">iPhone 16 Pro Max 256GB</h1> <!-- h1: Tiêu đề quan trọng nhất, duy nhất (Tên sản phẩm) -->
                    
                    <div class="rating"> <!-- Chứa số sao đánh giá -->
                        <span class="stars">★★★★★</span>
                        <small>(125 đánh giá)</small> <!-- small: Dành cho các ghi chú phụ, bản quyền -->
                    </div>

                    <p class="price"> <!-- p: Một đoạn văn chứa giá cả -->
                        <strong itemprop="price">30.000.000đ</strong> <!-- strong: Nhấn mạnh tầm quan trọng (giá tiền) -->
                    </p>

                    <div class="short-description">
                        <h2>Mô tả sản phẩm</h2> <!-- h2: Tiêu đề cấp 2 cho các phân đoạn lớn -->
                        <p>Thông tin mô tả vắn tắt về các tính năng nổi bật...</p>
                    </div>
                </section>
            </div>

            <!-- Bảng thông số kỹ thuật -->
            <section id="specifications">
                <h2>Thông số kỹ thuật</h2>
                <table> <!-- table: Dùng để hiển thị dữ liệu dạng bảng/thống kê -->
                    <thead> <!-- thead: Nhóm các tiêu đề cột -->
                        <tr>
                            <th>Đặc tính</th>
                            <th>Thông số</th>
                        </tr>
                    </thead>
                    <tbody> <!-- tbody: Nhóm các dòng dữ liệu -->
                        <tr>
                            <td>Màn hình</td>
                            <td>6.7 inch, OLED</td>
                        </tr>
                        <tr>
                            <td>Chipset</td>
                            <td>A18 Pro</td>
                        </tr>
                    </tbody>
                </table>
            </section>

            <!-- Khu vực đánh giá của khách hàng -->
            <section id="customer-reviews">
                <h2>Đánh giá từ khách hàng</h2>
                <article class="user-comment"> <!-- Mỗi bình luận là một bài viết độc lập nhỏ -->
                    <header>
                        <strong>Nguyễn Văn A</strong>
                        <time datetime="2024-10-20">20/10/2024</time> <!-- time: Giúp máy tính hiểu định dạng ngày tháng -->
                    </header>
                    <p>Sản phẩm dùng rất tốt, đóng gói kỹ.</p>
                </article>
            </section>

        </article>

        <!-- Aside: Nội dung liên quan gián tiếp nhưng không nằm trong luồng nội dung chính -->
        <aside id="related-products"> <!-- aside: Thường dùng cho sidebar, quảng cáo, liên quan -->
            <h2>Sản phẩm tương tự</h2>
            <ul> <!-- ul: Danh sách không thứ tự (các sản phẩm gợi ý) -->
                <li>
                    <a href="/samsung-s24">Samsung Galaxy S24</a>
                </li>
            </ul>
        </aside>

    </main>

    <!-- Footer: Chứa thông tin liên hệ, bản quyền, liên kết phụ -->
    <footer>
        <p>&copy; 2024 Tiki Clone. All rights reserved.</p>
        <address> <!-- address: Thẻ đặc biệt để cung cấp thông tin liên hệ -->
            Email: support@tiki.vn
        </address>
    </footer>

</body>
</html>


Câu C2

Quan điểm "dùng `<div>` cho mọi thứ" thực chất là một lối tư duy ưu tiên sự tiện lợi nhất thời nhưng bỏ qua các tiêu chuẩn kỹ thuật quan trọng của web hiện đại.

Dưới đây là hai lý do cốt lõi để phản biện luận điểm đó:

Thứ nhất, về mặt **SEO (Tối ưu hóa công cụ tìm kiếm)**, các thuật toán của Google hay Bing không ưu tiên việc đọc tên Class để hiểu ý nghĩa nội dung. 
Semantic HTML cung cấp "bản đồ" cấu trúc cho bộ máy tìm kiếm. Một tiêu đề nằm trong thẻ `<h1>` sẽ có giá trị cao hơn hẳn một `<div class="title">`, 
giúp trang web của bạn có thứ hạng tốt hơn khi người dùng tìm kiếm từ khóa.
Thứ hai, về **Tính tiếp cận (Accessibility)**, đây là yếu tố quan trọng đối với người dùng sử dụng trình đọc màn hình (Screen Reader). 
Khi gặp thẻ `<nav>`, máy tính sẽ thông báo: "Đây là khu vực điều hướng". Ngược lại, nếu chỉ dùng `<div>`, người khiếm thị sẽ lạc lối trong một "rừng" dữ liệu không phân cấp, 
khiến sản phẩm của bạn thiếu tính nhân văn và mất đi một lượng người dùng tiềm năng.
**Ví dụ chứng minh:** Hãy thử so sánh thẻ `<button>` và `<div class="btn">`. Với thẻ `<button>` mặc định, người dùng có thể dùng phím **Tab** để di chuyển tới và nhấn **Enter** để kích hoạt. Nếu dùng `<div>`, 
bạn buộc phải viết thêm rất nhiều mã JavaScript chỉ để tái lập lại những hành vi căn bản này. Việc này không những tốn thời gian hơn là học thẻ mới mà còn dễ gây lỗi.
Tuy nhiên, điều đó không có nghĩa là chúng ta bài trừ `<div>`. **Trường hợp `<div>` vẫn phù hợp nhất** là khi bạn cần các phần tử bọc (wrapper/container) thuần túy để phục vụ 
mục đích dàn trang (CSS Grid/Flexbox) hoặc tạo kiểu (styling) mà không mang ý nghĩa về mặt nội dung, 
chẳng hạn như tạo một lớp nền lửng hoặc các hộp chứa để căn chỉnh vị trí các thành phần. Trong những tình huống trung lập này, `<div>` chính là sự lựa chọn đúng đắn.
