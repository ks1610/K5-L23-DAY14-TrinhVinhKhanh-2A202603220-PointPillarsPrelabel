# Báo cáo Day 14 — Trịnh Vinh Khánh — 2A202603220

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603220`
- `seed_tag` trong `frames_A.txt`: `AC-_MUFc`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: 
Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr, cần tăng tham số từ lớn hơn 0.1 như ở hiện tại
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): 
khoảng hộp nằm ở vùng cây hai bên đường với điểm score thấp, không có vật thể thật. Tôi dự đoán ngưỡng trên sẽ loại phần lớn các hộp này, giảm công xóa. 


## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 49 | 4 | 1 | 19.2 |
| `best_config.json` | 13 | 5 | 1 | 9.4 |

Theo từng frame:

| Frame | Gốc (xóa/thêm/sửa → chi phí) | `best_config.json` |
|---|---|---|
| s01f19 | 20 / 1 / 0 → 7.0 | 3 / 1 / 0 → 1.9 |
| s04f30 | 5 / 2 / 0 → 3.5 | 1 / 2 / 0 → 2.3 |
| s05f01 | 24 / 1 / 1 → 8.7 | 9 / 2 / 1 → 5.2 |

- Tham số đã đổi trong best_config.json: score_thr từ 0.1 lên 0.5 và min_points từ 0 lên 10. Các tham số còn lại giữ mặc định.
- Kết quả leave-one-out:
s01f19: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 1.9 (tốt nhất có thể 1.9)
s04f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 2.3 (tốt nhất có thể 2.3)
s05f01: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.2 (tốt nhất có thể 5.2)
- Ổn định: cả ba lượt leave-one-out đều chọn cùng một cấu hình, và chi phí trên mỗi frame bỏ ra bằng đúng mức tốt nhất có thể trong lưới. Vì vậy tôi chọn cấu hình này. Tuy nhiên, kết quả chỉ dựa trên 3 frame. Giá trị tốt nhất nằm ở biên lưới (score_thr = 0.5 và min_points = 10 là mức cao nhất đã thử), nên chưa biết các mức cao hơn có tốt hơn không. Chi phí giảm đều khi tăng score_thr từ 0.1 đến 0.5 trong bảng sweep, nên xu hướng này đáng ghi nhận.


## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603220/compare/s01f19.jpg)

- pp_compare.py báo cấu hình đã chọn giảm 51% công sửa trên tập A, từ 19.2 xuống 9.4. Trên từng frame: s01f19 từ 7.0 xuống 1.9, s04f30 từ 3.5 xuống 2.3, s05f01 từ 8.7 xuống 5.2.
- Số hộp: số hộp cần xóa giảm từ 49 xuống 13, số hộp cần thêm tăng từ 4 lên 5, số hộp cần sửa giữ nguyên ở 1.
- Dự đoán ở mục 1 đúng hay sai: Dự đoán đúng về hướng: tăng score_thr làm giảm chi phí công sửa. Số hộp cần xóa giảm mạnh từ 49 xuống 13, đúng như dự đoán về hộp thừa.


## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603220/frames_B.txt --config d14_2A202603220/best_config.json --gt d14_2A202603220/ref_B.json` (12 frame, cấu hình `best_config.json`):

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 47 | 12 | 3 | 27.6 |

Chi phí theo loại thao tác: xóa đóng góp 14.1 (51%), thêm 12.0 (43%), sửa 1.5 (5%). Thao tác thêm có đơn giá cao nhất nên chiếm tỷ trọng lớn dù số lượng ít hơn xóa.

- Frame tốn công nhất: s01f09 (chi phí 4.0, xóa 5, thêm 2, sửa 1), tiếp theo là s03f47 (3.3) và s01f35 (2.9, s04f24 cũng 2.9).
- Loại hộp tốn công nhất: Box Car được model dự đoán nhiều nhất, dẫn đến đây là box phải xóa nhiều nhất khi model dự đoán sai cùng với phải sửa lại nhiều nhất.

## 5. Giới hạn

- Số frame ít: tập A chỉ có 3 frame, và cấu hình được chọn nằm ở biên lưới (score_thr = 0.5, min_points = 10). Chưa biết mức cao hơn có tốt hơn không, nên kết quả có thể không tổng quát sang các frame khác.
- Lệch miền dữ liệu: model được huấn luyện trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp). Trên VF, model không có lớp Truck/Bus và đã bỏ sót Pedestrian/Cyclist ở xa. Tập B có 160 hộp dự đoán, trong đó 134 là Car.
- Chi phí là công thức ước lượng: 0.3·xóa + 1.0·thêm + 0.5·sửa` là trọng số giả định, không đo thời gian sửa thật. Ngưỡng ghép (BEV IoU ≥ 0.3, lệch tâm 0.3 m, lệch kích thước 0.2 m, lệch hướng 10°) cũng là lựa chọn tùy ý.
- Ghép nhãn có thể sai: một hộp có thể bị tính là sửa thay vì xóa + thêm, hoặc ngược lại, khi ghép theo BEV IoU. Điều này ảnh hưởng đến cách phân loại thao tác.