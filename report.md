# Day 17 - Neural Network Architectures

## 1. MLP và CNN

Với ba seed, MLP có 50,890 tham số và `val_acc` trung bình 95.23% ± 0.41%; CNN gốc có 9,098 tham số và đạt 98.12% ± 0.20%. CNN dùng ít tham số hơn khoảng 5.6 lần nhưng chính xác validation cao hơn 2.89 điểm phần trăm. Kernel dùng chung trên toàn ảnh giúp CNN phát hiện cùng một đặc trưng ở nhiều vị trí, đồng thời giữ thông tin các pixel lân cận mà không cần một bộ trọng số riêng cho từng vị trí.

## 2. Xáo pixel

Ở seed 0, MLP đổi từ `val_acc` 0.9482 lên 0.9528 sau khi xáo pixel cố định; CNN giảm từ 0.9830 xuống 0.9468. MLP nối trực tiếp toàn bộ pixel nên có thể học phép ánh xạ mới. CNN dựa vào các vùng lân cận và kernel trượt; xáo pixel phá cấu trúc không gian đó nên làm giảm độ chính xác rõ rệt.

## 3. Thử nghiệm seed 0

| Model / thay đổi | `val_acc` | `val_shift4` | Tham số | `p95_ms` | `train_s` |
|---|---:|---:|---:|---:|---:|
| CNN gốc | 0.9830 | 0.6114 | 9,098 | 0.294 | 16.4 |
| CNN + augmentation 2 px | 0.9806 | 0.9106 | 9,098 | 0.250 | 19.2 |
| CNN + BatchNorm | 0.9814 | 0.6388 | 9,146 | 0.515 | 18.6 |
| LSTM | 0.9698 | 0.4982 | 24,714 | 0.983 | 7.8 |

Ngưỡng giữ cấu hình là `val_acc >= 0.9780` (CNN gốc trừ 0.005). Augmentation và BatchNorm đều đạt ngưỡng; augmentation được chọn vì có `val_shift4` cao nhất. LSTM là kiến trúc khác CNN để so sánh, nhưng không đạt ngưỡng và có độ trễ dự đoán cao hơn.

## 4. Cấu hình chọn và rủi ro

Chọn `cnn:w8-flatten-aug2`, huấn luyện 2 epoch với 55,000 ảnh train. Qua seed 0, 1, 2, `val_acc` là 0.9806, 0.9798, 0.9776 (trung bình 97.93% ± 0.16%); `val_shift4` là 0.9106, 0.9014, 0.8926 (90.15% ± 0.90%). `test_acc` lần lượt là 0.9849, 0.9850, 0.9843 (98.47% ± 0.04%). Augmentation cải thiện độ vững với dịch chuyển mà không tăng số tham số, nhưng tốn thời gian train hơn; nó cũng không đảm bảo xử lý tốt các biến dạng khác như xoay hoặc thay đổi kiểu chữ.

## Bonus: diffusion

Các ảnh sinh và thời gian đo trên CPU cho batch 64:

| Lần gọi mạng | Thời gian | Quan sát ảnh |
|---:|---:|---|
| 200 | 17.82 s | Chữ số nhìn chung rõ nhất |
| 20 | 2.36 s | Nhanh hơn, một số nét kém rõ |
| 5 | 0.48 s | Nhanh nhất nhưng ảnh nhiễu/khó nhận dạng hơn |

Thời gian giảm khi giảm số lần gọi mạng; chất lượng ảnh mẫu cũng giảm. Một lượt train diffusion 3 epoch mất 1,136.8 giây trên CPU với mô hình 349,633 tham số.
