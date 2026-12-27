# # ỨNG DỤNG MÔ HÌNH HỒI QUY LOGISTIC ĐÁNH GIÁ CÁC YẾU TỐ NGUY CƠ BỆNH ĐỘNG MẠCH VÀNH TỪ DỮ LIỆU LÂM SÀNG

**Nhóm 11 – Ngành Kỹ thuật Y sinh**  
**Học phần:** Phương pháp thống kê dữ liệu y sinh  
**Giảng viên hướng dẫn:** TS. Trần Anh Vũ; TS. Hoàng Quang Huy  
**Thành viên:** Vũ Hải Dương, Ngô Bá Ngọc

## 1. TÓM TẮT

Nghiên cứu ứng dụng mô hình hồi quy Logistic nhằm đánh giá các yếu tố nguy cơ và dự đoán khả năng mắc bệnh động mạch vành trong 10 năm dựa trên bộ dữ liệu Framingham Heart Study. Dữ liệu ban đầu gồm 4.240 quan sát với 16 cột, được làm sạch, phân tích khám phá và tiền xử lý trước khi đưa vào mô hình.

Quy trình nghiên cứu bao gồm thống kê mô tả, phân tích tương quan, lựa chọn đặc trưng, chuẩn hóa dữ liệu và cân bằng lớp trên tập huấn luyện. Mô hình được đánh giá bằng Accuracy, Precision, Recall, F1-score, Specificity và ROC-AUC. Đồng thời, nhóm sử dụng Odds Ratio (OR), kiểm định Wald và SHAP để phân tích mức độ ảnh hưởng của các biến.

Kết quả mô hình sau tiền xử lý đạt Accuracy 66,67%, Recall 69,29% và ROC-AUC 0,7477. Có bảy biến đạt ý nghĩa thống kê ở mức 0,05. Trong đó, tuổi, số điếu thuốc hút mỗi ngày, huyết áp tâm thu và giới tính nam là những yếu tố có mức ảnh hưởng nổi bật.

Nghiên cứu cho thấy hồi quy Logistic có thể kết hợp khả năng dự đoán với việc giải thích các yếu tố nguy cơ thông qua hệ số hồi quy, OR và SHAP. Tuy nhiên, mô hình vẫn có những hạn chế về dữ liệu, khả năng hiệu chuẩn xác suất và tính khái quát khi áp dụng vào thực tế lâm sàng.

## 2. ĐẶT VẤN ĐỀ

Bệnh động mạch vành là bệnh lý tim mạch nguy hiểm, hình thành do sự tích tụ mảng xơ vữa trong lòng động mạch vành, làm giảm lượng máu cung cấp cho cơ tim. Nguy cơ mắc bệnh chịu ảnh hưởng đồng thời từ nhiều yếu tố như tuổi, giới tính, huyết áp, cholesterol, đường huyết, hút thuốc và tiền sử bệnh lý.

Việc đánh giá từng chỉ số riêng lẻ không phản ánh đầy đủ nguy cơ tổng thể. Do đó, cần sử dụng phương pháp phân tích đa biến để xác định ảnh hưởng độc lập của từng yếu tố khi kiểm soát các biến còn lại.

Các thuật toán học máy phức tạp như Random Forest, SVM và XGBoost có thể cải thiện khả năng dự đoán nhưng thường khó diễn giải trực tiếp bằng các chỉ số thống kê truyền thống. Trong khi đó, hồi quy Logistic cho phép ước lượng hệ số hồi quy, Odds Ratio và giá trị p, đồng thời xây dựng hàm tính xác suất.

Từ những vấn đề trên, nhóm lựa chọn hồi quy Logistic kết hợp tiền xử lý dữ liệu và phương pháp SHAP nhằm đánh giá các yếu tố nguy cơ, cải thiện khả năng nhận diện nhóm có nguy cơ bệnh và xây dựng hàm dự đoán xác suất tự động.

## 3. PHƯƠNG PHÁP

### 3.1. Bộ dữ liệu nghiên cứu

