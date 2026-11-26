# Báo cáo Day 14 — Nguyễn Thiên Phúc — 2A202603339

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603339`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mặc định `0.1` lên khoảng `0.3`–`0.4`), kết hợp với `min_points` (tăng từ `0` lên `5`–`10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV và camera tập A (`s01f44` có 43 cuboid, `s02f03` có 25 cuboid, `s04f32` có 19 cuboid), **box thừa (false positive) rất nhiều**: hàng loạt box Car (đỏ) và Cyclist (xanh lá) xuất hiện nhầm trên bụi cây, hàng rào dải phân cách, vỉa hè hai bên đường và các mảnh box nhỏ đè lên thân xe buýt (`s02f03`), do ngưỡng mặc định `score_thr=0.1` và `min_points=0` quá thấp. Dù chi phí thêm box sót (`1.0`) cao hơn xóa box thừa (`0.3`), lượng box thừa ở đây áp đảo nên việc tăng `score_thr` (và `min_points`) để lọc các dự đoán độ tin cậy thấp / ít điểm LiDAR sẽ giảm đáng kể số thao tác xóa và sửa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 51 | 8 | 0 | 23.3 |
| `best_config.json` | 24 | 11 | 0 | 18.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr`: `0.1` → `0.4` (`min_points` giữ nguyên `0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 10.8 (tốt nhất có thể 10.5)
  s02f03: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 4.1 (tốt nhất có thể 4.1)
  s04f32: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 3.6 (tốt nhất có thể 3.3)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Khá ổn định — khi bỏ từng frame ra, 2/3 frame (`s02f03`, `s04f32`) đều chọn đúng `score_thr=0.4`, còn `s01f44` chọn `0.5` với chi phí `10.8` (chỉ chênh `0.3` điểm so với mức tốt nhất `10.5` của `0.4`). Vì `score_thr=0.4` giảm chi phí đồng đều trên cả 3 frame (`11.5 → 10.5`, `6.8 → 4.1`, `5.0 → 3.6`) và không bị quá khớp vào riêng 1 frame nên tôi vẫn chọn `best_config.json` này cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603339/compare/s02f03.jpg)

- `scripts/pp_compare.py` báo giảm **22%** công sửa trên tập A (`23.3` xuống `18.2`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng với tham số chính `score_thr=0.4`, nhưng `min_points` không tạo thêm khác biệt ở ngưỡng này.** Tăng `score_thr` từ `0.1` lên `0.4` giúp giảm mạnh số box phải **xóa** từ `51` xuống `24` (bớt `27` box thừa, tiết kiệm `8.1` điểm), trong khi số box phải **thêm** chỉ tăng nhẹ từ `8` lên `11` (tốn thêm `3.0` điểm) và số box **sửa** vẫn là `0` — nhờ vậy tổng chi phí giảm `5.1` điểm (`22%`). Riêng `min_points` (`0`, `5`, `10`) khi đi cùng `score_thr=0.4` đều cho cùng `24` xóa / `11` thêm / `0` sửa (`18.2` điểm) vì các box ít điểm đa phần đã có độ tin cậy thấp (`< 0.4`) và bị lọc bởi `score_thr`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603339/frames_B.txt --config d14_2A202603339/best_config.json --gt d14_2A202603339/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 98 | 19 | 6 | 51.4 |

- Loại box tốn công sửa nhất ở tập B: Tính theo công thức chi phí (`51.4`), **box thừa phải xóa** tốn nhiều nhất (`98` box × `0.3` = `29.4` điểm, chiếm ~57% tổng chi phí — tập trung nhiều ở các frame đông vật cản ven đường như `s05f34`, `s02f46`, `s05f19` do dự đoán nhầm `Car`/`Cyclist` trên bụi cây, hàng rào, vỉa hè). Đứng thứ hai là **box bị sót phải thêm** (`19` box × `1.0` = `19.0` điểm — thường là xe ở xa/bị che khuất hoặc `Pedestrian`/`Cyclist` bị model bỏ sót), còn **box phải sửa** ít nhất (`6` box × `0.5` = `3.0` điểm, chủ yếu chỉnh hướng/kích thước hoặc lớp ở các frame có cảnh báo kích thước như `s02f11`, `s04f01`, `s05f00`).

## 5. Giới hạn

- **Chỉ tune trên 3 frame tập A:** Số lượng mẫu quá ít nên cấu hình tối ưu trên tập A (`score_thr=0.4`) chưa chắc tối ưu khi sang 12 frame đa dạng hơn ở tập B (tập B vẫn còn `98` box thừa và `19` box sót, chi phí `51.4`).
- **Chênh lệch miền giữa KITTI và dữ liệu VF:** Model học trên KITTI (LiDAR 64 tia, chỉ có 3 lớp `Car`, `Cyclist`, `Pedestrian`), không có lớp `Truck`/`Bus` (phải đổi lớp bằng luật kích thước ở hậu xử lý) nên dễ tạo nhiều box nhiễu ở vỉa hè/hàng rào và bỏ sót người đi bộ, xe máy/xe đạp hoặc cắt nhỏ xe lớn.
- **Chi phí là công thức xấp xỉ, chưa phản ánh thời gian sửa thật:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` dùng trọng số cố định và chỉ tính box trong bán kính `50 m`, chưa đo được thời gian thao tác thực tế trên CVAT (ví dụ căn lại góc yaw, kéo kích thước và đặt đáy cuboid sát mặt đường cho xe bị che khuất).
