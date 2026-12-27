# 01. Câu hỏi lâm sàng

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Bệnh động mạch vành là một trong những vấn đề sức khỏe tim mạch quan trọng. Việc xác định các yếu tố nguy cơ từ dữ liệu lâm sàng có ý nghĩa trong đánh giá nguy cơ và hỗ trợ định hướng dự phòng bệnh.

Dữ liệu lâm sàng chứa nhiều yếu tố có khả năng liên quan đến bệnh động mạch vành như tuổi, giới tính, tình trạng hút thuốc, huyết áp, cholesterol, BMI và glucose. Tuy nhiên, cần đánh giá đồng thời ảnh hưởng của các yếu tố này để xác định những yếu tố có mối liên quan độc lập với kết cục bệnh.

Nghiên cứu sử dụng mô hình hồi quy Logistic đa biến trên bộ dữ liệu Framingham nhằm phân tích mối liên quan giữa các yếu tố nguy cơ và khả năng xuất hiện bệnh động mạch vành trong 10 năm. Điểm tập trung là khả năng diễn giải kết quả thông qua Odds Ratio (OR), khoảng tin cậy 95% và p-value, bên cạnh việc đánh giá hiệu năng dự đoán của mô hình.

**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

- Nhân viên y tế: có thêm thông tin tham khảo về các yếu tố nguy cơ liên quan đến bệnh động mạch vành.
- Nhà nghiên cứu y sinh: có cơ sở tham khảo khi phân tích dữ liệu lâm sàng và đánh giá các yếu tố nguy cơ.
- Người học và người làm phân tích dữ liệu y sinh: hiểu rõ hơn cách ứng dụng hồi quy Logistic trong nghiên cứu y học.

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

Các đối tượng trong bộ dữ liệu Framingham Heart Study, gồm 4.240 quan sát ban đầu với các thông tin lâm sàng và yếu tố nguy cơ tim mạch.

Sau quá trình làm sạch dữ liệu, bộ dữ liệu còn 4.226 quan sát được sử dụng cho phân tích.

Tiêu chí lựa chọn cụ thể theo độ tuổi hoặc bệnh nền: Không áp dụng — nghiên cứu sử dụng bộ dữ liệu thứ cấp có sẵn, báo cáo không quy định thêm tiêu chí tuyển chọn đối tượng.

**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

Các yếu tố nguy cơ và chỉ số lâm sàng được đưa vào mô hình hồi quy Logistic gồm 10 biến:

- Giới tính (male).
- Tuổi (age).
- Số điếu thuốc hút mỗi ngày (cigsPerDay).
- Sử dụng thuốc điều trị huyết áp (BPMeds).
- Tiền sử đột quỵ (prevalentStroke).
- Bệnh tiểu đường (diabetes).
- Cholesterol toàn phần (totChol).
- Huyết áp tâm thu (sysBP).
- Chỉ số khối cơ thể (BMI).
- Glucose máu (glucose).

**So sánh** (nhóm hoặc phương pháp tham chiếu)

So sánh giữa hai nhóm đối tượng theo biến kết cục:

- Nhóm có xuất hiện biến cố bệnh động mạch vành trong 10 năm (TenYearCHD = 1).
- Nhóm không xuất hiện biến cố bệnh động mạch vành trong 10 năm (TenYearCHD = 0).

Đối với từng yếu tố nguy cơ, nhóm tham chiếu là nhóm không có yếu tố nguy cơ hoặc mức tham chiếu tương ứng của biến đó.

**Kết cục** (biến đo, đơn vị, thời điểm)

Kết cục chính là tình trạng xuất hiện biến cố bệnh động mạch vành trong thời gian theo dõi 10 năm (TenYearCHD).

- Dạng biến: biến nhị phân.
- Giá trị 1: có xuất hiện biến cố bệnh động mạch vành trong 10 năm.
- Giá trị 0: không xuất hiện biến cố bệnh động mạch vành trong 10 năm.

Các kết quả phân tích bổ sung gồm Odds Ratio (OR), khoảng tin cậy 95%, p-value và xác suất dự đoán từ mô hình Logistic Regression.

**Câu hỏi nghiên cứu** (một câu hỏi chính)

Các yếu tố nguy cơ và chỉ số lâm sàng gồm giới tính, tuổi, tình trạng hút thuốc, sử dụng thuốc điều trị huyết áp, tiền sử đột quỵ, bệnh tiểu đường, cholesterol toàn phần, huyết áp tâm thu, BMI và glucose có mối liên quan như thế nào với khả năng xuất hiện biến cố bệnh động mạch vành trong 10 năm ở các đối tượng thuộc bộ dữ liệu Framingham, khi được phân tích bằng mô hình hồi quy Logistic đa biến?

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

- H0: Các yếu tố nguy cơ được đưa vào mô hình không có mối liên quan có ý nghĩa thống kê với kết cục bệnh động mạch vành trong 10 năm sau khi đã hiệu chỉnh đồng thời các biến còn lại. Tương ứng, các hệ số hồi quy β của các biến bằng 0 (OR = 1).
- Ha: Có ít nhất một yếu tố nguy cơ có mối liên quan có ý nghĩa thống kê với kết cục bệnh động mạch vành trong 10 năm sau khi đã hiệu chỉnh các biến còn lại. Tương ứng, có ít nhất một hệ số hồi quy β khác 0 (OR khác 1).

Ngưỡng ý nghĩa thống kê: α = 0,05.

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

Nghiên cứu kỳ vọng xác định được những yếu tố có mối liên quan độc lập với biến cố bệnh động mạch vành trong 10 năm, đồng thời định lượng mức độ liên quan thông qua OR và khoảng tin cậy 95%.

Mô hình Logistic Regression cũng được sử dụng để ước tính xác suất xuất hiện biến cố bệnh động mạch vành, qua đó hỗ trợ minh họa khả năng ứng dụng phương pháp thống kê trong phân tích dữ liệu lâm sàng.

Kết quả chỉ có giá trị trong phạm vi bộ dữ liệu Framingham và thiết kế phân tích quan sát; không khẳng định quan hệ nhân quả và không thay thế đánh giá lâm sàng hoặc khuyến nghị chẩn đoán trực tiếp cho bệnh nhân..
