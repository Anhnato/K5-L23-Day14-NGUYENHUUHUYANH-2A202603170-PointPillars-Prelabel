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

![so sánh](../../d14_2A202603170/compare/s02f45.jpg)

- `scripts/pp_compare.py` báo cấu hình tune giảm `0%` công sửa so với cấu hình gốc trên cả 3 frame tập A.
- Dự đoán ở mục 1 chưa được kiểm chứng đầy đủ: dù tôi dự đoán tăng `score_thr` sẽ giảm hộp thừa, kết quả gốc và sau tune đều có chi phí `0.0`; tức 0 box xóa, 0 box thêm và 0 box sửa trên từng frame. Điều này cho thấy nhãn tham chiếu tập A đang trùng với dự đoán gốc, nên không đủ bằng chứng để kết luận tăng `score_thr` đã cải thiện công sửa.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 242 | 15 | 0 | 87.6 |

- Loại box tốn công sửa nhất ở tập B: hộp thừa cần xóa. Cấu hình `best_config.json` tạo 411 hộp dự đoán so với 184 hộp GT; tổng 242 hộp thừa chiếm 72.6/87.6 đơn vị chi phí, còn 15 hộp sót làm phát sinh 15.0 đơn vị chi phí.

## 5. Giới hạn

- Chỉ 3 frame được dùng để tune và leave-one-out, nên cấu hình `best_config.json` có thể không ổn định khi áp dụng cho các frame ngoài tập A.
- Chi phí chỉ tính theo công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` và chưa phản ánh đúng thời gian thao tác thật, độ phức tạp của từng hộp hoặc thời gian kiểm tra.
