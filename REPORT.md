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

**B1.** Bảng cấu hình (`results/sweep.csv`, `conc = 8`, kèm biểu đồ `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định | 63,3 | 371,1 | 889,3 | `ef_search=20` | 0,9059 | 2 395,2 |
| `pg-vchordrq` | mặc định | 14,6 | 394,3 | 875,8 | `probes=20` *(mốc `probes=10` đạt 0,8998 < 0,90)* | 0,9523 | 1 031,8 |
| `qd-int8` | mặc định | 9,1 | 755,0 | 837,3 | `ef=32` *(0 lỗi)* | 0,9065 | 1 861,5 |

*(Lưu ý khi đọc `results/pareto.png`: trên đường `qd-int8`, điểm `ef=32` trong bảng có 0 lỗi, nhưng hai điểm `ef=64` và `ef=256` ghi nhận lần lượt 6 lỗi và 2 lỗi.)*

* **VectorChord (`pg-vchordrq`) so với HNSW (`pg-hnsw`):** VectorChord build nhanh hơn khoảng **4,3 lần** (14,6 s so với 63,3 s) nhờ cấu trúc phân cụm lượng tử hóa (RaBitQ/IVF) thay vì chèn đồ thị tuần tự. Cái giá phải trả là **thông lượng thấp hơn ở cùng mức recall**: tại vùng recall ~0,95, `pg-vchordrq` (`probes=20`, recall 0,9523) chỉ đạt **1 031,8 QPS** (p99 = 23,98 ms), thấp hơn rõ rệt so với `pg-hnsw` (`ef_search=40`, recall 0,9533) đạt **1 872,9 QPS** (p99 = 10,92 ms).
* **`halfvec` giảm dung lượng bao nhiêu và vì sao QPS có thể tăng:** Về **mặt lý thuyết** (CP2 chưa đo trực tiếp cấu hình này), chuyển từ `float32` (4 byte/chiều) sang `float16` (`halfvec`, 2 byte/chiều) giảm **50%** dung lượng của phần dữ liệu vector. Nhờ kích thước nhỏ hơn, nhiều trang index hơn có thể nằm gọn trong RAM/CPU cache, giảm băng thông bộ nhớ đọc cho mỗi phép tính khoảng cách và giảm cache miss, từ đó QPS có thể tăng dù vẫn giữ cùng cấu trúc đồ thị HNSW.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, 3 lượt lặp cuối trong `results/sweep.csv`):
* **QPS:** **1 904,1**, **1 882,8**, **1 790,6** (trung bình **1 859,2 QPS**, độ lệch chuẩn mẫu **60,3 QPS ≈ 3,2%**, biên độ từ thấp nhất đến cao nhất **113,5 QPS ≈ 6,1%**).
* **Recall:** **0,9533** ở cả 3 lần (độ lệch chuẩn **0,0000** vì cùng một index cố định và tập truy vấn xác định).
* **Khác biệt tối thiểu đáng tin giữa hai cấu hình:** Từ biên độ 6,1% và độ lệch chuẩn mẫu 3,2% qua ba lượt đo, chọn ngưỡng thực dụng **≥ 10%** cho chênh lệch QPS để tránh nhầm lẫn nhiễu đo với cải thiện thật. Với recall trên cùng một bản build thì sai khác nhỏ đã mang tính tất định, nhưng khi so sánh khác bản build HNSW cần tính thêm dao động giữa các lần build (xem B3b).

**B3.** Bảng PaySim (`results/fraud.csv`, chọn các dòng đại diện từ 2 lần build HNSW, IVFFlat và baseline `none`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 20,225 |
| `hnsw` (`m=16, ef_c=64`, b1 / b2) | `ef_search=5` | 0,4739 / 0,4799 | 0,5005 / 0,5006 | 0,8725 / 0,8681 | 0,9639 / 0,9631 | 1,633 / 1,506 |
| `hnsw` (`m=16, ef_c=64`, b1 / b2) | `ef_search=40` | 0,9510 / 0,9619 | 1,0000 / 1,0000 | 0,8789 / 0,8862 | 0,9777 / 0,9783 | 1,860 / 1,986 |
| `hnsw` (`m=16, ef_c=64`, b1 / b2) | `ef_search=100` | 0,9577 / 0,9703 | 1,0000 / 1,0000 | 0,8853 / 0,8902 | 0,9784 / 0,9794 | 2,285 / 2,154 |
| `hnsw` (`m=4, ef_c=16`, b1 / b2) | `ef_search=5` | 0,4615 / 0,4434 | 0,5006 / 0,5005 | 0,8787 / 0,8533 | 0,9664 / 0,9581 | 1,456 / 1,494 |
| `hnsw` (`m=4, ef_c=16`, b1 / b2) | `ef_search=40` | 0,9007 / 0,8564 | 1,0000 / 1,0000 | 0,8902 / 0,8827 | 0,9784 / 0,9770 | 1,911 / 2,145 |
| `ivfflat` (`lists=265`) | `probes=1` | 0,8716 | 0,9997 | 0,8878 | 0,9785 | 1,511 |
| `ivfflat` (`lists=265`) | `probes=2` | 0,9767 | 1,0000 | 0,8911 | 0,9795 | 2,054 |
| `ivfflat` (`lists=265`) | `probes=8` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 3,134 |

- **B3a.** Cấu hình có `fill` < 1: (1) Mọi dòng `hnsw.ef_search=5` quan sát thấy trả về xấp xỉ 5/10 láng giềng (`fill = 0,5005–0,5006`) do `ef_search = 5` nhỏ hơn `k = 10`; (2) `ivfflat` với `probes=1` có `fill = 0,9997` (giả thuyết là do một vài list được quét có ít hơn 10 vector, vì file CSV chỉ ghi nhận thiếu kết quả chứ không nêu trực tiếp kích thước từng list). **Không có exception nào được ném ra** — hệ thống trả thiếu kết quả một cách âm thầm. Metric production cần theo dõi để phát hiện là **tỉ lệ lấp đầy kết quả (`fill_rate = returned_k / requested_k`)** hoặc **tỉ lệ truy vấn trả thiếu (`short_result_rate`, khi `returned_k < k`)**, kèm cảnh báo khi `fill_rate < 1,0`.
- **B3b.** Mức giảm recall so với mức giảm `catch@1%`:
  - **(i) Tại `ef_search=5` trên `m=16` (2 lượt build):** so với exact (`recall = 1,0`, `catch@1% = 0,8915`), recall giảm **52,0–52,6 điểm phần trăm** (`0,4739` và `0,4799`), nhưng `catch@1%` chỉ giảm **1,9–2,3 điểm phần trăm** (`0,8725` và `0,8681`).
  - **(ii) So với `m=4` (`ef_search=40`):** recall giảm **9,9–14,4 điểm phần trăm** (`0,9007` và `0,8564`), trong khi `catch@1%` chỉ giảm **0,13–0,88 điểm phần trăm** (`0,8902` và `0,8827`). Độ lớn chênh lệch `catch@1%` giữa `m=16` và `m=4` tại `ef_search=40` (**0,0035–0,0113**) nằm cùng cỡ với dao động giữa hai lần build của cùng một cấu hình (**0,0073** ở `m=16` và **0,0075** ở `m=4`); hơn nữa thứ tự còn đảo chiều giữa hai lượt (lượt 1 `m=4` cao hơn: `0,8902` so với `0,8789`; lượt 2 `m=16` cao hơn: `0,8862` so với `0,8827`), củng cố kết luận rằng chưa thấy cấu hình nào thắng ổn định về `catch@1%`.
  - **Giả thuyết giải thích cơ chế:** Điểm gian lận k-NN được tính bằng **tỷ lệ nhãn có trọng số nghịch đảo khoảng cách** của các láng giềng gần nhất thay vì đòi hỏi khớp đúng 10 ID gần nhất tuyệt đối; giả thuyết là khi ANN bỏ sót một số láng giềng exact, các láng giềng thay thế vẫn nằm trong cùng cụm đặc trưng nên `catch@1%` suy giảm chậm hơn nhiều so với `recall@10`.
  - **Đề xuất SLO cho hội đồng:** Nên theo dõi **cả hai chỉ số (`recall@k` và `catch@FPR`)**: `recall@k` (kèm `fill_rate`) là chỉ số kỹ thuật giúp phát hiện sớm lỗi cấu hình, suy thoái/phân mảnh index hoặc trả thiếu kết quả trước khi hiệu năng nghiệp vụ tụt mạnh; còn `catch@FPR` là chỉ số nghiệp vụ trực tiếp đo chất lượng bắt gian lận ở ngưỡng báo động giả cho phép, giúp phát hiện suy giảm do trôi dữ liệu ngay cả khi `recall@k` của index vẫn cao.
- **B3c.** Exact so với ANN và lập luận ở quy mô 100 triệu giao dịch: Trên PaySim (~70 nghìn dòng), khi so với `exact` (`catch@1% = 0,8915`, `AUC = 0,9796`, `p99 = 20,225 ms`), các cấu hình ANN như `hnsw` (`m=16, ef_search=100`: `catch@1% = 0,8853–0,8902`, `AUC = 0,9784–0,9794`, `p99 = 2,154–2,285 ms`) và `ivfflat` (`probes=2–8`: `catch@1% = 0,8911–0,8915`, `AUC = 0,9795–0,9796`, `p99 = 2,054–3,134 ms`) đạt chất lượng phân loại gần tương đương nhưng giảm p99 xuống còn ~2,1–3,1 ms. Ngoại suy tuyến tính lên quy mô **100 triệu giao dịch** (gấp ~1 400 lần tập PaySim) với điều kiện đo tương đương, exact search quét tuần tự ước tính tốn hàng chục giây mỗi truy vấn, vượt xa ngưỡng SLO 25 ms. Ở quy mô này, ANN kết hợp nén vector và phân mảnh (sharding) là các phương án cần được kiểm chứng bằng đo đạc thực tế để xác nhận khả năng giữ p99 ≤ 25 ms.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Số liệu `fraud_rate_by_week` trong `data/paysim/paysim-stats.json` cho thấy tỷ lệ giao dịch gian lận giảm nhẹ ở tuần đầu rồi tăng mạnh ở các tuần sau: **tuần 0: 0,225% → tuần 1: 0,149% → tuần 2: 0,335% → tuần 3: 1,881% → tuần 4: 2,815%** (tăng gấp ~12,5 lần từ tuần 0 đến tuần 4). Sự thay đổi tỷ lệ gian lận qua từng tuần là quan sát trực tiếp từ dữ liệu; còn việc phân bố đặc trưng của hành vi gian lận mới dịch chuyển lệch khỏi tập mẫu lịch sử và làm suy giảm `catch@1%` nếu không cập nhật index là các giả thuyết cần đo thêm trực tiếp theo tuần. Để ứng phó với rủi ro trôi dữ liệu này, hệ thống cần luật độ tươi (freshness SLO) với ngưỡng **insert lag p99 ≤ 2 s** (được kiểm chứng ở Phần D) nhằm đảm bảo các giao dịch và nhãn gian lận mới được nạp và sẵn sàng tra cứu kịp thời.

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
