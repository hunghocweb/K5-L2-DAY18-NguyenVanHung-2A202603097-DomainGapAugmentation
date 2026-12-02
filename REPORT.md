# Báo cáo Day 18

Mã số: 2A202603097
Link fork GitHub: https://github.com/hunghocweb/K5-L2-DAY18-NguyenVanHung-2A202603097-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab · GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả đối chiếu lệnh labels so với nhãn gán sẵn: tập test_real (24 ảnh) có 104 car và 25 person (giữ nguyên 114, chỉnh 7, thêm 8, xóa 22); tập real_train (30 ảnh) có 144 car và 15 person (giữ nguyên 142, chỉnh 2, thêm 15, xóa 33).

Khi rà từng ảnh, lỗi phổ biến của nhãn gán sẵn là: (1) nhận nhầm phản chiếu táp-lô ở mép dưới thành car trên nhiều ảnh real_train (như r045.jpg, r056.jpg), gán nhầm xe buýt vàng thành car (r045.jpg), biển báo thành car (r027.jpg, r056.jpg) và bụi hoa trắng thành person (r014.jpg); (2) bỏ sót xe bị che khuất một phần, xe tối màu hoặc người đi bộ gần vùng tối (như r011.jpg thiếu 1 người áo trắng và 1 SUV sau thùng rác, r021.jpg thiếu xe tối màu và người trong bóng râm, r053.jpg thiếu xe tải FedEx, r075.jpg thiếu xe đỏ ở xa); (3) box trùng lặp hoặc kéo rộng quá thân xe thật (r015.jpg, r028.jpg, r077.jpg).

Trường hợp khó quyết định nằm ở r011.jpg (2 người đạp xe cạnh cột rìa phải) và r025.jpg (người đi xe đạp chở hàng vàng): cần loại khỏi nhãn person vì chỉ gán cho người đi bộ đang đứng hoặc đi, đồng thời không gán các vật thể quá nhỏ dưới ngưỡng 12x12 px ở xa chân trời như tại r012.jpg và r058.jpg.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 69.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 39.5 | 61.1 | 18 | 77.5 |
| synth_only | 30.6 | 45 | 16.1 | 99.8 |

Baseline real_only (train trên 30 ảnh real_train đã rà) đạt AP50 thật = 39.5 (car 61.1, person 18). Trong khi đó, synth_only (train trên 448 ảnh CARLA) đạt AP50 synth = 99.8 nhưng khi đưa sang test_real chỉ còn AP50 thật = 30.6 (car 45, person 16.1), tạo ra domain gap là 69.2 điểm AP50.

Quan sát results/synth_only_misses.jpg cho thấy model chỉ học ảnh mô phỏng bỏ sót nhiều nhất tại r028.jpg (sót 13/14 vật), r020.jpg (sót 10/13 vật), r011.jpg (sót 9/10 vật), chủ yếu là xe bị che khuất một phần, xe tối màu ở xa và người đi bộ nhỏ trong bóng râm. Nguyên nhân do ảnh CARLA có bề mặt dựng 3D gọn sạch, màu sắc đồng nhất và chứa tới một nửa ảnh ban đêm hoặc ảnh có xe buýt trắng-xanh đỗ chắn ngang khung hình (n_car=0), khác biệt lớn với ánh sáng ngoài trời, độ tương phản và bóng đổ trên camera hành trình thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Trước khi trộn dữ liệu nâng cao, tập CARLA được rà qua synth.csv để đưa 217 ảnh không có car (n_car=0, phần lớn là xe buýt chắn ngang đường) vào experiments/synth_exclude.txt và lọc ban ngày (night=0) ở các lượt chọn lọc.

Lượt thu1 (real=1, synth=200, aug=0, bước=400, imgsz=480): Giả thuyết: Trộn 200 ảnh CARLA nguyên bản với 30 ảnh thật (real=1) không bật augmentation để đo ảnh hưởng của dữ liệu mô phỏng chưa lọc. Thiết lập dùng tắt toàn bộ augmentation. Kết quả đạt AP50 thật = 47.9 (chênh +8.4 so với real_only; car 71.7, person 24, Recall 55). Đối chiếu results/thu1_batch.jpg thấy ảnh đầu vào giữ đúng tỉ lệ và tọa độ box. Từ kết quả này, chuyển sang thu2 để kiểm tra bước cải tiến tiếp theo.

