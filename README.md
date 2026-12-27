# Ứng dụng hồi quy Logistic đánh giá các yếu tố nguy cơ bệnh động mạch vành

Dự án học phần **Thống kê Y sinh và Khoa học Dữ liệu (BSDS)**.

## 1. Mục tiêu dự án

Dự án ứng dụng mô hình hồi quy Logistic nhị phân để đánh giá mối liên quan giữa các yếu tố nguy cơ lâm sàng và khả năng xuất hiện biến cố bệnh động mạch vành trong 10 năm.

Các mục tiêu cụ thể:
- Xác định và đánh giá mối liên quan giữa các yếu tố lâm sàng với biến cố bệnh động mạch vành.
- Ước lượng Odds Ratio (OR) và giá trị p của các biến giải thích.
- Xây dựng mô hình hồi quy Logistic dự đoán biến cố bệnh động mạch vành.
- Đánh giá hiệu năng mô hình bằng các chỉ số thống kê và phân tích khả năng giải thích kết quả bằng SHAP.

## 2. Mô tả dữ liệu

Nguồn dữ liệu: Framingham Heart Study.

- Số quan sát ban đầu: 4.240.
- Số biến ban đầu: 16.
- Số quan sát sau làm sạch: 4.226.
- Biến kết cục: `TenYearCHD`, biểu thị tình trạng xuất hiện biến cố bệnh động mạch vành trong 10 năm.
- Các biến giải thích: `male`, `age`, `cigsPerDay`, `BPMeds`, `prevalentStroke`, `diabetes`, `totChol`, `sysBP`, `BMI`, `glucose`.

Dữ liệu được sử dụng cho mục đích học tập và nghiên cứu thống kê. Quyền phân phối lại dữ liệu cần tuân theo điều kiện của nguồn cung cấp dữ liệu gốc.

## 3. Quy trình làm việc

Quy trình phân tích của nhóm:

Dữ liệu Framingham → Kiểm tra và làm sạch dữ liệu → Xử lý giá trị thiếu và ngoại lai → Phân tích dữ liệu khám phá (EDA) → Lựa chọn biến → Chia tập huấn luyện và kiểm tra → Chuẩn hóa và xử lý mất cân bằng lớp → Xây dựng hồi quy Logistic → Đánh giá mô hình → Diễn giải OR và SHAP.

Mô hình được đánh giá bằng Accuracy, Precision, Recall, Specificity, NPV, F1-score và ROC-AUC.

## 4. Cài đặt và thực thi

Yêu cầu môi trường:
- Python 3.
- Jupyter Notebook hoặc Google Colab.
- Các thư viện sử dụng trong phân tích: pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels và shap.

Hướng dẫn thực hiện:

1. Clone hoặc tải repository về máy.
2. Kiểm tra và đặt dữ liệu đầu vào tại đúng vị trí mà notebook yêu cầu.
3. Cài đặt các thư viện cần thiết.
4. Mở notebook trong thư mục `notebooks/`.
5. Chọn Restart Kernel and Run All để chạy toàn bộ quy trình từ đầu.
6. Kiểm tra kết quả phân tích và các biểu đồ được tạo ra.

Lưu ý: Đường dẫn dữ liệu cần được điều chỉnh theo cấu trúc repository. Notebook không nên phụ thuộc vào đường dẫn riêng trên máy cá nhân.

## 5. Giới hạn của nghiên cứu

- Dữ liệu Framingham không đại diện mặc nhiên cho toàn bộ dân số, đặc biệt là dân số Việt Nam.
- Việc xử lý mất cân bằng bằng oversampling có thể ảnh hưởng đến khả năng hiệu chuẩn xác suất dự đoán.
- Precision của mô hình đạt 26,59%, cho thấy còn nhiều trường hợp dự đoán dương tính giả.
- Báo cáo chưa trình bày đầy đủ khoảng tin cậy 95% cho các chỉ số đánh giá.
- Chưa có đánh giá đầy đủ về hiệu chuẩn xác suất và kiểm định chéo.
- Mô hình chỉ đánh giá mối liên quan và dự đoán nguy cơ, không chứng minh quan hệ nhân quả hoặc thay thế quyết định chuyên môn của bác sĩ.

---

## Lộ trình nộp

Giữ nguyên bảng lộ trình nộp của template gốc.

Xem [CONTRIBUTING.md](CONTRIBUTING.md), [rubric](docs/RUBRIC.md) và [checklist nộp bài](docs/SUBMISSION_CHECKLIST.md).

## Giấy phép

Giữ nguyên nội dung giấy phép theo template gốc. Không tự thay đổi giấy phép mã nguồn hoặc tài liệu.
