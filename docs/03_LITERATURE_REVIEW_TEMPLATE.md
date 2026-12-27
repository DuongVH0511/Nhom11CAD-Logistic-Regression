# 03. Tổng quan y văn

## Tìm kiếm

**Chiến lược tìm kiếm** (từ khoá, toán tử Boolean, cơ sở dữ liệu, ngày tìm)

Báo cáo sử dụng các tài liệu tham khảo liên quan đến dự đoán bệnh tim mạch và bệnh động mạch vành, tập trung vào hồi quy Logistic, các thuật toán học máy, mô hình Nomogram và phương pháp giải thích mô hình.

Các nhóm từ khóa phù hợp với phạm vi nghiên cứu:

- "Coronary artery disease" OR "Coronary heart disease".
- "Logistic regression" OR "Machine learning".
- "Risk prediction" OR "Risk factors".
- "Framingham Heart Study".
- "SHAP" OR "Nomogram".

Cơ sở dữ liệu và công cụ tìm kiếm tài liệu cụ thể, ngày tìm kiếm, số lượng tài liệu tìm được và quy trình sàng lọc: Chưa được ghi nhận trong báo cáo gốc.

**Công cụ AI đã dùng** (công cụ, mục đích; ghi vào prompts/)

ChatGPT được sử dụng trong quá trình hỗ trợ xây dựng và hoàn thiện tài liệu dự án, bao gồm:
- Hỗ trợ hệ thống hóa nội dung tổng quan y văn.
- Hỗ trợ diễn đạt và trình bày các phương pháp thống kê, học máy.
- Hỗ trợ xây dựng nội dung biểu mẫu và rà soát tính nhất quán giữa các phần báo cáo.

AI chỉ đóng vai trò hỗ trợ. Việc xác nhận nội dung khoa học, thông tin bài báo, số liệu và trích dẫn thuộc trách nhiệm của các thành viên nhóm.

Nhật ký prompt chi tiết: Được quản lý trong thư mục `prompts/`.

**Cách kiểm chứng trích dẫn** (đối chiếu thủ công tác giả, năm, DOI, số liệu gốc)

Danh mục tài liệu tham khảo trong báo cáo được sử dụng làm cơ sở để xác định các nghiên cứu liên quan.

Các thông tin cần đối chiếu trực tiếp với bài báo hoặc trang xuất bản gốc gồm:
- Tên tác giả và năm công bố.
- Tên bài báo và tên tạp chí.
- Thiết kế nghiên cứu và cỡ mẫu.
- Phương pháp thống kê hoặc học máy được sử dụng.
- Kết quả chính và các chỉ số đánh giá.
- DOI hoặc mã định danh của bài báo, nếu có.

Tình trạng mở và kiểm chứng toàn văn, DOI và số liệu gốc của từng tài liệu: Chưa được ghi nhận đầy đủ trong báo cáo. Không xem danh mục tài liệu tham khảo hiện tại là bằng chứng rằng toàn bộ trích dẫn đã được kiểm chứng.

## Bằng chứng

**Ma trận bằng chứng** (bảng: Tác giả/Năm, Thiết kế, Cỡ mẫu, Phương pháp, Kết quả chính, Hạn chế, DOI)