Nghiên cứu sử dụng bộ dữ liệu công khai Framingham Heart Study gồm 4.240 quan sát và 16 cột, trong đó có 15 biến đầu vào và một biến mục tiêu TenYearCHD.

Biến mục tiêu nhận giá trị 1 nếu đối tượng có nguy cơ mắc bệnh động mạch vành trong 10 năm và 0 nếu không. Các biến đầu vào bao gồm thông tin nhân khẩu học, hành vi hút thuốc, tiền sử bệnh lý, huyết áp và các chỉ số xét nghiệm sinh hóa.

### 3.2. Quy trình làm sạch và phân tích dữ liệu

Dữ liệu thô được xử lý bằng Python qua các bước:

- Loại bỏ biến education do nhóm không sử dụng biến này trong mô hình.
- Điền giá trị khuyết thiếu bằng trung vị đối với các biến liên tục.
- Loại bỏ 14 bản ghi chứa giá trị ngoại lai theo các ngưỡng kiểm tra của nhóm, gồm huyết áp tâm thu lớn hơn 250 mmHg và cholesterol toàn phần lớn hơn 500 mg/dL.
- Xuất dữ liệu sạch gồm 4.226 quan sát và 15 cột.

Sau đó, nhóm thực hiện phân tích khám phá dữ liệu (EDA), bao gồm thống kê mô tả, khảo sát phân bố các biến và đánh giá sự mất cân bằng giữa hai lớp.

Kết quả cho thấy nhóm không mắc bệnh chiếm 84,95%, trong khi nhóm có nguy cơ mắc bệnh chiếm 15,05%, tương ứng tỷ lệ khoảng 5,64:1.

### 3.3. Tiền xử lý dữ liệu

Nhóm sử dụng ma trận tương quan Pearson để đánh giá mối liên hệ giữa các biến. Với ngưỡng |r| > 0,65, các biến diaBP, currentSmoker và prevalentHyp được loại bỏ do tương quan mạnh với những biến khác. Biến heartRate cũng bị loại do không đạt ý nghĩa thống kê trong phân tích đơn biến.

Mô hình cuối cùng sử dụng 10 biến: male, age, cigsPerDay, BPMeds, prevalentStroke, diabetes, totChol, sysBP, BMI và glucose.

Dữ liệu được chia theo tỷ lệ 80/20 có phân tầng, gồm 3.380 mẫu huấn luyện và 846 mẫu kiểm thử. Các biến được chuẩn hóa bằng StandardScaler. Để xử lý mất cân bằng lớp, nhóm sử dụng phương pháp nhân mẫu có hoàn lại trên riêng tập huấn luyện, tăng số mẫu bệnh từ 509 lên 2.871 để cân bằng với nhóm không bệnh.

### 3.4. Xây dựng và đánh giá mô hình

Nhóm sử dụng Logistic Regression thuộc thư viện Scikit-learn với tham số max_iter = 1000. Hai mô hình được xây dựng để so sánh: mô hình cơ bản và mô hình sau tiền xử lý.

Các chỉ số đánh giá gồm Accuracy, Precision, Recall, Specificity, NPV, F1-score và ROC-AUC. Ngoài ra, nhóm sử dụng kiểm định Wald để đánh giá ý nghĩa thống kê của các hệ số hồi quy.

Odds Ratio được tính theo công thức:

OR = exp(β)

Phương pháp SHAP được sử dụng để đánh giá mức đóng góp của từng biến đối với kết quả dự đoán.

Cuối cùng, nhóm xây dựng hàm Python sử dụng phương trình Logistic và bộ chuẩn hóa đã huấn luyện để tính xác suất nguy cơ trên ba hồ sơ bệnh nhân giả định.

## 4. KẾT QUẢ

### 4.1. Kết quả xử lý dữ liệu

Sau quá trình làm sạch, dữ liệu giảm từ 4.240 xuống 4.226 quan sát và không còn giá trị khuyết thiếu. Phân tích tương quan giúp lựa chọn 10 biến đầu vào nhằm hạn chế đa cộng tuyến.

