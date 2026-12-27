# 05. Kế hoạch phân tích thống kê (SAP)

## Biến và phương pháp

**Biến kết cục** (tên cột, kiểu, đơn vị)

Biến kết cục của nghiên cứu là `TenYearCHD`.

- Kiểu dữ liệu: Biến nhị phân (Binary).
- Giá trị 0: Không xuất hiện biến cố bệnh động mạch vành trong thời gian theo dõi 10 năm.
- Giá trị 1: Xuất hiện biến cố bệnh động mạch vành trong thời gian theo dõi 10 năm.
- Đơn vị: Không áp dụng — đây là biến phân loại nhị phân, không phải đại lượng đo liên tục.

**Biến giải thích và gây nhiễu** (lý do chọn)

Nghiên cứu sử dụng 10 biến giải thích đầu vào:

| Tên biến | Ý nghĩa | Lý do lựa chọn |
|---|---|---|
| `male` | Giới tính | Đặc điểm nhân khẩu học có liên quan đến nguy cơ tim mạch |
| `age` | Tuổi | Yếu tố nguy cơ quan trọng của bệnh tim mạch |
| `cigsPerDay` | Số điếu thuốc hút mỗi ngày | Phản ánh mức độ phơi nhiễm với thuốc lá |
| `BPMeds` | Sử dụng thuốc điều trị huyết áp | Liên quan đến tình trạng tăng huyết áp và điều trị |
| `prevalentStroke` | Tiền sử đột quỵ | Phản ánh tiền sử bệnh lý tim mạch - mạch máu |
| `diabetes` | Tình trạng tiểu đường | Yếu tố nguy cơ chuyển hóa |
| `totChol` | Cholesterol toàn phần | Phản ánh tình trạng lipid máu |
| `sysBP` | Huyết áp tâm thu | Chỉ số liên quan đến tình trạng huyết áp |
| `BMI` | Chỉ số khối cơ thể | Phản ánh tình trạng thể trạng |
| `glucose` | Chỉ số glucose máu | Phản ánh tình trạng chuyển hóa đường |

Các biến được đưa đồng thời vào mô hình hồi quy Logistic nhằm đánh giá mối liên quan giữa từng yếu tố và biến kết cục sau khi điều chỉnh theo các biến còn lại.

Lưu ý: Trong nghiên cứu này, các biến được xem là biến giải thích/biến điều chỉnh trong mô hình. Chưa có phân tích nhân quả riêng để xác định tất cả chúng đều là yếu tố gây nhiễu.

**Phương pháp chính** (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy)

Phương pháp chính là hồi quy Logistic nhị phân (Binary Logistic Regression), phù hợp với biến kết cục `TenYearCHD` có hai giá trị 0 và 1.

Mô hình ước lượng xác suất xuất hiện biến cố bệnh động mạch vành trong 10 năm dựa trên 10 biến giải thích.

Cỡ hiệu ứng được trình bày thông qua:
- Hệ số hồi quy Logistic (β).
- Odds Ratio (OR) = exp(β).
- Giá trị p để đánh giá ý nghĩa thống kê.
- Khoảng tin cậy 95% của OR để thể hiện mức độ bất định của ước lượng.

Ngưỡng ý nghĩa thống kê dự kiến sử dụng là 0,05. Tuy nhiên, báo cáo cần ghi rõ đây là ngưỡng áp dụng trong phân tích, không khẳng định đã được đăng ký trước nếu nhóm chưa có kế hoạch M2 ban đầu.

Hiệu năng dự đoán được đánh giá bằng Accuracy, Precision, Recall, Specificity, NPV, F1-score và ROC-AUC.

**Giả định và cách kiểm tra** (độc lập, phân phối, phương sai, tỷ lệ nguy cơ)

Các giả định và yêu cầu cần xem xét đối với hồi quy Logistic:

- **Tính độc lập:** Các quan sát cần độc lập với nhau. Kiểm tra thiết kế và cấu trúc dữ liệu để xác định có đối tượng bị ghi nhận lặp lại hay không.
- **Tuyến tính trên thang logit:** Các biến định lượng cần có mối quan hệ phù hợp với logit của xác suất biến cố. Có thể kiểm tra bằng Box-Tidwell hoặc biểu đồ phần dư.
- **Đa cộng tuyến:** Kiểm tra mối tương quan giữa các biến giải thích và hệ số VIF để phát hiện đa cộng tuyến nghiêm trọng.
- **Quan sát ảnh hưởng:** Kiểm tra phần dư và Cook's distance để phát hiện những quan sát có ảnh hưởng lớn đến kết quả ước lượng.
- **Phân tách hoàn toàn:** Kiểm tra hiện tượng complete separation hoặc quasi-complete separation trong quá trình ước lượng.

Báo cáo hiện tại chưa trình bày đầy đủ kết quả kiểm tra tất cả các giả định trên. Do đó, cần bổ sung kết quả kiểm tra trước khi kết luận mô hình đáp ứng đầy đủ các yêu cầu.

## Cỡ mẫu và dự phòng

**Cỡ mẫu và lực kiểm định** (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)

Nghiên cứu sử dụng bộ dữ liệu Framingham với:

- Số quan sát ban đầu: 4.240.
- Số quan sát sau làm sạch: 4.226.
- Tỷ lệ chia dữ liệu: 80% huấn luyện và 20% kiểm tra.
- Tập huấn luyện: 3.380 quan sát.
- Tập kiểm tra: 846 quan sát.

Nghiên cứu sử dụng dữ liệu thứ cấp có sẵn, không thực hiện tuyển mẫu mới.

Báo cáo chưa cung cấp tính toán cỡ mẫu tiên nghiệm hoặc phân tích lực kiểm định trước khi thực hiện nghiên cứu. Vì vậy, không khẳng định cỡ mẫu 4.226 đã được xác định dựa trên một mức lực kiểm định cụ thể
