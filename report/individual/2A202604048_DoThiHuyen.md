# Báo cáo Day 14 — Đỗ Thị Huyền — 2A202604048

- Mã học viên dùng với `--student`: `2A202604048`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3–0.4), kết hợp `min_points` khoảng 5.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn hẳn box sót. Cấu hình gốc ra 71 box trên 3 frame (s02f30=20, s04f32=19, s05f17=32) trong khi nhãn tham chiếu sau khi sửa chỉ còn 30 box (8, 10, 12). Phần lớn box thừa là Car/Cyclist nằm trên bụi cây, hàng rào và dải phân cách ven đường, thường có score thấp và ít điểm LiDAR, nên tăng `score_thr` và `min_points` sẽ loại được nhiều box này và giảm số box phải xóa. Rủi ro: lọc quá mạnh có thể làm mất Pedestrian/Cyclist ở xa (ít điểm), làm tăng số box phải thêm (chi phí 1.0/box so với 0.3/box khi xóa), nên tôi đoán ngưỡng tối ưu ở mức vừa phải chứ không phải cao nhất (0.5).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 46 | 4 | 1 | 18.3 |
| `best_config.json` | 9 | 4 | 1 | 7.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5. `min_points` giữ 0 (các mức 0/5/10 cho cùng chi phí 7.2 ở `score_thr=0.5`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s02f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.5 (tốt nhất có thể 1.5)
  s04f32: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.8 (tốt nhất có thể 1.8)
  s05f17: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.9 (tốt nhất có thể 3.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có. Ở cả 3 lần leave-one-out, cấu hình chọn trên 2 frame còn lại đều là `score_thr=0.5` và đạt đúng chi phí tốt nhất có thể trên frame bị bỏ ra. Chi phí giảm đều trên từng frame khi tăng `score_thr` (s02f30: 3.6 → 1.5, s04f32: 4.8 → 1.8, s05f17: 9.9 → 3.9), và số box phải thêm giữ nguyên 4 ở mọi mức, nên tôi chọn cấu hình này. Tuy vậy 0.5 là mức cao nhất của grid và chi phí vẫn đang giảm, nên ngưỡng tối ưu thật có thể cao hơn; với chỉ 3 frame tune, kết luận này chưa chắc tổng quát.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604048/compare/s05f17.jpg)

- `scripts/pp_compare.py` báo giảm 61% công sửa trên tập A (18.3 → 7.2).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng một phần. Đúng về hướng: `score_thr` là tham số giảm công sửa nhiều nhất, vì toàn bộ mức giảm đến từ số box phải xóa (46 → 9), đúng như nhận định box thừa nhiều hơn box sót. Sai ở hai điểm: (1) `min_points` gần như không có tác dụng (chỉ giảm tối đa 0.9 ở `score_thr=0.1`, không đổi gì ở 0.4–0.5), vì box thừa trên bụi cây vẫn có đủ điểm LiDAR, chỉ khác ở score; (2) rủi ro tôi lo là lọc mạnh làm sót thêm Pedestrian/Cyclist không xảy ra trên tập A: số box phải thêm giữ nguyên 4 và số box phải sửa giữ nguyên 1 ở mọi mức, nên ngưỡng tối ưu là mức cao nhất đã thử (0.5) chứ không phải mức vừa phải. Frame s05f17 (ảnh trên) giảm nhiều nhất, 9.9 → 3.9, do có nhiều box thừa nhất.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604048/frames_B.txt --config d14_2A202604048/best_config.json --gt d14_2A202604048/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 33 | 10 | 1 | 20.4 |

Tổng 12 frame: nhãn tham chiếu 140 box, dự đoán 163 box, khớp 130. Chi phí trung bình 1.7/frame, thấp hơn mức 2.4/frame của cấu hình này trên tập A, nên cấu hình tune trên A vẫn dùng được cho B.

- Loại box tốn công sửa nhất ở tập B: box phải **thêm** (10 box × 1.0 = 10.0, nhỉnh hơn 33 box phải xóa × 0.3 = 9.9). Một phần là vật model không thể ra đúng lớp: nhãn tham chiếu có 2 Bus và 1 Truck, trong khi model KITTI chỉ có Car/Cyclist/Pedestrian. Phần còn lại là vật bị sót, tập trung ở s01f42 (thêm 3), s03f05 và s04f09 (thêm 2 mỗi frame). Về box thừa, Cyclist là lớp đoán thừa rõ nhất: dự đoán 25 Cyclist so với 12 trong tham chiếu, chủ yếu ở các frame có dải cây/hàng rào ven đường (s03f58 xóa 6, s01f42/s01f59/s02f55/s03f05 xóa 4).

## 5. Giới hạn

- Chỉ tune trên 3 frame (30 box tham chiếu); leave-one-out ổn định nhưng mẫu quá nhỏ để chắc cấu hình tổng quát cho tập B.
- Grid dừng ở `score_thr=0.5` trong khi chi phí vẫn đang giảm, nên chưa tìm được ngưỡng tối ưu thật.
- Model học trên KITTI (LiDAR 64 tia, 3 lớp): không biết Truck/Bus (chỉ đổi lớp theo luật kích thước) và dễ sót Pedestrian/Cyclist ở xa trên VF.
- Chi phí là công thức có trọng số (0.3·xóa + 1.0·thêm + 0.5·sửa) và chỉ tính trong 50 m, chưa phải thời gian sửa thật; nhãn tham chiếu do một người (tôi) sửa nên còn chủ quan.
