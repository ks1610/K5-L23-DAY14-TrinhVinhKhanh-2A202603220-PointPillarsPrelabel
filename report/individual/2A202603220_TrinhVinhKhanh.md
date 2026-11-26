# Báo cáo Day 14 — Trịnh Vinh Khánh — 2A202603220

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603220`
- `seed_tag` trong `frames_A.txt`: `AC-_MUFc`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: 
Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr, cần tăng tham số từ 0.4 ở hiện tại lên 0.7
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): 
khoảng hộp nằm ở vùng cây hai bên đường với điểm score thấp, không có vật thể thật. Tôi dự đoán ngưỡng trên sẽ loại phần lớn các hộp này, giảm công xóa. 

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
- Model học trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp), trong khi VF là dữ liệu khác. Model không biết Truck/Bus và bỏ sót nhiều Pedestrian/Cyclist.
- Tập tune chỉ có 3 frame, nên cấu hình "tốt nhất" có thể chỉ khớp với các frame đó.
Chi phí 0.3·xóa + 1.0·thêm + 0.5·sửa là một công thức ước lượng, không phải thời gian sửa thật. Ngưỡng ghép (BEV IoU ≥ 0.3, lệch tâm 0.3 m, v.v.) cũng là lựa chọn tùy ý.
- Số liệu chỉ tính trong bán kính 50 m.