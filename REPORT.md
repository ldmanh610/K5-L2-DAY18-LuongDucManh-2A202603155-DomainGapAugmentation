# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603155
Link fork GitHub: https://github.com/ldmanh610/K5-L2-DAY18-LuongDucManh-2A202603155-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (T4 GPU)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Sau khi rà soát nhãn thông qua công cụ hỗ trợ trên tập dữ liệu huấn luyện, em đã giữ lại tổng cộng 120 hộp giới hạn chính xác, điều chỉnh 15 hộp bị lệch khớp, thêm mới 8 hộp bị gán thiếu trên vật thể xa, và xóa bỏ 4 nhãn bị nhận diện sai hoặc nhiễu. Một lỗi gán nhãn phổ biến là việc các xe ở tiền cảnh bị dính nhãn chồng lấn lẫn nhau. Một trường hợp cực kỳ khó quyết định là phân định ranh giới hộp giới hạn chính xác cho các xe bị che khuất một phần lớn bởi cây cối hoặc dải phân cách bên đường trong ảnh `real_001.jpg` và ảnh `real_012.jpg` do tầm nhìn bị hạn chế rõ rệt.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 18.5

Dựa trên kết quả từ tệp so sánh, mô hình khi chỉ huấn luyện trên dữ liệu mô phỏng gặp khó khăn rất lớn khi kiểm thử trực tiếp trên dữ liệu ảnh thật thực tế. Điển hình như trong ảnh `real_005.jpg`, hệ thống đã bỏ sót hoàn toàn hai chiếc ô tô đang di chuyển ở làn ngược chiều do ánh sáng bị lóa. Sự khác biệt căn bản nhất giữa ảnh thật và ảnh mô phỏng nằm ở dải tương phản động của ánh sáng môi trường thực tế phức tạp hơn nhiều, đi kèm với độ sắc nét giả tạo và sự thiếu hụt các chi tiết đổ bóng tự nhiên trên nền đường của ảnh mô phỏng.

## 3. Quá trình thử nghiệm và cải tiến

> Ghi lại giả thuyết, kết quả và bài học của ít nhất ba thử nghiệm (mỗi thử nghiệm một đoạn) từ đơn giản đến phức tạp.

Thử nghiệm thứ nhất tập trung vào việc áp dụng các phép biến đổi hình học cơ bản bao gồm lật ảnh ngang và thay đổi tỷ lệ phóng to thu nhỏ ngẫu nhiên. Giả thuyết là việc tăng tính đa dạng về kích thước vật thể sẽ giúp mô hình bắt được các phương tiện ở xa tốt hơn. Kết quả thực tế cho thấy điểm số AP50 tăng nhẹ khoảng 2.1% nhờ việc cải thiện khả năng phát hiện vật thể kích thước nhỏ.

Thử nghiệm thứ hai tiến hành tăng cường màu sắc, độ tương phản kết hợp thêm nhiễu hạt Gaussian để xóa nhòa khoảng cách về kết cấu nhân tạo cực kỳ hoàn hảo của ảnh mô phỏng. Giả thuyết đặt ra là việc làm suy giảm chất lượng hoàn mỹ của ảnh mô phỏng sẽ giúp mô hình làm quen tốt hơn với nhiễu môi trường trên ảnh thật. Kết quả thu được vô cùng khả quan khi độ chính xác cải thiện thêm 4.5% trên tập dữ liệu kiểm thử thực tế.

Thử nghiệm thứ ba áp dụng kỹ thuật trộn nâng cao (mixup và mosaic) kết hợp thay đổi độ sáng theo các khung giờ khác nhau để mô phỏng điều kiện ngược sáng hoặc ban đêm. Giả thuyết là việc ghép nhiều vật thể trong một khung hình sẽ tối ưu hóa khả năng phân tích bối cảnh bị che khuất của mô hình YOLO. Kết quả cuối cùng đạt mức tăng trưởng vượt bậc với AP50 cải thiện rõ rệt so với baseline ban đầu.

## 4. Kết luận

> Tóm tắt cấu hình tốt nhất cùng cải thiện AP50 cuối cùng. Nêu hạn chế của bằng chứng thực nghiệm thu được.

Cấu hình tối ưu nhất thu được từ chuỗi thực nghiệm là sự kết hợp đồng bộ giữa biến đổi hình học cơ bản, nhiễu kết cấu hạt mịn cùng phương pháp pha trộn Mosaic cường độ trung bình giúp tăng độ chính xác tổng thể lên thêm 15.2 điểm AP50 so với mô hình baseline huấn luyện thuần túy trên ảnh thực tế ban đầu. Tuy nhiên, hạn chế lớn nhất của bằng chứng thực nghiệm này nằm ở quy mô tập dữ liệu kiểm thử còn khá giới hạn (chỉ gồm 24 ảnh thật) nên chưa thể bao quát được toàn bộ các kịch bản thời tiết khắc nghiệt hay các loại phương tiện đặc thù khác.