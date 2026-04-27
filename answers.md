Phần A:
Câu A1: file: introduction_html_universe.md
1
1.Người dùng nhập https://shopee.vn vào trình duyệt và nhấn enter
2.Trình duyệt(client) gửi yêu cầu DNS lookup để tìm địa chỉ IP của shopee.vn
3.DNS server(Máy chủ) nhận yêu cầu -> xử lý -> trả kết quả địa chỉ IP tương ứng
4.Render nhận HTML từ DNS server 
+HTML tạo DOM
+CSS  tạo CSSOM
+HTML và CSS tạo Render
5.Trình duyệt render và hiển thị trang web cho người dùng 
2
2.1Tab Network hiển thị:
2.2Danh sách tất cả các request (HTML, CSS, JS, ảnh…)
2.3Status Code (200, 404, 500…)
2.4Thời gian load của từng request
2.5Kích thước dữ liệu
2.6Loại tài nguyên (document, stylesheet, script, image…

Câu A2 file: visible_part_html.md
1.Không dùng<header> cho đầu trang 
2.Không dùng<nav> cho phần menu
3.Không dùng<main> cho nội dung chính
4.Không dùng<article> cho sản phầm
<header>
    <h1>ShopTLU</h1>
    <nav>
        <a href="/">Trang chủ</a>
        <a href="/products">Sản phẩm</a>
    </nav>
</header>

<main>
    <article>
        <h2>iPhone 16 Pro</h2>
        <p>25.990.000đ</p>
        <img src="iphone.jpg" alt="iPhone 16 Pro">
    </article>
</main>

<footer>© 2026 ShopTLU</footer>

Câu A3 file: visible_part_html.md
<div>Hộp 1</div> 
-> chiếm dòng 1
<span>Text A</span> 
<span>Text B</span>
-> xuống dòng 2 và Text A Text B nằm cạnh nhau
<div>Hộp 2</div>
-> chiếm dòng 3 
<span>Text C</span>
<strong>Text D</strong>
-> chiếm dòng 4 và Text C Text D nằm cạnh nhau
<div>Hộp 3</div>
-> chiếm dòng 5

Câu A4 file: tables_hyperlinks.md
<thead> header: Tiêu đề cột
<tbody> body: Dữ liệu chính
<tfoot> Footer: Tổng kết
Không nên dùng table làm layout vì:
1.Code khó đọc 
2.Không đúng senmantic HTML
3.Code khó sửa và bảo trì

Phần B
Câu B3:
Lỗi 1: <!DOCTYPE> sai → sửa thành <!DOCTYPE html>
Lỗi 2: Thiếu lang trong <html> → thêm lang="vi"
Lỗi 3: <title> không đóng → thêm </title>
Lỗi 4: <meta charset="utf8"> sai → sửa thành UTF-8
Lỗi 5: <h1> không đóng đúng → </h1>
Lỗi 6: Thẻ <a> không đóng → thêm </a>
Lỗi 7: <img> thiếu dấu ngoặc kép → src="iphone.jpg"
Lỗi 8: <img> thiếu thuộc tính alt
Lỗi 9: Thẻ <b> đóng sai vị trí → phải nằm trong <p>
Lỗi 10: Dùng <td> cho tiêu đề bảng → đổi thành <th>
Lỗi 11: Có 2 thẻ <main> → sai semantic → đổi cái thứ 2 thành <aside>
Lỗi 12: <footer> thiếu đóng thẻ <p>
Câu B4:
1.
3 thẻ semantic:
<nav> dùng cho thành điều hướng
<article> dùng cho nội dung chính
<footer> dùng cho chân trang
2 thẻ k dùng semantic:
<div>: thẻ không mang ngữ nghĩa, dùng để chia bố cục trang web
<span>: thẻ không mang ngữ nghĩa, dùng để định dạng một phần nhỏ trong văn bản
2.
Không tìm thấy thẻ<table>
không dùng<thead> và <tbody>
3.
<form> không hiển thị rõ <action> và <method>
không hiển thị thẻ <input> chỉ hiện thị <button>