Tập kiểm thử gồm 846 quan sát, trong đó có 719 mẫu không bệnh và 127 mẫu bệnh. Kiểm định tính đồng nhất giữa tập huấn luyện gốc và tập kiểm thử cho thấy cả 10 biến đều có p-value lớn hơn 0,05.

### 4.2. Đánh giá hiệu năng mô hình

Kết quả mô hình sau tiền xử lý trên tập kiểm thử:

| Chỉ số | Kết quả |
|---|---:|
| Accuracy | 66,67% |
| Precision | 26,59% |
| Recall | 69,29% |
| Specificity | 66,20% |
| NPV | 92,43% |
| F1-score | 38,43% |
| ROC-AUC | 0,7477 |

Mô hình nhận diện đúng 88/127 trường hợp có bệnh và 476/719 trường hợp không bệnh. Số ca âm tính giả là 39, giảm 75 ca so với mô hình cơ bản theo kết quả ghi nhận trong báo cáo gốc.

Việc cân bằng lớp giúp tăng khả năng nhận diện nhóm bệnh, mặc dù Accuracy giảm. Điều này cho thấy Accuracy đơn thuần chưa đủ để đánh giá mô hình trên dữ liệu y sinh mất cân bằng.

### 4.3. Phân tích hệ số hồi quy và Odds Ratio

Kết quả ước lượng cho thấy bảy biến đạt ý nghĩa thống kê ở mức 0,05:

| Biến | Odds Ratio | p-value |
|---|---:|---:|
| age | 1,7878 | <0,0001 |
| cigsPerDay | 1,3268 | <0,0001 |
| sysBP | 1,2837 | <0,0001 |
| male | 1,2355 | <0,0001 |
| BPMeds | 1,1003 | 0,0004 |
| prevalentStroke | 1,0808 | 0,0043 |
| totChol | 1,0654 | 0,0285 |
| glucose | 1,0635 | 0,0679 |
| diabetes | 1,0616 | 0,0858 |
| BMI | 1,0043 | 0,8839 |

Trong đó, tuổi là yếu tố có ảnh hưởng lớn nhất. Khi tuổi tăng thêm một độ lệch chuẩn (8,57 năm), Odds mắc bệnh tăng khoảng 1,79 lần, giữ các biến khác không đổi. Tiếp theo là số điếu thuốc hút mỗi ngày, huyết áp tâm thu và giới tính nam.

Ba biến glucose, diabetes và BMI chưa đạt ý nghĩa thống kê ở mức 0,05.

Lưu ý: Bảng kết quả trên là kết quả từ bản báo cáo gốc; khoảng tin cậy 95% của OR chưa được tính và cần bổ sung từ kết quả ước lượng thống kê.

### 4.4. Kết quả phân tích SHAP

Biểu đồ SHAP cho thấy age, cigsPerDay, male và sysBP là bốn biến có mức đóng góp trung bình lớn nhất vào kết quả dự đoán.

Một số khác biệt xuất hiện khi so sánh SHAP với Odds Ratio. Chẳng hạn, prevalentStroke có OR tương đối lớn nhưng mức đóng góp SHAP trung bình thấp do biến này xuất hiện với tần suất rất nhỏ trong dữ liệu.

Kết quả cho thấy OR và SHAP cung cấp hai góc nhìn bổ sung: OR thể hiện mức thay đổi tỷ số chênh khi một biến thay đổi, còn SHAP phản ánh mức đóng góp của biến vào dự đoán trên tập dữ liệu quan sát.

### 4.5. Kiểm thử hàm dự đoán

Nhóm xây dựng hàm Python để tính xác suất nguy cơ mắc bệnh trong 10 năm dựa trên 10 thông số đầu vào.

Ba kịch bản giả định cho kết quả:

| Kịch bản | Xác suất dự đoán |
|---|---:|
| Người trẻ, khỏe mạnh | 8,68% |
| Người trung niên, có nguy cơ lối sống | 70,19% |
| Người lớn tuổi, đa bệnh nền | 98,86% |

