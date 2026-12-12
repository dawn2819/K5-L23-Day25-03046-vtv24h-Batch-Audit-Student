# Kế hoạch kiểm định · Nhóm 03046

> **Số liệu nền đã dùng (chỉ từ `check_setup.py --data data --counts`, chưa mở box 6 lô):**
> `lo1`: 6 frame (Car 142, Cyclist 69, Pedestrian 9; tổng 220) · `lo2`: 6 frame (Bus 4, Car 82, Cyclist 34, Pedestrian 14, Truck 11; tổng 145) · `lo3`: 6 frame (Car 138, Cyclist 38, Pedestrian 7; tổng 183) · `lo4`: 6 frame (Car 135, Cyclist 30, Pedestrian 5; tổng 170) · `lo5`: 6 frame (Car 123, Cyclist 49, Pedestrian 10; tổng 182) · `lo6`: 6 frame (Car 128, Cyclist 59, Pedestrian 5; tổng 192). Tổng cộng 36 frame, 1.092 box.

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (`L-Z` — sai độ cao đồng loạt theo class):** Một hoặc nhiều lô trong `lo1`–`lo6` (đặc biệt trên các class nhiều box như `Car` `n = 82–142` và `Cyclist` `n = 30–69`, hoặc `Truck` `n = 11` ở `lo2`) bị lệch độ cao `z` hàng loạt tương tự lỗi `E2` gặp ở T1 (`s01f02`), làm đáy box `z - h/2` lệch khỏi đáy tham chiếu và tách khỏi mặt đất LiDAR quanh box (`ctx.ground_z`). **Bác bỏ nếu** tại một lô, mọi class có `n ≥ 8` đều thỏa đồng thời `|median(z - h/2) - REF_BASE| ≤ 0,25 m` hoặc `|median(base - ground_z)| ≤ 0,20 m` (loại trừ trường hợp mặt đường dốc/nâng cao toàn cảnh), tỉ lệ `E2` trên class đó `< 30%`, và khi mở mẫu tối đa 3 box theo góc nhìn bên không thấy hiện tượng lơ lửng/chìm lặp lại.
- **H2 (`L-SIZE` — sai kích thước hàng loạt theo class):** Có lô bị co giãn kích thước (`l, w, h`) đồng loạt trên một class (`Car`, `Cyclist`, hoặc `Truck`), làm trung vị kích thước rơi ra ngoài Bảng 4.3 (hoặc lệch đồng hướng so với kích thước điển hình `Car 4,42 × 1,80 × 1,55 m` và trung vị các lô còn lại). **Bác bỏ nếu** tại lô đó, mọi class có `n ≥ 8` có trung vị `(l, w, h)` nằm trong Bảng 4.3, tỉ lệ box trong Bảng 4.3 `≥ 50%`, tỉ lệ vi phạm `E3` (`±15%` Bảng 4.3) `< 25%`, với `Car` không bị lệch đồng hướng cả 3 chiều `> 10%` so với `4,42 × 1,80 × 1,55 m`, và soi box trên LiDAR không thấy khe hở/cắt cụt lặp lại.
- **H3 (`L-XY` — lệch vị trí tâm trên mặt bằng XY):** Có lô bị trượt tọa độ `(x, y)` hàng loạt do lệch calib hoặc offset pre-label, khiến tâm box lệch khỏi tâm cụm điểm vật thể bên trong box (`ctx.points_in`, sau khi lọc nhiễu mặt đất và hiệu chỉnh độ lệch che khuất mặt trước theo phương xuyên tâm). **Bác bỏ nếu** với mọi class có `n ≥ 8` hộp dày điểm (`≥ 15` điểm vật thể/box), độ lớn vector trượt ngang ước lượng `hypot(dx, dy) ≤ 0,22 m` (hoặc tỉ lệ box có sai số khử che khuất cùng hướng `> 0,12 m` dưới `60%`).
- **H4 (`L-YAW` — ngược hướng đồng loạt):** Có lô bị lật hướng `yaw` (`> 135°`), dễ xảy ra ở `Cyclist` (`n = 30–69` mỗi lô) hoặc `Car` khi model đoán nhầm đầu–đuôi. **Bác bỏ nếu** trong các cặp `Cyclist` có `Car` lân cận trong `8 m` (`ctx.neighbors`), với tối thiểu `≥ 5` cặp hợp lệ, tỉ lệ cặp lệch `yaw > 135°` dưới `50%`, và kiểm tra tối thiểu 2 ảnh camera trong CVAT không thấy mũi tên hướng chỉ ngược đầu xe/xe đạp đồng loạt.
- **H5 (Nhiễu mẫu nhỏ ở `Bus = 4` tại `lo2` và `Pedestrian = 5` tại `lo4, lo6`):** Các nhóm có số lượng box rất ít (`Bus = 4` ở `lo2`; `Pedestrian = 5` ở `lo4, lo6`; `Pedestrian = 7` ở `lo3`) dễ gây cảnh báo giả nếu áp dụng ngưỡng thống kê cho mẫu nhỏ. **Bác bỏ nếu** chỉ kết luận lỗi cả lô trên nhóm `n < 8` khi soi trực tiếp thấy cùng một sai số lặp đồng nhất trên ít nhất `3` box độc lập kèm bằng chứng LiDAR/camera rõ ràng; nếu không đủ bằng chứng hoặc mẫu quá nhỏ thì giữ trạng thái **Hold** thay vì gán lỗi cả lô.

## 2. Thống kê sẽ tính (script)

