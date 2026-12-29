# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Chọn 1 (chuỗi) | In 4 dòng bảng cước theo xe đang chọn | Không có |
| 2. Chọn loại xe | Chọn 2, nhập 4 hoặc 7 (chuỗi) | Đang tính cho xe 4 chỗ hoặc xe 7 chỗ | Lỗi: Loại xe phải là 4 hoặc 7 |
| 3. Tính cước một chuyến | Chọn 3, nhập quãng đường km (chuỗi) | Ví dụ: 12.5 km \| bậc 3 \| 188.200đ | Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân |
| 4. Tính cước nhiều chuyến | Chọn 4, nhập các chuyến cách nhau dấu ; | In từng chuyến và Tổng n chuyến: cước | Lỗi: Chưa nhập chuyến nào; hoặc lỗi Chuyến thứ k khi có chuyến sai |
| 5. Thoát | Chọn 5 | Tạm biệt! | Không có |

## 2. Luồng chương trình và menu phụ

- Khởi tạo loại xe mặc định là 4 chỗ.
- Lặp menu chính 1 đến 5:
  - Chọn 1: in bảng cước của xe hiện tại.
  - Chọn 2: vào menu phụ nhập loại xe (4 hoặc 7), hợp lệ thì cập nhật xe, sai thì báo lỗi.
  - Chọn 3: nhập quãng đường, kiểm tra hợp lệ, tra bậc và tính cước rồi in ra.
  - Chọn 4: tách chuỗi theo dấu ;, kiểm tra từng chuyến. Nếu có 1 chuyến sai thì báo lỗi ngay, không in các chuyến trước đó và không in tổng.
  - Chọn 5: in Tạm biệt! và dừng.
  - Nhập khác 1 đến 5: báo lựa chọn không hợp lệ.

## 3. bisect_left hay bisect_right: bảng bậc

Với LIMITS = [10, 100, 300] (đơn vị 0.1 km):

| Quãng đường (km) | Giá trị 0.1 km | bisect_left | bisect_right |
|---|---|---|---|
| 1.0 | 10 | 0 (bậc 1) | 1 (bậc 2) |
| 1.1 | 11 | 1 (bậc 2) | 1 (bậc 2) |
| 10.0 | 100 | 1 (bậc 2) | 2 (bậc 3) |
| 10.1 | 101 | 2 (bậc 3) | 2 (bậc 3) |
| 30.0 | 300 | 2 (bậc 3) | 3 (bậc 4) |
| 30.1 | 301 | 3 (bậc 4) | 3 (bậc 4) |

Chọn bisect_left vì quy tắc "đến ngưỡng" thì đúng tại ngưỡng vẫn nằm ở bậc dưới (1.0 km ở bậc 1, 10.0 km ở bậc 2, 30.0 km ở bậc 3).

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

Giải thuật: tìm bậc cuối của chuyến đi, sau đó duyệt qua từng bậc từ bậc đầu đến bậc cuối. Ở mỗi bậc chỉ lấy phần quãng đường nằm trong bậc đó nhân với đơn giá của bậc rồi chia nguyên cho 10, cộng dồn lại.

Chạy tay chuyến 12.5 km (tenths = 125), xe 4 chỗ:
- Bậc 1 (0 đến 10): 10 * 12000 // 10 = 12.000đ
- Bậc 2 (10 đến 100): 90 * 15800 // 10 = 142.200đ
- Bậc 3 (100 đến 125): 25 * 13600 // 10 = 34.000đ
- Tổng: 12.000 + 142.200 + 34.000 = 188.200đ

Lưu theo đơn vị 0.1 km (số nguyên) để tránh sai số số thực khi so sánh ngưỡng và tính tiền.

## 5. Thêm bậc mới; Big-O

Khi thêm bậc mới chỉ cần thêm ngưỡng vào LIMITS và thêm đơn giá tương ứng vào RATES, không phải sửa nhiều nhánh điều kiện như if ... elif cũ.

Độ phức tạp tra bậc bằng bisect_left là O(log B) với B là số ngưỡng.