Lượt thu2 (real=2, synth=100, aug=0, bước=400, imgsz=480): Giả thuyết: Giảm xuống 100 ảnh CARLA ban ngày đã lọc bỏ ảnh bus chắn ngang đường (synth_exclude.txt, night=0, min_car=1) và lặp ảnh thật real=2 để giảm lệch domain. Thiết lập dùng tắt toàn bộ augmentation. Kết quả đạt AP50 thật = 50.8 (chênh +11.3 so với real_only; car 69.6, person 31.9, Recall 58.1). Đối chiếu results/thu2_batch.jpg thấy ảnh đầu vào giữ đúng tỉ lệ và tọa độ box. Từ kết quả này, chuyển sang thu3 để kiểm tra bước cải tiến tiếp theo.

Lượt thu3 (real=2, synth=100, aug=0, bước=500, imgsz=480): Giả thuyết: Giữ tập trộn đã lọc ở thu2, chỉ bật augmentation đơn giản (fliplr, hsv_v, scale, translate) và tăng 500 bước để học đa dạng góc nhìn và ánh sáng. Thiết lập dùng online augment (fliplr=0.5, hsv_v=0.25, scale=0.25, translate=0.1). Kết quả đạt AP50 thật = 55.6 (chênh +16.1 so với real_only; car 73.5, person 37.7, Recall 60.5). Đối chiếu results/thu3_batch.jpg thấy ảnh đầu vào giữ đúng tỉ lệ và tọa độ box. Từ kết quả này, chuyển sang thu4 để kiểm tra bước cải tiến tiếp theo.

Lượt thu4 (real=3, synth=80, aug=80, bước=600, imgsz=640): Giả thuyết: Kết hợp augmentation nâng cao: đổi phong cách FDA từ real_train và dán thêm car/person cho 80 ảnh CARLA ban ngày, cùng mosaic/mixup ở imgsz=640 với real=3. Thiết lập dùng online augment (fliplr=0.5, hsv_v=0.2, scale=0.3, mosaic=0.5, mixup=0.1) + offline copies=1 (style=fda, paste_car=1, paste_person=1). Kết quả đạt AP50 thật = 62.7 (chênh +23.2 so với real_only; car 79.2, person 46.2, Recall 70.5). Đối chiếu results/thu4_batch.jpg thấy ảnh đầu vào giữ đúng tỉ lệ và tọa độ box. Kiểm tra trực quan results/thu4_batch.jpg và results/thu4_augmented.jpg cho thấy box khớp sát vật thể sau biến đổi và hoàn tất chuỗi thử nghiệm.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 39.5 | 61.1 | 18 | 52.7 | 64.8 | 77.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.6 | 45 | 16.1 | 27.9 | 87.8 | 99.8 |
| thu4 | 90+80+80 | 600 | 640 | 8 | 62.7 | 79.2 | 46.2 | 70.5 | 75.8 | 99.8 |
| thu3 | 60+100+0 | 500 | 480 | 10 | 55.6 | 73.5 | 37.7 | 60.5 | 77.2 | 99.5 |
| thu2 | 60+100+0 | 400 | 480 | 10 | 50.8 | 69.6 | 31.9 | 58.1 | 75 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 47.9 | 71.7 | 24 | 55 | 75.5 | 99.8 |

Cấu hình được chọn là thu4 với AP50 thật = 62.7 (car 79.2, person 46.2, Recall 70.5), chênh lệch +23.2 điểm AP50 so với baseline real_only (39.5). Việc kết hợp lọc bỏ ảnh mô phỏng lệch domain và bổ sung augmentation phù hợp giúp giữ vững đặc trưng ảnh thật đồng thời cải thiện độ nhạy với xe và người đi bộ kích thước nhỏ.

Giới hạn của quy trình này là toàn bộ quá trình so sánh và chọn cấu hình đều đánh giá trực tiếp trên cùng 24 ảnh test_real (trong đó lớp person chỉ có 25 box), nên điểm AP50 có độ dao động cao và dễ xảy ra hiện tượng tối ưu quá khớp vào tập test nhỏ; để kết luận chắc chắn hơn cần kiểm chứng thêm nhiều seed ngẫu nhiên hoặc tách một tập validation thật độc lập.
