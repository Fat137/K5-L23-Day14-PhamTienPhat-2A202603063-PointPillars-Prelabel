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
| Gốc | 37 | 3 | 0 | 14.1 |
| `best_config.json` | 14 | 7 | 0 | 11.2 |

- Tham số đã đổi trong `best_config.json`: chỉ `score_thr`, từ 0.1 lên **0.4**. `min_points` giữ 0: với `score_thr` 0.4, cả ba giá trị 0, 5 và 10 đều cho cùng chi phí 11.2 (cùng xóa 14, thêm 7), nên tôi giữ giá trị gốc. Các tham số khác giữ như mặc định.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s02f34: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.8 (tốt nhất có thể 4.1)
    s03f01: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.3 (tốt nhất có thể 2.3)
    s05f23: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 4.8 (tốt nhất có thể 3.3)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - **Không hoàn toàn ổn định.** Khi bỏ một frame ra, hai frame còn lại có lúc chọn 0.5, có lúc chọn 0.4. Mỗi lần, frame bỏ ra đều tốn hơn mức tốt nhất của nó từ 0.7 đến 1.5.
  - Lý do là 0.4 và 0.5 gần như hòa trên tổng ba frame: 11.2 so với 11.4.
    - 0.5 xóa được nhiều box thừa hơn (xóa 8 so với 14), nhưng làm mất thêm box đúng (thêm 9 so với 7).
    - Frame có nhiều box thừa điểm trung bình (s05f23: 4.8 → 3.3 khi lên 0.5) thì thích 0.5. Frame có nhiều xe thật điểm 0.4–0.5 (s02f34, s03f01) thì thích 0.4.
  - Tôi vẫn chọn **0.4** vì ba lý do:
    - Đây là mức tốt nhất trên cả ba frame cộng lại.
    - Hai frame trên ba có mức tốt nhất ở 0.4.
    - Sai theo hướng 0.4 rẻ hơn: một box thừa còn sót chỉ tốn 0.3 để xóa, còn một xe thật bị lọc mất tốn 1.0 để vẽ lại.
  - Mọi mức thấp hơn (0.1–0.3) đều tệ hơn rõ ràng, chi phí từ 13.6 đến 14.9. Vì vậy hướng "tăng `score_thr`" là chắc chắn; chỉ con số chính xác giữa 0.4 và 0.5 là chưa chắc.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_063/compare/s03f01.jpg)

- `scripts/pp_compare.py` báo **giảm 21%** công sửa trên tập A: chi phí từ 14.1 xuống 11.2.
  - s02f34: 4.8 → 4.1.
  - s03f01: 4.1 → 2.3. Đây là frame trong ảnh trên, giảm nhiều nhất, phần lớn box thừa đỏ trong hàng cây đã biến mất.
  - s05f23: 5.2 → 4.8.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  - **Đúng.** Tôi đoán tăng `score_thr` lên 0.4, `min_points` không tác dụng, chi phí khoảng 11. Kết quả sweep đúng là `score_thr` 0.4, `min_points` không đổi gì, chi phí 11.2.
  - Box phải xóa giảm từ 37 xuống 14. Lọc bỏ được 23 box thừa, khớp với ước lượng 23/37 box bị xóa có `score` < 0.4. Mức này tiết kiệm 23 × 0.3 = 6.9.
  - Đổi lại, số vật phải vẽ thêm tăng từ 3 lên 7: lọc mất 4 xe thật có `score` < 0.4, đúng bằng con số tôi ước lượng ở mục 1. Mức này tốn thêm 4 × 1.0 = 4.0.
  - Số box cần sửa vẫn là 0, vì lọc theo score không làm thay đổi vị trí hay kích thước box còn lại.
  - Tổng cộng chi phí giảm 6.9 − 4.0 = 2.9, từ 14.1 xuống 11.2.
  - Điều tôi chưa đoán trước là 0.5 suýt hòa với 0.4 (11.4) và thắng ở một frame theo leave-one-out. Lý do: ở mức 0.5 số box thừa bị lọc thêm (6 box) bù gần hết số xe thật bị mất thêm (2 box).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_063/frames_B.txt --config d14_063/best_config.json --gt d14_063/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 69 | 10 | 1 | 31.2 |

