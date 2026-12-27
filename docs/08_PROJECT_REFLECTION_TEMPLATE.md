# 08. Tổng kết và bài học

## Phản tư

**Khó khăn và cách vượt qua** (ví dụ cụ thể)

Trong quá trình thực hiện đề tài, nhóm gặp một số khó khăn chính:

- **Dữ liệu thiếu và chất lượng dữ liệu:** Bộ dữ liệu Framingham ban đầu có các giá trị thiếu ở một số biến như `BPMeds`, `cigsPerDay`, `totChol`, `BMI`, `heartRate` và `glucose`. Nhóm đã sử dụng phương pháp điền giá trị 0 đối với `BPMeds` và trung vị đối với các biến định lượng để hoàn thiện dữ liệu trước khi phân tích.

- **Mất cân bằng dữ liệu:** Số lượng đối tượng không xuất hiện biến cố bệnh động mạch vành lớn hơn đáng kể so với nhóm có biến cố. Điều này khiến mô hình ban đầu gặp khó khăn trong việc nhận diện nhóm có nguy cơ. Nhóm đã áp dụng kỹ thuật oversampling trên tập huấn luyện nhằm cải thiện khả năng nhận diện nhóm thiểu số.

- **Đánh giá mô hình:** Nhóm nhận thấy Accuracy không đủ để phản ánh toàn diện hiệu quả dự đoán trong bài toán có dữ liệu mất cân bằng. Vì vậy, nhóm sử dụng thêm Precision, Recall, Specificity, F1-score và ROC-AUC để đánh giá mô hình. Sau tiền xử lý và cân bằng dữ liệu, mô hình đạt Recall 69,29% và ROC-AUC 0,7477.

- **Diễn giải kết quả:** Việc giải thích ảnh hưởng của từng yếu tố nguy cơ không thể chỉ dựa vào chỉ số dự đoán. Nhóm sử dụng Odds Ratio (OR), p-value và SHAP để đánh giá mối liên quan thống kê và mức đóng góp của các biến đối với dự đoán.

**Quyết định sẽ làm khác** (và lý do)

Nếu thực hiện lại nghiên cứu, nhóm sẽ cải thiện quy trình ở một số điểm:

- Chia dữ liệu thành tập huấn luyện và kiểm tra trước khi thực hiện các bước ước lượng giá trị thay thế, chuẩn hóa và cân bằng dữ liệu. Các tham số tiền xử lý chỉ được
