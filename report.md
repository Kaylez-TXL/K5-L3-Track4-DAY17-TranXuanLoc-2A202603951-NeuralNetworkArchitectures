# Báo cáo Day 17 – Phân loại chữ số MNIST

Các lượt phân loại dùng 55.000 ảnh train trên CPU AMD Ryzen 7 8745H, PyTorch 2.15.0+cpu. Các cột accuracy dùng %, chênh lệch và độ lệch chuẩn dùng điểm phần trăm.

## 1. MLP và CNN gốc

| Mô hình | Tham số | `val_acc` qua 3 seed |
|---|---:|---:|
| MLP `default` | 50.890 | 95.23 ± 0.41 |
| CNN `w8-flatten` | 9.098 | 98.13 ± 0.14 |

CNN dùng lại cùng một kernel ở mọi vùng ảnh để phát hiện các nét ở nhiều vị trí. CNN gốc có số tham số bằng khoảng 18% của MLP và đạt validation accuracy cao hơn 2,89 điểm phần trăm.

## 2. Xáo pixel ở seed 0

| Mô hình | `val_acc` ảnh gốc | `val_acc` ảnh xáo | Chênh lệch |
|---|---:|---:|---:|
| MLP | 94.82 | 95.28 | +0.46 |
| CNN | 98.22 | 94.68 | −3.54 |

Mỗi mô hình được huấn luyện lại với cùng một hoán vị cố định cho train, validation và test. CNN mất lợi thế của các vùng pixel lân cận khi những nét liền nhau bị tách ra. MLP học trên vector pixel nên có thể thích nghi với thứ tự mới. Chênh lệch nhỏ của MLP chỉ dựa trên một seed.

## 3. Thử nghiệm ở seed 0

| Model | Config | `val_acc` (%) | `val_shift4` (%) | `params` | `p95_ms` | `train_s` |
|---|---|---:|---:|---:|---:|---:|
| CNN gốc | `w8-flatten` | 98.22 | 61.50 | 9.098 | 0.339 | 25.1 |
| CNN + dịch ảnh khi train | `w8-flatten-aug2` | 97.90 | 90.54 | 9.098 | 0.332 | 26.1 |
| CNN + BatchNorm | `w8-flatten-bn` | 98.10 | 63.92 | 9.146 | 0.443 | 28.5 |
| LSTM | `default` | 96.78 | 48.98 | 24.714 | 0.354 | 9.0 |
| Mamba | `default` | 96.26 | 39.96 | 18.474 | 5.474 | 141.7 |

CNN gốc giảm 36,72 điểm phần trăm khi ảnh dịch phải 4 pixel. LSTM đọc từng hàng ảnh, huấn luyện nhanh hơn trong lượt đo này (9,0 so với 25,1 giây), nhưng có nhiều tham số hơn và accuracy thấp hơn trên cả ảnh gốc lẫn ảnh dịch.

## 4. Cấu hình đề xuất

Chọn `cnn / w8-flatten-aug2`. Ngưỡng `val_acc` ở seed 0 là 98,22% − 0,50 điểm phần trăm = 97,72%. Augmentation và BatchNorm đều đạt ngưỡng. Augmentation đứng đầu về `val_shift4` với 90,54%, so với 63,92% của BatchNorm.

| Chỉ số qua seed 0, 1, 2 | CNN gốc | CNN + augmentation |
|---|---:|---:|
| `val_acc` | 98.13 ± 0.14 | 97.97 ± 0.11 |
| `val_shift4` | 60.46 ± 1.33 | 89.73 ± 1.34 |
| `test_acc` | 98.44 ± 0.10 | 98.51 ± 0.04 |
| `shift2_acc` | 95.23 ± 0.77 | 97.77 ± 0.13 |
| `shift4_acc` | 62.91 ± 1.24 | 91.15 ± 1.32 |

Trên tập test dịch phải 4 pixel, augmentation cải thiện 28,24 điểm phần trăm với cùng 9.098 tham số. Một rủi ro khi triển khai là chữ số sát mép bị cắt mất nét. Accuracy 91,15% trên ảnh dịch cho thấy lỗi vẫn có thể xảy ra khi chữ số lệch khỏi tâm.

## Bonus – Diffusion

Tiny U-Net được huấn luyện 3 epoch trên 20.000 ảnh, dùng CPU và seed 0. Cả ba lượt sinh 64 ảnh bằng DDIM với `eta=1` từ cùng checkpoint và cùng seed lấy mẫu.

| Lần gọi mạng | Giây / 64 ảnh | Quan sát trên lưới ảnh |
|---:|---:|---|
| 200 | 11.39 | Nền sạch, nhiều nét rõ, vẫn có mẫu đứt nét hoặc khó đọc. |
| 20 | 1.11 | Nền vẫn tương đối sạch, nhiều chữ số nhận ra được, một số nét bị dính hoặc biến dạng. |
| 5 | 0.35 | Nhiễu hạt rõ hơn cả trên nền lẫn nét, nhiều mẫu khó đọc. |

20 lần gọi nhanh hơn khoảng 10 lần so với 200 và vẫn cho nhiều chữ số đọc được. 5 lần gọi giảm thời gian thêm nhưng ảnh nhiễu rõ hơn. So sánh này dựa trên các lưới ảnh của một checkpoint.