Tập B có 12 frame. Pre-label ra 228 box. Sau khi sửa tay còn 169 box tham chiếu, trong đó 159 box khớp với pre-label.

- Loại box tốn công sửa nhất ở tập B:
  - Tính theo tổng chi phí, **box thừa** tốn nhất: 69 box xóa × 0.3 = 20.7, chiếm khoảng 2/3 chi phí.
    - **Car thừa: 45 box.** Tương tự tập A, nhiều box nằm trong hàng cây, bụi và hàng rào hai bên đường. Trong đó có 7 box đặt lên chính xe mình ở tâm LiDAR (cách tâm < 3 m).
    - **Cyclist thừa: 24 box.** Đây là lớp sai nặng nhất theo tỉ lệ: model ra 35 Cyclist, tôi phải xóa 24, chỉ giữ 11.
    - Box thừa có `score` trung vị 0.47, box giữ lại 0.85. Nghĩa là nhiều box thừa vẫn vượt ngưỡng 0.4.
  - Tính theo từng box, **vật bị sót** tốn nhất: mỗi vật tốn 1.0, tổng 10 vật = 10.0. Gồm:
    - 7 Car, cách xe mình 15–34 m.
    - 2 Pedestrian trong s01f03.
    - 1 Truck (s03f07) và 1 Bus (s03f58). Model KITTI không có hai lớp này nên không bao giờ tự ra được.
  - Chỉ có 1 box cần sửa: s04f04, model ra Cyclist nhưng thực tế là Pedestrian.

## 5. Giới hạn

- **Chỉ tune trên 3 frame tập A.** Leave-one-out cho thấy lựa chọn giữa 0.4 và 0.5 đổi theo frame bỏ ra, nên `best_config.json` có thể chưa tối ưu cho cảnh khác. Trên tập B, `score_thr` 0.4 vẫn để lọt nhiều box thừa có score 0.4–0.5 (trung vị score box xóa là 0.47). Có thể ngưỡng riêng cho Cyclist (`thr_cyc`) cao hơn Car sẽ tốt hơn, nhưng 3 frame tập A chỉ có ít Cyclist nên không đủ dữ liệu để tune tham số đó.
- **Model KITTI không có lớp Truck/Bus.** Xe tải và xe buýt phải vẽ tay từ đầu (tốn 1.0 mỗi vật), hoặc phải sửa lớp nếu model gán nhầm thành Car. Lọc theo score hay số điểm không giải quyết được việc này. Ngoài ra model train trên dữ liệu KITTI, khác cảm biến và trục tọa độ với VF, nên dễ nhầm cây, rào, cột thành Car/Cyclist.
- **Chi phí là công thức, chưa phải thời gian sửa thật.** Trọng số 0.3/1.0/0.5 là quy ước. Trên thực tế, xóa một box thừa ở xa có thể nhanh, còn vẽ một cuboid đúng kích thước và yaw ở xa hoặc bị che lâu hơn nhiều so với 1.0 "đơn vị". Tôi không bấm giờ thời gian sửa tay nên không kiểm chứng được tỉ lệ này.
- **Nhãn tham chiếu do chính tôi sửa từ pre-label.** Tôi nhìn box có sẵn rồi mới sửa, nên dễ giữ lại box "gần đúng" hoặc bỏ sót vật mà model cũng sót (thiên lệch neo theo pre-label). Box chỉ cần lệch dưới ngưỡng (0.3 m, 0.2 m, 10°) là được tính đúng, nên số "sửa" (0 ở tập A, 1 ở tập B) có thể thấp hơn công thật. Chi phí mỗi frame của tập B (31.2 / 12 ≈ 2.6) thấp hơn tập A sau tune (11.2 / 3 ≈ 3.7) một phần cũng có thể do cảnh khác nhau và do cách tôi soát.
