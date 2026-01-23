Đề tài xây dựng một hệ thống lớp học thông minh nhằm đánh giá mức độ tập trung của học sinh và tự động điểm danh bằng công nghệ thị giác máy tính. Hệ thống sử dụng Raspberry Pi 4 kết hợp hai camera, mỗi camera đảm nhiệm một chức năng độc lập:
•	Camera 1: dùng cho Object Detection nhằm phát hiện và phân loại 5 hành động của học sinh trong lớp học, bao gồm: reading, writing, hand raising, using phone, sleeping.
Mô hình được sử dụng là YOLOv11, có khả năng nhận diện nhanh và chính xác trong thời gian thực, phù hợp với môi trường lớp học đông người.
•	Camera 2: dùng cho Face Recognition phục vụ điểm danh. Hệ thống thu thập khoảng 30 ảnh khuôn mặt của mỗi học sinh với nhiều góc độ khác nhau để huấn luyện mô hình. Việc trích xuất đặc trưng khuôn mặt được thực hiện bằng mô hình ResNet, giúp tạo embedding chuẩn xác và nhận diện danh tính với độ tin cậy cao.
Hệ thống được tối ưu hóa để chạy trực tiếp trên Raspberry Pi 4 nhằm giảm chi phí, tăng tính linh hoạt và phù hợp cho triển khai thực tế tại các lớp học.
Kết quả cho thấy hệ thống có khả năng:
•	Nhận diện các hành động học tập để đánh giá mức độ tập trung.
•	Điểm danh tự động theo khuôn mặt với mô hình ResNet.
•	Nâng cao hiệu quả quản lý lớp học, hỗ trợ giáo viên theo dõi tình trạng học tập của học sinh.
Đề tài khẳng định hiệu quả của việc ứng dụng AI + IoT trong giáo dục, mở ra hướng phát triển cho mô hình Smart Classroom trong tương lai.
Dataset: https://app.roboflow.com/huynhnhu/projects
