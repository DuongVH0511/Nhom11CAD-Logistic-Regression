# 06. Đánh giá kết quả và mô hình

## Hiệu năng

**Chỉ số phù hợp** (ví dụ độ chệch và giới hạn đồng thuận; Se, Sp, PPV, NPV, AUC; RMSE, R²; tỷ số nguy cơ)

Nghiên cứu sử dụng mô hình hồi quy Logistic để dự đoán nguy cơ xuất hiện biến cố bệnh động mạch vành trong 10 năm từ dữ liệu Framingham.

Dữ liệu được chia thành tập huấn luyện và tập kiểm tra theo tỷ lệ 80:20. Tập kiểm tra gồm 846 quan sát. Nhóm sử dụng kỹ thuật oversampling trên tập huấn luyện để xử lý tình trạng mất cân bằng giữa hai lớp.

Các chỉ số đánh giá mô hình trên tập kiểm tra:

| Chỉ số | Kết quả |
|---|---:|
| Accuracy (Độ chính xác tổng thể) | 66,67% |
| Precision (Độ chính xác dự đoán dương) | 26,59% |
| Recall / Sensitivity (Độ nhạy) | 69,29% |
| Specificity (Độ đặc hiệu) | 66,20% |
| NPV (Giá trị dự đoán âm) | 92,43% |
| F1-score | 38,43% |
| ROC-AUC | 0,7477 |

Ma trận nhầm lẫn trên tập kiểm tra:

| | Dự đoán có biến cố | Dự đoán không có biến cố |
|---|---:|---:|
| Thực tế có biến cố | TP = 88 | FN = 39 |
| Thực tế không có biến cố | FP = 243 | TN = 476 |

Nhận xét:

- ROC-AUC = 0,7477 cho thấy mô hình có khả năng phân biệt hai nhóm ở mức tương đối.
- Recall = 69,29% cho thấy mô hình nhận diện được 69,29% số trường hợp thực tế có biến cố trong tập kiểm tra.
- Specificity = 66,20% cho thấy mô hình nhận diện đúng 66,20% số trường hợp thực tế không có biến cố.
- Precision = 26,59% cho thấy trong các trường hợp được mô hình dự đoán có biến cố, chỉ 26,59% thực sự thuộc nhóm có biến cố.
- NPV = 92,43% cho thấy giá trị dự đoán âm tương đối cao trong tập kiểm tra.

Nhìn chung, mô hình có khả năng nhận diện nhóm có biến cố tốt hơn so với mô hình cơ sở theo kết quả Recall được báo cáo, nhưng vẫn tồn tại tỷ lệ dự đoán dương tính giả đáng kể.

**Bất định** (khoảng tin cậy 95% cho mỗi chỉ số, cách tính)

Báo cáo hiện tại chưa trình bày khoảng tin cậy 95% cho Accuracy, Precision, Recall, Specificity, NPV, F1-score và ROC-AUC.

Do đó, chưa thể định lượng đầy đủ mức độ bất định của các chỉ số đánh giá.

Hướng bổ sung:
- Tính khoảng tin cậy 95% cho Accuracy, Precision, Recall, Specificity, NPV và F1-score bằng phương pháp Bootstrap trên tập kiểm tra.
- Tính khoảng tin cậy 95% cho ROC-AUC bằng phương pháp DeLong hoặc Bootstrap.
- Báo cáo rõ phương pháp tính và số lần lấy mẫu Bootstrap nếu sử dụng.

Đối với các hệ số hồi quy, cần trình bày Odds Ratio (OR) cùng khoảng tin cậy 95% để đánh giá mức độ chính xác của ước lượng.

**Chẩn đoán giả định** (đồ thị, kiểm tra và kết luận)

Mô hình hồi quy Logistic có các giả định và yêu cầu cần kiểm tra:

- Tính độc lập giữa các quan sát.
- Mối quan hệ tuyến tính giữa các biến định lượng và logit của xác suất xảy ra biến cố.
- Không có đa cộng tuyến nghiêm trọng giữa các biến độc lập.
- Không có quan sát ảnh hưởng quá lớn đến kết quả ước lượng.

Các kiểm tra phù hợp gồm:
- Kiểm tra tuyến tính trên thang logit đối với các biến định lượng.
- Tính hệ số VIF để đánh giá đa cộng tuyến.
- Kiểm tra các quan sát ảnh hưởng thông qua residuals và Cook's distance.
- Sử dụng ROC curve và ma trận nhầm lẫn để đánh giá khả năng phân biệt và phân loại.

Báo cáo hiện tại chưa cung cấp đầy đủ kết quả kiểm tra các giả định trên. Vì vậy, chưa đủ căn cứ để kết luận tất cả giả định của mô hình đã được đáp ứng.

## Rủi ro

**Hiệu chuẩn** (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do)

Mô hình hồi quy Logistic có khả năng xuất ra xác suất dự đoán biến cố bệnh động mạch vành trong 10 năm.

Tuy nhiên, nhóm đã sử dụng kỹ thuật oversampling để cân bằng lớp trong tập huấn luyện. Việc thay đổi phân bố lớp trong quá trình huấn luyện có thể làm ảnh hưởng đến khả năng hiệu chuẩn xác suất của mô hình khi áp dụng lên quần thể có tỷ lệ biến cố ban đầu khác biệt.

Báo cáo hiện chưa thực hiện đánh giá hiệu chuẩn bằng Calibration plot, Brier score hoặc kiểm định Hosmer–Lemeshow.

Do đó, chưa thể khẳng định các xác suất dự đoán phản ánh chính xác nguy cơ thực tế. C
