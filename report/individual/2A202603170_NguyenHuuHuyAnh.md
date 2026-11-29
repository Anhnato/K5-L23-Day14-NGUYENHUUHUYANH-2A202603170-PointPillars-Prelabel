# Báo cáo Day 14 — Nguyen Huu Huy Anh — 2A202603170

- Mã học viên dùng với `--student`: `2A202603170`
- `seed_tag` trong `frames_A.txt`: `5a7fa52eb3`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):  ảnh BEV và các khung hình tập A có nhiều box thừa, đặc biệt ở vùng xa và ven đường; tăng ngưỡng điểm tin cậy có thể loại các dự đoán yếu.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`pred_A.json`, `ref_A.json`) | 0 | 0 | 0 | 0.00 |
| `best_config.json` | Chưa chạy sweep | Chưa chạy sweep | Chưa chạy sweep | Chưa chạy sweep |

- Số box theo từng frame ở cấu hình gốc: `s02f45` 46/46, `s04f40` 20/20, `s05f12` 34/34 (dự đoán/GT).
- Tham số đã đổi trong `best_config.json`: chưa có file `best_config.json` hoặc kết quả `sweep.csv` trong thư mục làm bài.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): chưa chạy; cần chạy sweep sau khi Data-VF và môi trường đã được chuẩn bị.
- Cấu hình gốc có chi phí sửa 0.00 trên cả 3 frame vì `pred_A.json` trùng hoàn toàn với `ref_A.json`. Đây không phải kết quả tune thực tế và cần kiểm tra lại quy trình tạo/sửa nhãn trước khi dùng để chọn cấu hình.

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
