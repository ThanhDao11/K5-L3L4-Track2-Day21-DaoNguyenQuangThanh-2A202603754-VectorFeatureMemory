# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Nguyễn Quang Thành · MSSV: 2A202603754 · Mã học viên (`--team`): 2A202603754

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

Bảng Phần C (`results/branch.csv`, `k = 10`, `ef_search = 40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| `branch=1` (9,78%) | `post-filter` | 0,392 | 0,3773 | 2,853 | 0 | `HNSW index scan` |
| `branch=1` (9,78%) | `iterative-strict` | 1,000 | 0,9460 | 1,980 | 0 | `HNSW index scan` |
| `branch=1` (9,78%) | `iterative-relaxed` | 1,000 | 0,9497 | 3,192 | 0 | `HNSW index scan` |
| `branch=1` (9,78%) | `exact-btree` | 1,000 | 1,0000 | 19,952 | 0 | `btree bitmap + sort` |
| `branch=1` (9,78%) | `rls` | 0,392 | 0,3773 | 4,919 | 0 | `HNSW index scan` |
| `branch=1` (9,78%) | `rls-iterative` | 1,000 | 0,9460 | 7,282 | 0 | `HNSW index scan` |
| `branch=1` (9,78%) | `qdrant` | 1,000 | 0,9933 | 8,349 | 0 | `qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors` |
| `branch=18` (1,04%) | `post-filter` | 0,045 | 0,0443 | 2,351 | 0 | `HNSW index scan` |
| `branch=18` (1,04%) | `iterative-strict` | 1,000 | 0,9310 | 10,461 | 0 | `HNSW index scan` |
| `branch=18` (1,04%) | `iterative-relaxed` | 1,000 | 0,9637 | 8,007 | 0 | `HNSW index scan` |
| `branch=18` (1,04%) | `exact-btree` | 1,000 | 1,0000 | 3,560 | 0 | `btree bitmap + sort` |
| `branch=18` (1,04%) | `rls` | 0,045 | 0,0443 | 7,987 | 0 | `HNSW index scan` |
| `branch=18` (1,04%) | `rls-iterative` | 1,000 | 0,9310 | 12,405 | 0 | `HNSW index scan` |
| `branch=18` (1,04%) | `qdrant` | 1,000 | 1,0000 | 4,733 | 0 | `qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors` |
| `branch=95` (0,20%) | `post-filter` | 1,000 | 1,0000 | 2,666 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `iterative-strict` | 1,000 | 1,0000 | 1,705 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `iterative-relaxed` | 1,000 | 1,0000 | 2,145 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `exact-btree` | 1,000 | 1,0000 | 3,616 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `rls` | 1,000 | 1,0000 | 6,332 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `rls-iterative` | 1,000 | 1,0000 | 5,044 | 0 | `btree bitmap + sort` |
| `branch=95` (0,20%) | `qdrant` | 1,000 | 1,0000 | 4,218 | 0 | `qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors` |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ:
  - **Tính tay so với số đo (`ef_search = 40`, $k = 10$):** Khi dùng HNSW lọc sau index (`post-filter` và `rls`), số ứng viên cùng chi nhánh kỳ vọng lọt qua là $40 \times \text{tỉ lệ chi nhánh}$, tương ứng $\text{fill kỳ vọng} = \min\left(1,\; \frac{40 \times \text{tỉ lệ chi nhánh}}{10}\right)$:
    - `branch=1` (tỉ lệ `0,0978`): $40 \times 0,0978 = 3,912\text{ dòng} \Rightarrow \text{fill kỳ vọng} = \mathbf{0,3912}$, khớp sát số đo **`0,392`** (khiến `recall` tụt xuống `0,3773`).
    - `branch=18` (tỉ lệ `0,0104` ~ 1%): $40 \times 0,0104 = 0,416\text{ dòng} \Rightarrow \text{fill kỳ vọng} = \mathbf{0,0416}$, khớp sát số đo **`0,045`** (khiến `recall` tụt xuống `0,0443`). Với `fill = 0,045`, giao dịch viên tại chi nhánh 1% chỉ thấy **trung bình 0,45 kết quả trên 10 kết quả yêu cầu** (tức phần lớn truy vấn bị thiếu nghiêm trọng hoặc không có hàng xóm nào để đối chiếu; lưu ý con số trung bình này chưa cho biết chính xác tỉ lệ truy vấn trả rỗng hoàn toàn).
    - `branch=95` (tỉ lệ `0,0020`): nếu duyệt HNSW post-filter thì kỳ vọng chỉ được $40 \times 0,002 = 0,08\text{ dòng} \Rightarrow \text{fill kỳ vọng} = \mathbf{0,0080}$, nhưng thực tế số đo đạt **`1,000`** vì planner Postgres tự bỏ HNSW và chuyển sang `btree bitmap + sort` trên toàn bộ 358 dòng của chi nhánh này.
  - **Vì sao kiểm thử "0 dòng lạ" (`foreign_rows = 0`) chưa đủ:** Tất cả các dòng `post-filter` và `rls` đều có `foreign_rows = 0`, tức **không quan sát thấy dòng ngoài chi nhánh trong các truy vấn đã đo**, nhưng hệ thống lại âm thầm trả thiếu kết quả (`fill = 0,045–0,392`) và làm sụp đổ chất lượng tìm kiếm (`recall = 0,0443–0,3773`). Kiểm thử đầy đủ cần kiểm tra đồng thời `foreign_rows = 0`, `fill = 1,0` và ngưỡng `recall`.
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh:
  - **Chi nhánh nhỏ nhất (`branch=95`, 0,20% — ~358 dòng):** Planner chọn **`btree bitmap + sort`** (`Bitmap Index Scan` trên B-tree `branch_id` kết hợp sort khoảng cách chính xác) ở mọi chế độ Postgres, đạt `fill = 1,0`, `recall = 1,0` với p99 chỉ **1,705–6,332 ms**.
  - **Chi nhánh ~10% (`branch=1`, 9,78% — ~17 605 dòng):** `exact-btree` (`btree bitmap + sort`) tốn tới **p99 = 19,952 ms** (p50 = 9,973 ms), chậm gấp **~6,2–10 lần** so với `iterative-strict` (p99 = 1,980 ms) và `iterative-relaxed` (p99 = 3,192 ms) trong phép đo một client.
  - **Luật chọn đường theo kích thước chi nhánh (trong phạm vi các mức đã đo):** Ở hai chi nhánh nhỏ đã đo (`0,20%` và `1,04%`, p99 lần lượt `3,616 ms` và `3,560 ms`), **exact B-tree** là lựa chọn có bằng chứng tốt vì vừa đạt `recall = 1,0` vừa nhanh; còn ở chi nhánh lớn khoảng **10%** (`branch=1`), **HNSW kết hợp `iterative_scan`** có p99 thấp hơn rõ rệt so với exact B-tree trong phép đo một client.
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài:
  - **`iterative-strict` (`strict_order`) vs `iterative-relaxed` (`relaxed_order`):** Cả hai đều tiếp tục mở rộng duyệt đồ thị HNSW (tối đa tới `hnsw.max_scan_tuples`) cho đến khi thu đủ $k = 10$ dòng thỏa bộ lọc chi nhánh, đưa `fill` từ `0,045`/`0,392` lên `1,000` và `recall` lên `0,9310–0,9637`. `strict_order` duy trì thứ tự khoảng cách nghiêm ngặt trong lúc duyệt, còn `relaxed_order` nới lỏng thứ tự tạm thời khi quét đồ thị. Về độ trễ đo được (mỗi điểm mới đo một lượt), `iterative-relaxed` có p99 thấp hơn `iterative-strict` ở `branch=18` (**8,007 ms** so với **10,461 ms**) nhưng lại cao hơn ở `branch=1` (**3,192 ms** so với **1,980 ms**), nên chưa đủ cơ sở để kết luận `relaxed` luôn nhanh hơn.
  - **Vì sao phải sắp xếp lại bên ngoài:** Do `relaxed_order` trả các ứng viên có thể lệch thứ tự khoảng cách chuẩn, câu truy vấn (`vlab/txstore.py`) đặt `LIMIT k` bên trong một CTE `MATERIALIZED` để giữ tập kết quả trung gian sau bước quét iterative, sau đó dùng `ORDER BY d + 0` ở truy vấn ngoài để sắp xếp lại theo khoảng cách các ứng viên đã lấy từ CTE.
- **C4.** Kết quả `leak` (`results/leak-20261207-203708.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1 864 | 0 | Đường chuẩn an toàn: đặt ngữ cảnh chi nhánh cục bộ trong transaction, RLS lọc đúng dữ liệu của chi nhánh. |
| `analyst, quên đặt branch` | 0 | 0 | Cơ chế fail-closed: thiếu `app.branch_id` thì policy đánh giá sai nên trả 0 dòng, không rò dữ liệu. |
| `pool: request trước SET (session), request sau quên` | 17 605 | 17 605 | Rò rỉ chéo chi nhánh qua connection pool: `SET` mức session còn bám lại trên connection khi tái sử dụng. |
| `view của superuser (security_invoker=false)` | 180 000 | 178 136 | Rò toàn bộ bảng: view mặc định chạy bằng quyền owner (superuser/BYPASSRLS) nên bỏ qua RLS. |
| `view security_invoker=true` | 1 864 | 0 | Đã vá đường lách view: view chạy bằng quyền người gọi (`analyst`) nên RLS có hiệu lực. |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Rò rỉ top-k toàn ngân hàng: hàm chạy bằng quyền owner nên tìm láng giềng trên toàn bộ 180 000 dòng. |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã vá đường lách hàm: chạy bằng quyền người gọi nên không rò dòng chi nhánh khác (`fill = 0,2` do chưa bật iterative scan). |
| `role BYPASSRLS (etl_job)` | 180 000 | 178 136 | Đúng thiết kế cho tiến trình ETL tổng hợp, nhưng là đặc quyền nhạy cảm cần kiểm soát chặt. |

  **Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở `docs/GUIDE.md` mục 2.4:**
  1. **Connection pool (`SET` mức session bám lại):**
     - *Cách sửa:* Chỉ dùng `SET LOCAL app.branch_id = '...'` trong phạm vi transaction (`BEGIN ... COMMIT`), kết hợp `RESET ALL` / `DISCARD ALL` ở lớp pooler khi trả kết nối về pool và cấm dùng `SET` mức session trong code ứng dụng.
     - *Kiểm thử CI:* Chạy 2 request nối tiếp trên cùng 1 connection từ pool: request 1 đặt chi nhánh A, request 2 không đặt `branch_id` — assert request 2 trả về `0` dòng (`foreign_rows = 0`).
  2. **View thường (`security_invoker = false`):**
     - *Cách sửa:* Khai báo `WITH (security_invoker = true)` cho mọi view truy cập bảng có RLS, bật `FORCE ROW LEVEL SECURITY` trên bảng gốc và không để ứng dụng kết nối bằng superuser.
     - *Kiểm thử CI:* Kiểm tra metadata `pg_class.reloptions` trong CI để fail nếu có view trên bảng nhạy cảm thiếu `security_invoker=true`, kèm test `SELECT` qua view dưới role `analyst` với `foreign_rows = 0`.
  3. **Hàm `SECURITY DEFINER`:**
     - *Cách sửa:* Dùng `SECURITY INVOKER` (mặc định); nếu bắt buộc dùng `SECURITY DEFINER`, phải cố định `SET search_path`, kiểm tra `current_setting('app.branch_id', true)` không rỗng (fail-closed) và lọc tường minh theo `branch_id` bên trong hàm.
     - *Kiểm thử CI:* Quét `pg_proc` (`prosecdef = true`) để chặn các hàm `SECURITY DEFINER` ngoài danh sách duyệt và gọi thử dưới role `analyst` để xác nhận `foreign_rows = 0`.
  4. **Role `BYPASSRLS`:**
     - *Cách sửa:* Tách riêng role ứng dụng (`analyst` với `NOSUPERUSER NOBYPASSRLS`) khỏi role vận hành ETL (`etl_job`), chỉ cấp `BYPASSRLS` cho đúng service account ETL và bật audit log mọi phiên của role này.
     - *Kiểm thử CI:* Truy vấn `pg_roles` (`rolbypassrls = true OR rolsuper = true`) trong CI và đối chiếu với allowlist được phê duyệt; fail nếu xuất hiện role lạ.
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó:
  - **Cơ chế:** Tạo **payload index** cho `branch_id` **trước** khi nạp dữ liệu để Qdrant tự động chuyển đổi linh hoạt giữa filterable HNSW (khi số điểm khớp vượt `full_scan_threshold ~ 2560`, như `branch=1` với 17 605 điểm đạt `recall = 0,9933`, `p99 = 8,349 ms`) và quét payload index chính xác (khi số điểm khớp dưới ngưỡng, như `branch=18` có 1 864 điểm và `branch=95` có 358 điểm đều đạt `recall = 1,0000`); đồng thời chặn truy cập trực tiếp vào Qdrant, ép mọi truy vấn đi qua lớp dịch vụ/gateway tự động lấy `branch_id` từ danh tính phiên và tiêm bộ lọc `must: branch_id` (fail-closed nếu thiếu).
  - **Cái giá:** Phải vận hành và đồng bộ thêm một hệ thống cơ sở dữ liệu tách rời ngoài PostgreSQL (dual-write/CDC, backup, giám sát); ngoài ra Qdrant không có RLS tích hợp theo role ở tầng DB nên bảo mật cô lập phụ thuộc hoàn toàn vào lớp wrapper ứng dụng, làm tăng rủi ro nếu có service nội bộ gọi thẳng vào Qdrant.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard của cấu hình đã chọn (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: Dòng `team=2A202603754`, `engine=pg-vchordrq`, `params=probes=11` (`ts = 2026-12-07 21:54:28`), tương ứng tệp `results/race-2A202603754-pg-vchordrq-20261207-215428.json`. Lượt này đạt **1 474,1 QPS**, **recall@10 = 0,9197**, **p99 = 30,65 ms**, **0 lỗi** (`errors = 0`) và **0 ghost hit** (`ghosts = 0`); ghi nhận **`slo_met = False`**, **`failed = p99`**, **`score = 0`** (1 474,1 QPS là thông lượng đo được, còn điểm đua bằng 0 vì p99 = 30,65 ms vượt ngưỡng SLO 25 ms).

`insert_lag_p99_s`: **0,101 s** · `erasure_lag_p99_s`: **0,080 s** · `write_ratio`: **0,996** (99,6%)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Phần A (`results/ramp.csv`):** Đoạn **`8 → 16` client** trên `pg-hnsw` (`ef_search=40`) chính là **mốc vượt SLO**, khi QPS tăng từ **1 356,4** lên **1 665,7 QPS** nhưng **p99 tăng từ 23,76 ms lên 27,57 ms** (vượt ngưỡng 25 ms, ngay trước vùng đầu gối bão hòa QPS ở `16 → 32` client). Do đó bài đua ở mức `conc = 16` kèm ghi/xóa đồng thời là vùng biên dễ vượt trần 25 ms.
2. **Phần B (`results/sweep.csv`):** Trên đường cong `pg-vchordrq` (`conc = 8`), tăng `probes` giúp tăng recall nhưng đánh đổi bằng QPS và p99: `probes=10` đạt `recall = 0,8998` (sát dưới mốc 0,90) với **1 490,0 QPS** và **p99 = 15,00 ms**, còn `probes=20` đạt `recall = 0,9523` nhưng QPS giảm xuống **1 031,8 QPS** và **p99 = 23,98 ms**. Khi tăng nhẹ lên `probes=11`, kết quả đo thực tế trong `results/race-2A202603754-pg-vchordrq-20261207-215428.json` đạt `recall_after_churn = 0,9197` (vượt ngưỡng 0,90) với **1 474,1 QPS**.
3. **Phần C (`results/branch.csv` và `results/leak-20261207-203708.json`):** Lọc sau index trên HNSW (`post-filter` / `rls`) làm `fill` tụt xuống **0,392** ở chi nhánh ~10% (`branch=1`) và **0,045** ở chi nhánh ~1% (`branch=18`), trong khi bật `iterative-strict` / `rls-iterative` khôi phục `fill = 1,000` (`recall = 0,9310–0,9460`), và tất cả các phép thử hợp lệ (gồm cả `analyst + SET LOCAL branch` và `analyst, quên đặt branch`) đều có **`foreign_rows = 0`**. Lưu ý phạm vi bằng chứng: bài `race` chỉ đo hiệu năng, độ tươi và xóa dưới tải hỗn hợp chứ **không đo rò rỉ chéo chi nhánh**, nên yêu cầu cô lập chi nhánh vẫn dựa trên kiểm thử Phần C và cơ chế RLS/policy ở tầng DB.
4. **So sánh hai lượt chính thức (`pg-vchordrq` vs `qd-int8` trong `results/leaderboard.csv`):** Hai lượt trượt hai tiêu chí khác nhau: `qd-int8` (`ef=32`, tệp `results/race-2A202603754-qd-int8-20261207-215316.json`) đạt `p99 = 22,69 ms ≤ 25 ms` và `1 636,6 QPS` nhưng trượt **`failed = no_errors`** vì ghi nhận **15 lỗi** với mẫu lỗi là client sẵn sàng sau khi cửa sổ đo bắt đầu (bên cạnh 6 lỗi ở `ef=64` và 2 lỗi ở `ef=256` trong `sweep.csv`), trong khi `pg-vchordrq` (`probes=11`) đạt **0 lỗi**, **0 ghost hit**, `recall = 0,9197` và chiếm ít RAM/dung lượng hơn (**580,3 MB** RAM, **394,4 MB** đĩa so với **812,8 MB** RAM, **755,0 MB** đĩa của `qd-int8`), chỉ vượt ngưỡng p99 **5,65 ms** (**30,65 ms** so với 25 ms).
5. **Giới hạn của lựa chọn (`5/6` tiêu chí đạt):** Cấu hình `pg-vchordrq` (`probes=11`) mới đạt **5/6** điều kiện SLO (`recall`, `no_errors`, `no_ghosts`, `fresh`, `writes_kept_up`) và trượt **`p99`** (`30,65 ms > 25 ms`, trong đó cửa sổ 5 giây đầu `t_s = 0,0` có `p99 = 119,99 ms` và toàn bộ các cửa sổ sau cũng đều trên 25 ms, dao động `25,75–35,74 ms`), nên **chưa thể kết luận hệ thống đạt đủ SLO**.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** **pgvector / VectorChord ngay trong PostgreSQL sẵn có** (không triển khai Qdrant tách riêng ở giai đoạn này).

1. **Số đo:** Cấu hình chọn nộp (`pg-vchordrq`, `probes=11`, `conc = 16` + ghi/xóa đồng thời trong `race`) đạt **1 474,1 QPS**, **`recall_after_churn = 0,9197`** (≥ 0,90), **0 lỗi**, **0 ghost hit**, `insert_lag_p99_s = 0,101 s` (≤ 2 s) và `write_ratio = 0,996` (≥ 0,95), nhưng **còn vướng `p99 = 30,65 ms`** (> 25 ms). Trên PaySim (`fraud.csv`, chưa đo riêng `probes=11`), `catch@1%` đạt **0,8789–0,8862** trên `pg-hnsw` (`m=16, ef_search=40`) và **0,8911** trên `ivfflat` (`probes=2`) so với `0,8915` của exact. Ở chi nhánh ~1% (`branch=18`, `branch.csv`), lọc sau index làm `fill` tụt còn `0,045`, trong khi `exact-btree` đạt `fill = 1,000`, `recall = 1,0000`, `p99 = 3,560 ms` (và HNSW `iterative-strict` đạt `fill = 1,000`, `recall = 0,9310`, `p99 = 10,461 ms`).
2. **Cô lập chi nhánh:** Bắt buộc ở tầng DB bằng `ENABLE/FORCE ROW LEVEL SECURITY` trên bảng giao dịch với policy `branch_id = nullif(current_setting('app.branch_id', true), '')::int` (fail-closed, trả 0 dòng nếu thiếu ngữ cảnh), kết hợp `SET LOCAL app.branch_id` trong transaction dưới role thường (`analyst`, `NOBYPASSRLS`). Kiểm thử `leak-*.json` xác nhận `foreign_rows = 0` khi dùng `SET LOCAL`, view `security_invoker = true` và hàm `SECURITY INVOKER`; rủi ro còn lại là rò chéo nếu dịch vụ mới dùng `SET` mức session trên connection pool hoặc kết nối qua role có `BYPASSRLS`.
3. **Dữ liệu nhạy cảm và quyền xoá:** Vector đặc trưng giao dịch thẻ gắn với thông tin tài chính/giao dịch khách hàng thuộc dữ liệu cá nhân nhạy cảm theo **Nghị định 356/2025/NĐ-CP, Điều 4 khoản 1 điểm k**; quyền yêu cầu xoá nằm ở **Luật BVDLCN 91/2025/QH15, Điều 4 khoản 1 điểm d**, còn các trường hợp, ngoại lệ và yêu cầu xoá an toàn nằm ở **Điều 14** của luật này, và **mốc thực hiện thông thường là 20 ngày** (kèm quy định riêng khi cần bên thứ ba hoặc điều kiện gia hạn) nằm ở **Nghị định 356/2025/NĐ-CP, Điều 5 khoản 4** (cần đối chiếu với văn bản chính thức trước khi nộp). Trong lab, hệ thống ánh xạ `customer_id` sang danh sách ID vector qua lineage rồi xoá theo các ID đó (trong production đề xuất đánh chỉ mục B-tree trên `customer_id` nếu lưu trực tiếp cột này). Giá trị **`erasure_lag_p99_s = 0,080 s`** đo thao tác kỹ thuật trong lab (nhỏ hơn nhiều so với mốc 20 ngày thông thường, dù chưa bao quát khâu tiếp nhận/phê duyệt nghiệp vụ); **`0 ghost hit`** kiểm tra truy vấn trực tuyến, chưa tính tuple hết hạn (`dead_rows = 656`) chờ `VACUUM`/optimizer dọn dẹp hoặc bản sao lưu. Nếu hồ sơ giao dịch gốc thuộc diện phải lưu giữ theo luật chuyên ngành, phương án kiến trúc đề xuất là chỉ giữ chứng từ gốc trong kho lưu trữ/audit tách biệt có kiểm soát chặt, đồng thời xoá hoặc tách vector khỏi chỉ mục tra cứu trực tuyến (hoặc ẩn danh hóa hoàn toàn không thể liên kết ngược tới `customer_id`) để chấm dứt việc dùng dữ liệu này cho mục đích chấm điểm online.
4. **Vận hành theo TT 09/2020/TT-NHNN:** Giả định hệ thống phê duyệt thẻ trực tuyến thuộc **cấp độ 3** theo **Điều 5** (vận hành 24/7, xử lý giao dịch thanh toán thời gian thực và ảnh hưởng trực tiếp tới an toàn hoạt động ngân hàng), đồng thời giả định ngân hàng phân loại dữ liệu giao dịch thẻ và vector đặc trưng hành vi khách hàng vào nhóm **thông tin bí mật** (diện hạn chế tiếp cận) theo **Điều 4** (cần đối chiếu với văn bản chính thức trước khi nộp). Tương ứng với diện thông tin bí mật hạn chế tiếp cận, áp dụng **Điều 8** để kiểm soát truy cập chặt theo nguyên tắc cần biết, mã hoá khi truyền tải (TLS) và mã hoá dữ liệu/tệp sao lưu khi lưu trữ (TDE/mã hoá ổ đĩa), chống rò rỉ dữ liệu; kết hợp **Điều 22** (sao lưu định kỳ và diễn tập khôi phục), **Điều 26** (ghi và bảo vệ log kiểm toán truy cập/đặc quyền `BYPASSRLS`) và **Điều 28, Điều 30** (quản lý tài khoản và phân quyền tách biệt giữa `analyst` qua RLS với `etl_job`). Nếu thêm Qdrant tách riêng, phải gánh thêm toàn bộ quy trình bảo vệ thông tin bí mật, sao lưu/khôi phục, log, quản lý tài khoản và tự xây lớp cô lập chi nhánh ở tầng ứng dụng vì Qdrant không có RLS gốc.
5. **Rollback:** Kích hoạt rollback ngay khi `p99 > 25 ms` kéo dài, **`catch@1%` giảm** vượt ngưỡng giám sát, hoặc xuất hiện lỗi / `ghost_hit > 0` / `foreign_rows > 0` / `insert_lag_p99_s > 2 s`. Phương án quay lại là dùng feature flag ở ứng dụng để tắt bước tra vector (quay về luồng chấm điểm ML + luật nghiệp vụ truyền thống) hoặc chuyển sang index HNSW dự phòng (với điều kiện index HNSW đã được dựng sẵn song song). Thời gian chuyển mạch ước lượng **dưới 1 phút** dựa trên thao tác đổi cấu hình ứng dụng (trong lab, lệnh `build` thay thế trực tiếp index PostgreSQL cùng họ nên chưa đo thực nghiệm việc chuyển đổi giữa hai index song song).
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng mobile money với 10 feature trước giao dịch, còn Cohere 100K là vector văn bản dùng làm proxy độ khó chứ không phải giao dịch thẻ thật; phép đo `ramp` và `race` chạy dạng **closed-loop** (hiệu ứng *coordinated omission* làm p99 thấp hơn tải **open-loop** thực tế); quy mô **95 000–200 000 dòng** còn nhỏ so với hàng chục/trăm triệu giao dịch thực (chưa phản ánh độ trôi tâm cụm của RaBitQ/IVF cần train lại định kỳ); và cấu hình chọn nộp (`pg-vchordrq`, `probes=11`) vẫn có **`p99 = 30,65 ms` (trượt ngưỡng ≤ 25 ms)** nên cần tối ưu thêm trước khi vận hành chính thức.

## Ghi chú dùng AI

- **Công cụ đã dùng:** Codex.
- **Dùng vào việc gì:** Hỗ trợ diễn giải kết quả đầu ra từ các tệp CSV/JSON trong thư mục `results/`, rà soát cấu trúc và văn phong trình bày cho các mục A–E trong `submission/REPORT.md` theo yêu cầu của `RUBRIC.md` và `docs/LAB.md`.
- **Phần tự kiểm lại bằng số đo:** Toàn bộ các lệnh benchmark (`fraud`, `ramp`, `sweep`, `branch`, `leak`, `churn`, `race`) và cấu hình `submission/race-config.json` được chạy trực tiếp trên máy lab. Các số liệu trong báo cáo được mình tự đối chiếu lại với từng tệp kết quả gốc trước khi chốt:
  - `results/fraud.csv`: `p50_ms`, `p99_ms`, `recall`, `fill`, `catch_at_fpr` và `roc_auc` của baseline `index=none` (`exact`), các cấu hình `hnsw` (`m=16` và `m=4` qua hai lần build với `ef_search` từ `5` đến `100`) và `ivfflat` (`lists=265`, `probes` từ `1` đến `32`).
  - `results/ramp.csv` và `results/ramp.png`: `qps`, `mean_ms`, `p99_ms`, `littles_L` và `server_cores` qua các mức `conc` từ `1` đến `64` của `pg-hnsw` (`ef_search=40`), cùng phép tính kiểm `L = X * R` và số replica cho ngưỡng `2 000 TPS`.
  - `results/sweep.csv` và `results/pareto.png`: `build_s`, `size_mb`, `mem_mb`, `recall`, `qps`, `p99_ms` và `errors` của ba cấu hình `pg-hnsw`, `pg-vchordrq` và `qd-int8` tại `conc = 8`, cùng ba lượt lặp cuối của `pg-hnsw` (`ef_search=40`).
  - `results/branch.csv` và `results/leak-20261207-203708.json`: `fill`, `recall`, `p99_ms`, `foreign_rows`, `plan` qua 21 dòng của ba chi nhánh (`branch=1`, `18`, `95`), phép tính tay `ef_search × tỉ lệ chi nhánh`, và `visible_rows` / `foreign_rows` của 8 phép thử RLS.
  - `results/leaderboard.csv` và `results/race-2A202603754-pg-vchordrq-20261207-215428.json` (đối chiếu thêm `results/race-2A202603754-qd-int8-20261207-215316.json`): `qps`, `p99_ms`, `recall`, `ghosts`, `write_ratio`, `insert_lag_p99_s`, `erasure_lag_p99_s`, `slo_met`, `failed`, `score` và các cửa sổ `timeline_p99`.
  - Tính hợp lệ tổng thể của thư mục nộp bài và các tệp frozen được kiểm tra cuối cùng bằng lệnh `python3 -m labkit` (`Sẵn sàng nộp.`).
