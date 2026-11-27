# Báo cáo Day 14 — Phạm Tiến Phát — 2A202603063

- Mã học viên dùng với `--student`: `063`
- `seed_tag` trong `frames_A.txt`: `4bc2b24eaf`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên **0.4**. `min_points` tôi đoán gần như không đổi kết quả (giữ 0 hoặc 5 đều như nhau).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - Tập A **thừa nhiều hơn sót rất nhiều**. Với cấu hình gốc, model ra 80 box. Sau khi sửa trên CVAT, tôi giữ 43 box, xóa 37 và chỉ thêm 3 vật bị sót. Chi phí gốc là 14.1 (xóa 37, thêm 3, sửa 0). Phần lớn công sửa nằm ở việc xóa box thừa.
  - Box thừa phần lớn nằm trong hàng cây, bụi rậm và hàng rào hai bên đường, cộng với box đặt lên chính xe mình ở tâm LiDAR. Các box này có `score` thấp hơn hẳn box đúng: trung vị `score` của box tôi xóa khoảng 0.39, của box tôi giữ khoảng 0.81. Khoảng 23/37 box bị xóa có `score` < 0.4, trong khi chỉ khoảng 4/43 box đúng có `score` < 0.4.
  - Vì vậy tôi đoán lọc ở `score_thr` = 0.4 bỏ được nhiều box thừa nhất mà mất ít box đúng. Mỗi box thừa bị lọc tiết kiệm 0.3, còn mỗi box đúng bị lọc mất sẽ phải vẽ lại, tốn 1.0. Lọc mạnh hơn, lên 0.5, sẽ bắt đầu mất thêm box đúng (khoảng 6 box đúng có `score` < 0.5), nên tôi không chọn 0.5.
  - `min_points` ít tác dụng vì box thừa thường vẫn chứa nhiều điểm (cây, rào, nóc xe mình): chỉ khoảng 3 box bị xóa có dưới 10 điểm. Lọc theo số điểm chủ yếu sẽ bỏ box ở xa, kể cả box đúng.
  - Dự đoán con số: chi phí trên tập A giảm từ 14.1 xuống khoảng 11 (giảm khoảng 20%). Tập A chỉ có 3 frame nên con số này có thể lệch khi chạy sweep và xem leave-one-out.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_063/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_063/frames_B.txt --config d14_063/best_config.json --gt d14_063/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