Mỗi chỉ số tính theo từng `lô × class` trên tập box trong bán kính ngang `≤ 50 m`:

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box `(z - h/2)` & độ lệch `base - ctx.ground_z(box)` (`n ≥ 8`) | `Car, Truck, Bus, Cyclist, Pedestrian` | `REF_BASE` trong `README.md` (`-1,74 / -1,65 / -1,73 / -1,56 / -1,46 m`) & mặt đất `0 m` | `|median(base) - REF_BASE| > 0,25 m` **và** `|median(base - ground_z)| > 0,20 m` (hoặc `> 0,30 m` nếu thiếu `ground_z`); riêng `Pedestrian` xét thêm ngưỡng chìm `< -0,10 m` so với `ground_z` |
| Trung vị `(l, w, h)`, tỉ lệ trong Bảng 4.3, tỉ lệ cờ `E3` (`n ≥ 8`) | `Car, Truck, Bus, Cyclist, Pedestrian` | Khoảng Bảng 4.3 (`README.md`) & kích thước `Car` điển hình `(4,42 × 1,80 × 1,55 m)` | Trung vị ngoài Bảng 4.3, hoặc tỉ lệ trong Bảng 4.3 `< 50%`, hoặc `E3 ≥ 25%`, hoặc `Car` lệch đồng hướng cả 3 cạnh `> 10%` |
| Vector trượt ngang `(dx, dy)` từ tâm box tới tâm điểm vật thể `ctx.points_in` (khử che khuất xuyên tâm, `n_pts ≥ 15`, `n_box ≥ 8`) | `Car, Truck, Bus, Cyclist, Pedestrian` | `0 m` (tâm cụm điểm sau khử che khuất hướng tâm) | `hypot(dx, dy) > 0,22 m` với điều kiện góc ổn định (`cond < 20`) và `≥ 60%` box lệch cùng hướng (`> 0,12 m`) |
| Tỉ lệ `Cyclist` lệch `yaw > 135°` so với `Car` gần nhất trong `8 m` (`ctx.neighbors`) | `Cyclist` vs `Car` | Hướng `Car` lân cận (`≤ 135°`), tối thiểu `5` cặp | Tỉ lệ cặp lệch `> 135°` đạt `≥ 50%` (chỉ là dấu hiệu, bắt buộc mở `≥ 2` ảnh camera xác nhận) |
| Tỉ lệ box bị cờ theo mã `E2`, `E3`, `E6` (`n_pts < 5`) | Tất cả class | Phân bố các lô còn lại (chỉ dùng để soi ưu tiên & viết phiếu lỗi, không tự gắn `L-*`) | Chỉ báo phiếu lỗi / gợi ý box mở ở Vòng 2 |

## 3. Ngân sách 40 lần mở box

> Lưu ý: T1 thực hành trên frame Day 24 (`s01f02`), không thuộc 6 lô Day 25 nên `T1 đã mở = 0`. Tổng lượt `opened=Y` trên `audit_log.csv` giữ `≤ 40`.

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 4 | 2 | 1 | 7 |
| lo2 | 0 | 4 | 2 | 2 | 8 |
| lo3 | 0 | 4 | 2 | 1 | 7 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 1 | 6 |
| **Cộng** | **0** | **21** | **12** | **7** | **40** |

Cách rút box: Ở Vòng 2, ưu tiên tối đa `3` box bị script cảnh báo rõ nhất (kèm kiểm tra góc nhìn bên cho `L-Z`/`L-SIZE` và ảnh camera cho `L-YAW`/`lo2` có `Bus=4, Truck=11`) cộng `1` box ngẫu nhiên (theo seed nhóm) nếu lô đó có cảnh báo, hoặc `3` box ngẫu nhiên (theo seed nhóm) nếu lô `L-NONE`. Ở Vòng 3, mở `2` box khác hoàn toàn với Vòng 2 trên mỗi lô để xác minh sau sửa. `7` lượt Dự phòng chỉ mở khi hai vòng trước chưa đủ kết luận hoặc cần đối chứng thêm sau khi chỉnh tham số sửa.

## 4. Khi nào dừng, khi nào kết luận

- Script cảnh báo một batch: mở tối đa `3` box (gồm tối thiểu `1–2` lượt xem góc nhìn bên hoặc ảnh camera khi nghi `L-Z` hoặc `L-YAW`) để xác nhận trước khi chạy `scripts/fix_lot.py` sửa cả batch; nếu cả `3` box đều bác bỏ cảnh báo thì **dừng mở thêm** cho giả thuyết đó và ghi nhận cảnh báo giả vào `script_note.md`.
- Coi batch không có lỗi hàng loạt (`L-NONE`) khi script không gắn cờ `L-*` ở mọi class đủ mẫu (`n ≥ 8`) và soi ngẫu nhiên `2–3` box ở Vòng 2 cho thấy không có cùng một sai số lặp (`≤ 1` box lệch cùng kiểu); vẫn mở đủ `2` box khác ở Vòng 3 (hoặc giữ đủ hạn mức tối thiểu) để tránh bỏ sót lỗi script không bắt được (như cả `Car` và `Cyclist` cùng quay ngược hoặc lỗi trên nhóm nhỏ).
- Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`) khi thỏa đồng thời: (1) chỉ số thống kê của class đủ mẫu vượt ngưỡng ở Mục 2 và lệch rõ so với các lô bình thường khác, (2) khi mở soi `2–3` box độc lập thấy cùng một lỗi lặp nhất quán (cùng chiều, cùng biên độ) trên LiDAR/camera, và (3) nếu đã sửa bằng `fix_lot.py`, bản `batch_report_sau_sua.json` xóa được cờ và `≥ 2` box xác minh ở Vòng 3 đạt chuẩn; nếu bằng chứng mơ hồ hoặc cỡ mẫu quá nhỏ (`n < 8`), dừng sửa hàng loạt và đánh dấu **Hold**.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- (Chưa có thay đổi sau khi khóa kế hoạch.)
