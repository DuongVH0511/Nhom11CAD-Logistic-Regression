# 07. Đánh giá đạo đức

## Phần A. Sàng lọc

**Có dữ liệu về người không (loại dữ liệu)**

Có. Nghiên cứu sử dụng dữ liệu thứ cấp từ bộ dữ liệu Framingham Heart Study, bao gồm thông tin lâm sàng và các yếu tố nguy cơ tim mạch của từng đối tượng.

Các biến được sử dụng gồm tuổi, giới tính, số điếu thuốc hút mỗi ngày, sử dụng thuốc điều trị huyết áp, tiền sử đột quỵ, bệnh tiểu đường, cholesterol toàn phần, huyết áp tâm thu, BMI, glucose và tình trạng xuất hiện biến cố bệnh động mạch vành trong 10 năm.

Nghiên cứu không tuyển dụng người tham gia mới và không trực tiếp can thiệp lên đối tượng nghiên cứu.

**Quyền sử dụng và chấp thuận (giấy phép, hội đồng đạo đức, chấp thuận tham gia)**

Nghiên cứu sử dụng dữ liệu thứ cấp có sẵn từ Framingham Heart Study.

Báo cáo chưa cung cấp tài liệu xác nhận giấy phép sử dụng, quyền phân phối lại dữ liệu, thỏa thuận sử dụng dữ liệu (DUA) hoặc thông tin phê duyệt của hội đồng đạo đức đối với bộ dữ liệu được sử dụng.

Do nhóm không trực tiếp tuyển dụng hoặc thu thập dữ liệu từ người tham gia, việc xin chấp thuận tham gia mới không áp dụng trực tiếp cho hoạt động phân tích thứ cấp này. Tuy nhiên, nhóm vẫn cần tuân thủ các điều kiện sử dụng dữ liệu do nguồn cung cấp quy định.

**Nguy cơ định danh (biến có thể tái định danh và cách xử lý)**

Dữ liệu chứa các thông tin lâm sàng và đặc điểm cá nhân như tuổi, giới tính, tiền sử bệnh và các chỉ số sức khỏe. Khi kết hợp nhiều biến, về nguyên tắc vẫn có thể tồn tại nguy cơ tái định danh nếu dữ liệu không được ẩn danh đầy đủ.

Báo cáo chưa cung cấp thông tin về các trường định danh trực tiếp đã được loại bỏ hoặc quy trình xác nhận ẩn danh của bộ dữ liệu.

Nhóm không thực hiện ghép nối dữ liệu với các nguồn thông tin cá nhân khác. Việc sử dụng và chia sẻ dữ liệu cần tuân thủ điều kiện của nguồn cung cấp; không công khai thông tin có khả năng nhận diện cá nhân.

## Phần B. Đánh giá đầy đủ

**Riêng tư và bảo mật (biện pháp đã thực hiện theo quy định áp dụng)**

Dữ liệu được sử dụng cho mục đích học tập và nghiên cứu phân tích thống kê. Nhóm không chủ động thu thập thêm thông tin nhận dạng cá nhân hoặc liên kết dữ liệu với hồ sơ cá nhân bên ngoài.

Các kết quả được trình bày dưới dạng thống kê tổng hợp, hệ số hồi quy, Odds Ratio, khoảng tin cậy 95% và các chỉ số đánh giá mô hình.

Nhóm cần kiểm tra tình trạng ẩn danh và điều kiện chia sẻ dữ liệu trước khi công khai tệp dữ liệu trên GitHub. Không công khai dữ liệu nếu chưa xác minh quyền phân phối lại.

**Công bằng và sai lệch (kết quả theo phân nhóm, giới hạn cỡ mẫu phân nhóm)**

Bộ dữ liệu Framingham được sử dụng để xây dựng mô hình dự đoán nguy cơ bệnh động mạch vành trong 10 năm.

Mô hình sử dụng các biến như tuổi, giới tính và những chỉ số lâm sàng để ước tính xác suất biến cố. Do đó, kết quả có thể chịu ảnh hưởng từ đặc điểm phân bố của quần thể trong bộ dữ liệu.

Báo cáo chưa trình bày đầy đủ kết quả đánh giá hiệu năng theo từng phân nhóm như giới tính hoặc nhóm tuổi. Vì vậy, chưa đủ căn cứ để kết luận mô hình hoạt động công bằng hoặc có hiệu năng tương đương giữa các nhóm đối tượng.

Kết quả nghiên cứu được giới hạn trong phạm vi bộ dữ liệu Framingham; không mặc nhiên khái quát cho toàn bộ dân số Việt Nam hoặc các quần thể có đặc điểm khác biệt.

**An toàn khi triển khai (vai trò hỗ trợ, giám sát của người chuyên môn)**

Mô hình hồi quy Logistic được xây dựng nhằm phân tích mối liên quan giữa các yếu tố nguy cơ và ước tính xác suất xuất hiện biến cố bệnh động mạch vành trong 10 năm.

Kết quả mô hình chỉ có ý nghĩa tham khảo trong phạm vi nghiên cứu và học tập, không được sử dụng như công cụ chẩn đoán độc lập hoặc thay thế quyết định của bác sĩ.

Nếu được phát triển để ứng dụng thực tế, mô hình cần được kiểm định trên dữ liệu độc lập, đánh giá khả năng hiệu chuẩn xác suất và hiệu năng trên quần thể mục tiêu. Việc sử dụng kết quả trong thực hành y tế phải có sự giám sát và đánh giá của nhân viên y tế có chuyên môn.

## Tiêu chí đạt

- Phần A xác định rõ nghiên cứu có sử dụng dữ liệu về con người dưới dạng dữ liệu thứ cấp.
- Các vấn đề về quyền sử dụng, chấp thuận và nguy cơ tái định danh được xem xét.
- Phần B đánh giá quyền riêng tư, công bằng và an toàn khi triển khai.
- Không đưa ra kết luận về tính ẩn danh, quyền phân phối dữ liệu hoặc tính công bằng khi chưa có bằng chứng xác minh.

## Lỗi thường gặp

- Cho rằng bỏ tên là đã ẩn danh.
- Kết luận công bằng từ phân nhóm quá nhỏ.