Xác suất dự đoán tăng theo mức độ tích lũy các yếu tố nguy cơ trong ba kịch bản. Tuy nhiên, do tập huấn luyện đã được cân bằng về tỷ lệ 50/50, các xác suất này chưa thể được xem là xác suất mắc bệnh thực tế trong cộng đồng.

## 5. BÀN LUẬN

Kết quả cho thấy hồi quy Logistic có khả năng kết hợp phân tích thống kê và dự đoán nguy cơ bệnh động mạch vành. Việc xử lý mất cân bằng lớp giúp tăng Recall từ mức rất thấp của mô hình cơ bản lên 69,29%, đồng thời giảm số trường hợp bệnh bị bỏ sót từ 114 xuống 39 theo báo cáo gốc.

Mặc dù Accuracy giảm từ khoảng 86% xuống 66,67%, đây không nhất thiết là kết quả tiêu cực. Trong bài toán sàng lọc nguy cơ bệnh, khả năng phát hiện người thực sự có bệnh có ý nghĩa quan trọng và cần được đánh giá đồng thời với số trường hợp báo động nhầm.

Kết hợp OR và SHAP giúp phân tích kết quả ở cả góc độ thống kê và giải thích mô hình. Tuổi, hút thuốc, huyết áp tâm thu và giới tính nam là những yếu tố nổi bật trong bộ dữ liệu nghiên cứu.

Tuy nhiên, nghiên cứu còn một số hạn chế:

- Bộ dữ liệu Framingham được thu thập từ quần thể nước ngoài, chưa đại diện đầy đủ cho người Việt Nam.
- Một số yếu tố quan trọng như tiền sử gia đình, LDL-C, HDL-C và điện tâm đồ không có trong dữ liệu.
- Việc điền giá trị thiếu được thực hiện trước khi chia Train/Test, có thể gây rò rỉ dữ liệu.
- Phương pháp nhân mẫu có hoàn lại không tạo thêm thông tin mới và có nguy cơ làm mô hình học quá sát các mẫu lặp.
- Nghiên cứu mới sử dụng một lần chia dữ liệu, chưa thực hiện kiểm định chéo.
- Chưa đánh giá hiệu chuẩn xác suất bằng Brier score hoặc các phương pháp tương đương.
- Chưa có khoảng tin cậy 95% cho các Odds Ratio.
- Mô hình chưa được kiểm định trên dữ liệu bệnh nhân thực tế tại bệnh viện.

Do đó, mô hình hiện tại phù hợp với mục đích nghiên cứu học thuật và hỗ trợ sàng lọc ban đầu, chưa thể thay thế đánh giá hoặc chẩn đoán của bác sĩ.

## 6. TÀI LIỆU THAM KHẢO

1. Wilson PW, D'Agostino RB, Levy D, et al. Prediction of coronary heart disease using risk factor categories. Circulation. 1998;97(18):1837-1847.
2. Wu H. Using logistic regression model to predict the future coronary heart disease. Theoretical and Natural Science. 2024;50:83-90.
3. Ogunpola A, Saeed F, Basurra S, et al. Machine Learning-Based Predictive Models for Detection of Cardiovascular Diseases. Diagnostics. 2024;14(2):144.
4. Zhang M, Wang H, Zhao J. Use machine learning models to identify and assess risk factors for coronary artery disease. PLoS One. 2024;19(9):e0307952.
5. Xi Y, Wang H, Sun N. Machine learning outperforms traditional logistic regression and offers new possibilities for cardiovascular risk prediction. Front Cardiovasc Med. 2022;9:1025705.
6. Hasan N, Bao Y. Comparing different feature selection algorithms for cardiovascular disease prediction. Health and Technology. 2021;11(1):49-62.

*Danh mục trên là các tài liệu tiêu biểu được chọn từ báo cáo gốc. Cần đối chiếu trích dẫn trong nội dung và bổ sung các tài liệu thực sự được sử dụng trước khi nộp chính thức.*
