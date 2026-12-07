# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _(điền)_ · MSSV: _(điền)_ · Mã học viên (`--team`): _(điền)_

Máy đo: CPU Intel Core i5-1135G7 @ 2,40 GHz, số lõi 4 vật lý / 8 logic, RAM 16 GB, hệ điều hành Windows 10 Pro 64-bit (build 19045), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách thiết kế 100 ms cho từng bước trong luồng phê duyệt:

| Bước trong luồng phê duyệt | Ngân sách thiết kế (ms) | Lý do |
|---|---:|---|
| Mạng, API Gateway & xác thực | 10 | Chi phí TLS, định tuyến, parse payload và kiểm tra quyền. |
| Đọc feature trước giao dịch | 20 | Truy vấn Feature Store/DB để dựng vector đầu vào. |
| Tra vector | ≤ 25 (p99) | Phần ngân sách còn lại trong tổng 100 ms sau khi trừ 65 ms cho các bước còn lại và 10 ms dự phòng, đủ để thực hiện tìm k-NN mà không lấn sang quỹ thời gian của chấm điểm ML hay headroom. |
| Chấm điểm ML & luật nghiệp vụ | 25 | Suy luận mô hình kết hợp kết quả vector và các rule cứng (hạn mức, blacklist). |
| Ghi audit log & phản hồi | 10 | Lưu quyết định phê duyệt và trả kết quả về client. |
| Dự phòng (Headroom) | 10 | Bù đắp biến động mạng, GC pause và dao động tải nhẹ. |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Trung bình che giấu độ trễ đuôi (tail latency). Ví dụ giả định ở tải 2 000 TPS, nếu chỉ đạt mục tiêu trên độ trễ trung bình thì 1% giao dịch chậm nhất (~20 giao dịch mỗi giây) vẫn có thể vượt ngưỡng 100 ms và gây timeout (lưu ý CP1 chỉ đo riêng bước tra vector, đây là minh họa cho tác động ở mức toàn luồng). Với luồng nhiều bước nối tiếp, xác suất dính chậm ở một bước bị khuếch đại nên p99 mới phản ánh đúng chất lượng phục vụ ở biên.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): **p50 = 13,562 ms**, **p99 = 20,225 ms** (`recall = 1.0`, `catch_at_fpr = 0.8915`). Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: **Trong phép đo một client** ở quy mô hiện tại (70.119 dòng), **chưa cần ANN** vì exact search vẫn giữ p99 dưới ngưỡng 25 ms với độ chính xác tuyệt đối và không tốn chi phí build/RAM cho index. Ngoại suy tuyến tính theo số dòng với số chiều và điều kiện đo tương đương, ngưỡng chạm trần SLO 25 ms rơi vào khoảng $70\,119 \times \frac{25}{20,225} \approx \mathbf{86\,674\text{ dòng}}$ (~87 nghìn vector). Phép tính này ước lượng mốc mà exact search với cấu hình đã đo có thể vượt 25 ms; từ quy mô vượt ngưỡng này (hoặc khi có nhiều client đồng thời làm tăng độ trễ), cần cân nhắc chuyển sang ANN để giữ p99 ≤ 25 ms.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: Có hai mốc cần tách biệt (`pg-hnsw`, `ef_search=40`): (1) **Mốc vượt SLO** nằm ở đoạn **`8 → 16` client**, khi p99 tăng từ **23,76 ms** (1 356,4 QPS, đạt SLO ≤ 25 ms) lên **27,57 ms** (1 665,7 QPS, vượt ngưỡng 25 ms); (2) **Vùng đầu gối (knee)** nằm ở đoạn **`16 → 32` client** theo tiêu chí QPS tăng rất ít (chỉ nhích từ **1 665,7** lên trần **1 700,0 QPS**) trong khi p99 tăng mạnh lên **55,88 ms** (tới `conc = 64` thì QPS tụt còn **1 534,3 QPS** và p99 tăng dựng đứng lên **169,32 ms**). Kiểm `L=X*R` so với `conc`: Khớp sát trên toàn dải đo (`conc = 1 → 1,00`; `4 → 4,00`; `8 → 8,00`; `16 → 16,01`; `32 → 32,05`; `64 → 64,38`), cho thấy số đo nhất quán với mô hình hệ thống closed-loop. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: Giả định mỗi giao dịch phát sinh **1 truy vấn vector** và **tải được chia đều** giữa các replica; **QPS cao nhất trong các điểm đã đo còn đạt SLO** (p99 ≤ 25 ms) là **1 356,4 QPS** (tại `conc = 8`), nên số replica tối thiểu là $\lceil 2000 / 1356,4 \rceil = \lceil 1,47 \rceil = \mathbf{2\text{ replica}}$. Nếu áp dụng phương án dự phòng **3 replica** ($N+1$), mục tiêu là đảm bảo hệ thống vẫn chịu được tải 2 000 TPS dưới ngưỡng SLO ngay cả khi mất 1 node.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
