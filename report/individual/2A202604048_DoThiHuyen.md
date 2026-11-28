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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
