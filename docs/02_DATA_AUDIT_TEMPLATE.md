# 02. Kiểm toán dữ liệu

## Danh mục và nguồn gốc

**Danh mục dữ liệu** (tệp, định dạng, dung lượng, số bản ghi, số biến)

- Tên tệp dữ liệu gốc: `framingham.csv`.
- Định dạng: CSV.
- Số bản ghi ban đầu: 4.240.
- Số biến ban đầu: 16.
- Sau quá trình làm sạch: còn 4.226 bản ghi.
- Dữ liệu sau làm sạch được lưu thành tệp `framingham_clean.csv`.
- Dung lượng tệp: Chưa có thông tin trong báo cáo.

**Nguồn gốc** (nơi thu thập, thời gian, cách lấy)

Dữ liệu sử dụng trong nghiên cứu thuộc bộ dữ liệu Framingham Heart Study, chứa thông tin lâm sàng và các yếu tố nguy cơ tim mạch.

Bộ dữ liệu được nhóm sử dụng dưới dạng tệp CSV (`framingham.csv`) để thực hiện phân tích thống kê và xây dựng mô hình hồi quy Logistic.

Nơi tải dữ liệu cụ thể, thời điểm tải và phương thức thu thập dữ liệu gốc: Chưa được ghi nhận trong báo cáo.

**Giấy phép và quyền phân phối lại** (giấy phép, DUA; khai cả trong data/manifest.yml)

Báo cáo chưa cung cấp thông tin cụ thể về giấy phép sử dụng dữ liệu hoặc thỏa thuận sử dụng dữ liệu (DUA).

Quyền phân phối lại tệp dữ liệu: Chưa xác minh. Nhóm không khẳng định dữ liệu được phép phân phối lại khi chưa kiểm tra điều khoản của nguồn cung cấp.

**Tình trạng ẩn danh** (đã loại định danh nào, ai xác nhận)

Báo cáo không cung cấp thông tin về quy trình ẩn danh, các trường định danh đã loại bỏ hoặc người xác nhận tình trạng ẩn danh.

Không áp dụng việc tự xác nhận ẩn danh — nhóm chưa có tài liệu chứng minh quy trình này.

## FAIR

**Findable** (định danh, DOI, mô tả)

- Tên bộ dữ liệu: Framingham Heart Study Dataset.
- Tên tệp sử dụng: `framingham.csv`.
- Mô tả: Dữ liệu gồm các thông tin lâm sàng và yếu tố nguy cơ liên quan đến bệnh động mạch vành.
- DOI hoặc mã định danh dữ liệu: Chưa được cung cấp trong báo cáo.

**Accessible** (cách truy cập, điều kiện)

Dữ liệu được nhóm truy cập dưới dạng tệp CSV lưu trữ trên máy tính để phục vụ quá trình phân tích bằng Python và thư viện Pandas.

Địa chỉ nguồn tải dữ liệu và điều kiện truy cập cụ thể: Chưa được ghi nhận trong báo cáo.

**Interoperable** (định dạng mở, đơn vị, từ điển biến)

Dữ liệu sử dụng định dạng CSV, có thể đọc và xử lý bằng các công cụ phân tích dữ liệu phổ biến như Python và Pandas.

Các biến được sử dụng trong mô hình gồm:

- `male`: Giới tính.
- `age`: Tuổi.
- `cigsPerDay`: Số điếu thuốc hút mỗi ngày.
- `BPMeds`: Sử dụng thuốc điều trị huyết áp.
- `prevalentStroke`: Tiền sử đột quỵ.
- `diabetes`: Tình trạng tiểu đường.
- `totChol`: Cholesterol toàn phần.
- `sysBP`: Huyết áp tâm thu.
- `BMI`: Chỉ số khối cơ thể.
- `glucose`: Chỉ số glucose máu.
- `TenYearCHD`: Biến kết cục bệnh động mạch vành trong 10 năm.

