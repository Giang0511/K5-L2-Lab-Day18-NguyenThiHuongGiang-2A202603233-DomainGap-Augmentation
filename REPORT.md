# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603233
Link fork GitHub: https://github.com/Giang0511/K5-L2-Lab-Day18-NguyenThiHuongGiang-2A202603233-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, CPU Intel Xeon @ 2.20 GHz.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Sau khi rà nhãn, tập test có 99 car và 21 person; tập train có 134 car và 13 person. Ở test, tôi giữ 115 box, chỉnh 3, thêm 2 và xóa 25; ở train, giữ 141, chỉnh 2, thêm 4 và xóa 34. Nhãn sơ bộ có box lệch hoặc thiếu ở vật thể nhỏ, xa và bị che. Ảnh `r028.jpg` có xe bị cắt ở mép phải nên khó đặt box sát phần nhìn thấy; `r045.jpg` có nhiều xe nhỏ ở xa cần phân biệt rõ với vật nền.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 54.8

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 43.9 | 65.7 | 22.0 | 75.7 |
| synth_only | 45.2 | 55.1 | 35.2 | 100.0 |

Baseline chỉ dùng ảnh mô phỏng đạt AP50 100.0 trên test_synth nhưng 45.2 trên test_real, chênh 54.8 điểm; baseline chỉ dùng ảnh thật đạt 43.9 trên test_real. Trong ảnh `r028` ở `results/synth_only_misses.jpg`, mô hình bỏ sót nhiều xe nhỏ ở xa trên đường dù nhận diện được một số xe lớn ở gần. Ảnh mô phỏng thường đồng đều về kết cấu và ánh sáng hơn ảnh đường thật, nên mô hình khó khái quát sang cảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Tôi lấy ảnh synthetic ngẫu nhiên, không lọc theo ngày, mưa hay sương. `thu1` trộn 30 ảnh thật với 200 ảnh synthetic, AP50 thật 50.2; `thu2` giảm synthetic còn 100 và đạt 54.0. Giữ 100 ảnh, thêm lật ngang `fliplr=0.5` ở `thu3`, AP50 tăng lên 59.8; đây là cấu hình tốt nhất. `thu4` thêm `mosaic=0.5`, nhưng AP50 giảm còn 54.7, nên mosaic không giúp trong lần chạy này. Tôi xem batch và ảnh bỏ sót của từng lượt, như `results/thu3_batch.jpg`, `results/thu3_misses.jpg` và `results/thu4_batch.jpg`, để kiểm tra box và vật thể sau các thay đổi.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 43.9 | 65.7 | 22.0 | 57.5 | 68.3 | 75.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 45.2 | 55.1 | 35.2 | 33.3 | 88.9 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.2 | 69.5 | 30.9 | 60.8 | 74.5 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 54.0 | 72.5 | 35.5 | 60.8 | 73.7 | 98.1 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 59.8 | 71.9 | 47.7 | 65.0 | 72.9 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 54.7 | 71.1 | 38.3 | 60.8 | 74.5 | 99.8 |

Tôi chọn `thu3` vì AP50 trên 24 ảnh thật đạt 59.8, tăng 15.9 điểm so với `real_only` (43.9). Kết quả cho thấy lật ngang cùng 100 ảnh synthetic cải thiện điểm số trong các lượt đã thử; thêm mosaic ở `thu4` làm AP50 giảm 5.1 điểm so với `thu3`. Một giới hạn là các cấu hình đều được chọn và so trên cùng 24 ảnh thật, nên tập nhỏ này có thể chưa đại diện cho mọi điều kiện đường và chênh lệch có thể phụ thuộc seed.
