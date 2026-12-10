# ConquerWarmUp2027 – AI in Robotics

**Đề tài: Đánh giá các hàm Loss hồi quy trên bài toán dự đoán giá nhà**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AIVIETNAM-AIO-VTVinh94/ConquerWarmUp2027_AIinRobotics/blob/main/%C4%90%C3%A1nh%20gi%C3%A1%20h%C3%A0m%20Loss%20d%E1%BB%B1%20%C4%91o%C3%A1n%20gi%C3%A1%20nh%C3%A0.ipynb)

Dự án của nhóm **AI in Robotics** trong chương trình ConquerWarmUp2027 (AI VIETNAM – AIO).

Nhóm tự cài đặt các hàm Loss hồi quy **MSE, MAE, Huber, Smooth L1** và một biến thể **Huber với δ thích nghi**, kiểm thử chúng so với NumPy và PyTorch. Sau đó nhóm dùng các hàm này để huấn luyện mô hình Linear Regression bằng Gradient Descent, so sánh độ chính xác, tốc độ hội tụ, độ bền khi dữ liệu có nhiễu hoặc điểm bất thường, và chi phí tính toán.

## Nội dung

Toàn bộ code và thí nghiệm nằm trong notebook `Đánh giá hàm Loss dự đoán giá nhà.ipynb`:

1. Xử lý và kiểm tra dữ liệu đầu vào
2. Xây dựng và kiểm thử các hàm Loss
3. Huấn luyện mô hình
4. Đánh giá và so sánh
5. Hiệu năng tính toán

## Cách chạy

1. Bấm **Open in Colab** ở trên.
2. Tạo thư mục `MyDrive/data_processing` trong Google Drive và tải dữ liệu từ [link này](https://drive.google.com/drive/u/0/folders/1XO5YhOgFB0VMlquvd3I6W2vEoCcbTtps) vào đó.
3. Chạy lần lượt các cell.