Đơn vị đo và định nghĩa đầy đủ của toàn bộ 16 biến: Cần đối chiếu từ điển dữ liệu gốc.

**Reusable** (siêu dữ liệu, điều kiện tái sử dụng)

Dữ liệu được sử dụng cho mục đích học tập và nghiên cứu phân tích các yếu tố nguy cơ bệnh động mạch vành.

Việc tái sử dụng hoặc phân phối lại dữ liệu cần tuân thủ điều kiện của nguồn cung cấp. Giấy phép và điều kiện tái sử dụng cụ thể: Chưa xác minh.

## Chất lượng

**Dữ liệu thiếu** (tỷ lệ theo biến, cơ chế MCAR, MAR, MNAR và căn cứ)

Theo mã tiền xử lý, nhóm đã xử lý giá trị thiếu ở các biến:

- `BPMeds`: Điền giá trị 0.
- `cigsPerDay`: Điền bằng trung vị.
- `totChol`: Điền bằng trung vị.
- `BMI`: Điền bằng trung vị.
- `heartRate`: Điền bằng trung vị.
- `glucose`: Điền bằng trung vị.

Sau khi xử lý, nhóm sử dụng `isnull().sum()` để kiểm tra số lượng giá trị thiếu còn lại ở từng biến.

Tỷ lệ dữ liệu thiếu ban đầu theo từng biến và kết quả kiểm định cơ chế thiếu dữ liệu MCAR, MAR, MNAR: Chưa được trình bày trong báo cáo.

Do chưa có kết quả kiểm định, nhóm chưa đủ căn cứ để kết luận cơ chế thiếu dữ liệu thuộc MCAR, MAR hay MNAR.

**Ngoại lai và lỗi thiết bị** (cách phát hiện và quyết định xử lý)

Nhóm sử dụng phương pháp lọc theo ngưỡng giá trị để loại bỏ một số quan sát có chỉ số vượt ngưỡng:

- `totChol`: Giữ các giá trị nhỏ hơn 500.
- `sysBP`: Giữ các giá trị nhỏ hơn 250.
- `glucose`: Giữ các giá trị nhỏ hơn 300.

Các ngưỡng này được triển khai trực tiếp trong mã tiền xử lý bằng điều kiện lọc dữ liệu.

Báo cáo chưa cung cấp kết quả kiểm tra lỗi thiết bị hoặc căn cứ chuyên môn chi tiết để xác lập các ngưỡng trên. Vì vậy, chưa thể khẳng định tất cả các giá trị bị loại đều là lỗi đo lường.

**Nhật ký làm sạch** (mỗi quy tắc, số bản ghi bị ảnh hưởng)

| Quy tắc | Cách thực hiện | Số bản ghi bị ảnh hưởng |
|---|---|---|
| Loại bỏ biến `education` | Xóa cột khỏi dữ liệu | 1 biến |
| Xử lý thiếu `BPMeds` | Điền bằng 0 | Chưa thống kê |
| Xử lý thiếu `cigsPerDay` | Điền median | Chưa thống kê |
| Xử lý thiếu `totChol` | Điền median | Chưa thống kê |
| Xử lý thiếu `BMI` | Điền median | Chưa thống kê |
| Xử lý thiếu `heartRate` | Điền median | Chưa thống kê |
| Xử lý thiếu `glucose` | Điền median | Chưa thống kê |
| Lọc `totChol` | Giữ giá trị nhỏ hơn 500 | Chưa thống kê |
| Lọc `sysBP` | Giữ giá trị nhỏ hơn 250 | Chưa thống kê |
| Lọc `glucose` | Giữ giá trị nhỏ hơn 300 | Chưa thống kê |

Tổng số bản ghi ban đầu: 4.240.

Tổng số bản ghi sau làm sạch: 4.226.

Tổng số bản ghi giảm: 14.

Tệp dữ liệu sau làm sạch: `framingham_clean.csv`.