| Tác giả/Năm | Thiết kế | Cỡ mẫu | Phương pháp | Kết quả chính và hạn chế | DOI |
|---|---|---|---|---|---|
| Wilson et al. (1998) | Nghiên cứu dự đoán nguy cơ bệnh mạch vành | Chưa trích xuất | Phân tầng yếu tố nguy cơ | Nghiên cứu nền tảng về dự đoán bệnh mạch vành bằng các nhóm yếu tố nguy cơ. Chi tiết kết quả chưa được trích xuất trong báo cáo. | Chưa ghi nhận |
| Wu (2024) | Nghiên cứu dự đoán bệnh mạch vành | Chưa trích xuất | Hồi quy Logistic | Được báo cáo sử dụng làm nghiên cứu tham chiếu. AUC được báo cáo khoảng 0,73; cần đối chiếu toàn văn để xác nhận điều kiện đánh giá. | Chưa ghi nhận |
| Xi et al. (2022) | Nghiên cứu dự đoán nguy cơ tim mạch trên bệnh nhân tăng huyết áp | 143.043 | Học máy và hồi quy Logistic | So sánh mô hình học máy với hồi quy Logistic; tên bài báo cho biết học máy có kết quả dự đoán tốt hơn trong nghiên cứu. | 10.3389/fcvm.2022.1025705 |
| Ogunpola et al. (2024) | Nghiên cứu các mô hình dự đoán bệnh tim mạch | Chưa trích xuất | Các mô hình học máy | Tập trung vào ứng dụng mô hình học máy trong phát hiện bệnh tim mạch. Kết quả và hạn chế cụ thể chưa được trích xuất. | Chưa ghi nhận |
| Cao et al. (2025) | Nghiên cứu hồi cứu | Chưa trích xuất | Nomogram dự đoán tái hẹp trong stent sau PCI | Xây dựng mô hình Nomogram cho một kết cục tim mạch cụ thể; không phải cùng kết cục bệnh động mạch vành 10 năm của đề tài. | Chưa ghi nhận |
| Zhang et al. (2024) | Nghiên cứu đánh giá yếu tố nguy cơ bệnh động mạch vành | Chưa trích xuất | Các mô hình học máy | Tập trung sử dụng mô hình học máy để xác định và đánh giá yếu tố nguy cơ bệnh động mạch vành. | Chưa ghi nhận |
| Hasan và Bao (2021) | Nghiên cứu so sánh phương pháp lựa chọn đặc trưng | Chưa trích xuất | Các thuật toán lựa chọn đặc trưng | So sánh các thuật toán lựa chọn biến trong dự đoán bệnh tim mạch. | Chưa ghi nhận |

Lưu ý: Các thông tin cỡ mẫu, kết quả chi tiết, hạn chế và DOI chưa được báo cáo cung cấp thì cần được kiểm tra từ bài báo gốc trước khi xem là dữ liệu đã xác minh.

**Khoảng trống** (điều y văn chưa trả lời)

Qua phần tổng quan và so sánh các hướng nghiên cứu được trình bày trong báo cáo, nhóm xác định một số vấn đề:

1. Nhóm nghiên cứu sử dụng học máy như Random Forest, SVM và XGBoost thường tập trung vào hiệu năng dự đoán thông qua Accuracy và ROC-AUC, trong khi việc diễn giải trực tiếp mối liên quan của từng yếu tố nguy cơ thông qua hệ số hồi quy và Odds Ratio không phải trọng tâm của các mô hình này.

2. Các nghiên cứu sử dụng hồi quy Logistic có ưu điểm về khả năng diễn giải hệ số, OR và giá trị p, nhưng theo nhận xét trong báo cáo, nhiều nghiên cứu chủ yếu trình bày kết quả phân tích mà chưa triển khai phương trình thành hàm tính xác suất tự động để hỗ trợ xử lý nhiều hồ sơ.

3. Phương pháp Nomogram cho phép biểu diễn trọng số của các biến dưới dạng đồ họa, nhưng việc tra cứu và cộng điểm thủ công có thể gây bất tiện khi cần tính toán tự động trên nhiều hồ sơ.

4. Việc đánh giá đồng thời hệ số hồi quy, Odds Ratio, giá trị p và mức đóng góp đặc trưng bằng SHAP trong cùng một quy trình có thể giúp người đọc tiếp cận kết quả từ cả góc độ suy luận thống kê và giải thích dự đoán.

Từ các vấn đề trên, nhóm lựa chọn hồi quy Logistic kết hợp tiền xử lý dữ liệu và SHAP. Điểm triển khai của đề tài là xây dựng thêm hàm Python sử dụng phương trình hồi quy và bộ chuẩn hóa đã huấn luyện để tự động ước tính xác suất nguy cơ trên các hồ sơ đầu vào.

Đề tài không đặt mục tiêu khẳng định hồi quy Logistic có độ chính xác cao hơn các thuật toán học máy phức tạp. Mục tiêu là kết hợp khả năng diễn giải thống kê, đánh giá hiệu năng và triển khai tính toán tự động trong một quy trình phân tích dữ liệu lâm sàng.
