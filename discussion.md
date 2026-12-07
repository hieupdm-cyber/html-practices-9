# 1. Tại sao trong thẻ <tr> của đặc vụ John Doe lại ít hơn thẻ <tr> của James Bond một thẻ <td>?
Bởi vì thẻ <td> chứa thông tin khu vực Châu Á ở hàng của James Bond đã sử dụng thuộc tính rowspan="2". Thuộc tính này cho phép ô đó chiếm vị trí trên hai hàng liên tiếp, bao gồm hàng của James Bond và John Doe. Do đó, hàng của John Doe chỉ cần khai báo 3 thẻ <td> cho 3 cột còn lại.

# 2. Sự khác biệt về mặt ngữ nghĩa và hiển thị mặc định giữa thẻ <th> và <td> là gì?
Tiêu chí	<th>	<td>
Tên đầy đủ	Table Header	Table Data
Ngữ nghĩa	Ô tiêu đề của hàng hoặc cột	Ô chứa dữ liệu thông thường
Độ đậm mặc định	In đậm	Bình thường
Căn chỉnh mặc định	Căn giữa	Căn theo hướng văn bản, thường là bên trái
Accessibility	Giúp trình đọc màn hình xác định tiêu đề liên quan đến dữ liệu	Cung cấp nội dung dữ liệu
Hỗ trợ rowspan và colspan	Có	Có