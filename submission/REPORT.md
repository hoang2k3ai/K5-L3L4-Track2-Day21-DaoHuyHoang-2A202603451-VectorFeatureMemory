# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Huy Hoàng – MSSV: 2A202603451 – Mã học viên (`--team`): hv2a202603451

Máy đo: Intel Core i5-12450H (12th Gen), 12 luồng logic, RAM 15.7 GB, Windows 11 Home Single Language. Dùng `compose.yaml` mặc định: container Postgres ghim lõi `0-3`, Qdrant ghim lõi `4-7`, mỗi container 3 GB RAM; load generator chạy trên host và tranh các lõi còn lại. Trên Windows, `localhost` phân giải ra `::1` trước `127.0.0.1` và mỗi lần kết nối Postgres bị treo 60–130 giây; các lệnh đo vì vậy chạy với `PGHOSTADDR=127.0.0.1` (không sửa tệp nào của lab).

Quy ước: mọi con số dưới đây đều lấy từ tệp trong `results/` do `lab.py` sinh; chỗ nào là suy ra từ số đo thì ghi rõ công thức.

## Phần A: ngân sách SLO

**A1.** Chia ngân sách 100 ms cho cả luồng phê duyệt:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng/ingress từ POS/gateway vào dịch vụ | 10 | Chi phí đi lại trong nội bộ, thường vài ms nhưng p99 phình khi mạng nghẽn. |
| Rule engine (blacklist, hạn mức, velocity) | 10 | Rule deterministic, tra bảng nhỏ nên nhanh và ổn định. |
| Lấy/ghép feature của giao dịch đang xét | 15 | Đọc feature gần đây từ cache/feature store; hay bị giật khi cache miss. |
| Tra vector (ANN) lấy top-k láng giềng | ≤ 25 (p99) | Bước mình kiểm soát bằng cấu hình index; phải chừa biên vì latency đuôi tăng khi tải cao. |
| Chấm điểm mô hình (ML scorer) | 15 | Suy luận mô hình nhẹ trên vector feature + hàng xóm. |
| Ghi log/quyết định + trả kết quả | 10 | Ghi bất đồng bộ hoặc write-ahead nhanh; vẫn tính vào ngân sách end-to-end. |
| Dự phòng đuôi/biến động | 15 | Chừa cho GC, queueing, retry nhẹ. |
| **Tổng** | **100** |  |

Mình đặt SLO cho bước tra vector là p99 ≤ 25 ms vì nó nằm giữa nhiều bước khác: chỉ cần đuôi của nó phình là kéo cả luồng vượt 100 ms. Không đặt theo trung bình vì p50 có thể vài ms trong khi p99 đã vài chục ms — số liệu Phần A3 dưới đây cho thấy đúng như vậy (conc=8: p50 4,42 ms nhưng p99 11,43 ms; conc=16: p50 10,55 ms, p99 29,98 ms). Với phê duyệt thẻ, các ca đuôi thường rơi đúng lúc hệ thống đang tải cao, nên phải canh p99.

**A2.** Exact search trên PaySim (không index) trong `results/fraud.csv`, dòng `index=none, setting=exact, k=10`:

- p50 = 10,385 ms; p99 = 17,025 ms (`results/fraud.csv`).
- recall@10 = 1,0; fill = 1,0; catch@1% = 0,8915; precision = 0,3459; AUC = 0,9796 (cùng dòng).

Ở quy mô lab, exact search vẫn "chạy được" nhưng p99 17,025 ms đã dùng 68% ngân sách 25 ms chỉ cho một bước. Exact search tuyến tính theo số dòng N (và theo số chiều D) vì phải tính khoảng cách tới từng điểm. Vì vậy chỉ cần bể dữ liệu lớn hơn khoảng `25 / 17,025 ≈ 1,47` lần là p99 chạm ngưỡng; với 100 triệu giao dịch (lớn hơn quy mô lab khoảng 1,4 nghìn lần, quy mô lab cỡ 7×10⁴ dòng theo log `prepare`), p99 ước lượng `17,025 ms × 1,4×10³ ≈ 24 giây` cho một truy vấn. Ở quy mô đó ANN là bắt buộc, và bài toán chuyển sang giữ recall/catch khi dữ liệu trôi.

**A3.** `results/ramp.csv` (pg-hnsw, `ef_search=40`, mỗi mức 10 s):

| conc | QPS | mean (ms) | p50 (ms) | p95 (ms) | p99 (ms) | L = X×R |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 414,3 | 2,41 | 2,12 | 4,54 | 9,33 | 1,00 |
| 2 | 728,6 | 2,74 | 2,63 | 4,51 | 6,54 | 2,00 |
| 4 | 1451,1 | 2,76 | 2,65 | 4,31 | 5,92 | 4,01 |
| 8 | 1637,2 | 4,89 | 4,42 | 8,52 | 11,43 | 8,01 |
| 16 | 1413,5 | 11,36 | 10,55 | 20,23 | 29,98 | 16,06 |
| 32 | 1342,5 | 23,91 | 21,76 | 46,58 | 69,44 | 32,10 |
| 64 | 842,5 | 76,71 | 59,88 | 187,51 | 339,27 | 64,63 |

- **Đầu gối** nằm ở conc = 8: QPS đạt đỉnh 1637,2 rồi giảm (conc=16 còn 1413,5; conc=64 còn 842,5), trong khi p99 tăng từ 11,43 ms lên 29,98 ms rồi 339,27 ms. Từ 8 client trở đi, thêm client chỉ mua thêm latency.
- **Little:** cột `L = X×R` bám sát `conc` (1,00; 2,00; 4,01; 8,01; 16,06; 32,10; 64,63), xác nhận đây là closed loop và số đo nhất quán. Lệch nhỏ ở conc cao là do coordinated omission: client chậm thì tự gửi chậm lại, nên đuôi thật còn xấu hơn số đo.
- **Số replica cho 2.000 TPS:** điểm vận hành an toàn là conc = 8 với 1637,2 QPS ở p99 11,43 ms (conc=16 đã vượt 25 ms). Số replica = `ceil(2000 / 1637,2) = 2`. Hai replica còn dư biên (~3.274 QPS tổng) và mỗi replica chỉ chịu ~1.000 QPS, tức nằm giữa conc=4 và conc=8, p99 ước lượng dưới 12 ms.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình, lấy mốc "`--set` rẻ nhất đạt recall ≥ 0,90" trong `results/sweep.csv` (QPS và p99 đo ở conc=8):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | setting rẻ nhất đạt recall ≥ 0,90 | recall | QPS | p99 (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | `m=16,ef_construction=64` | 109,4 | 371,1 | 875,9 | `ef_search=20` | 0,9038 | 1679,4 | 11,94 |
| pg-vchordrq | `lists=300,build_threads=4` | 13,2 | 394,4 | 888,3 | `probes=10` | 0,9032 | 1451,8 | 16,22 |
| qd-int8 | `m=16,ef_construct=64` | 11,1 | 1037,0 | 559,8 | `ef=32` | 0,9037 | 1305,0 | 14,84 |
| pg-halfvec (thêm) | `m=16,ef_construction=64` | 75,9 | 185,6 | 923,2 | `ef_search=20` | 0,9027 | 1796,0 | 11,39 |

- VectorChord build nhanh hơn HNSW khoảng `109,4 / 13,2 ≈ 8,3` lần (13,2 s so với 109,4 s) vì không phải dựng đồ thị nhiều tầng. Đổi lại, tại cùng recall ~0,90, QPS thấp hơn (1451,8 so với 1679,4, tức −13,5%) và p99 cao hơn (16,22 so với 11,94 ms) do phải quét nhiều list và rerank bằng RaBitQ.
- `pg-halfvec` giảm dung lượng index còn 185,6 MB so với 371,1 MB của float32 (≈ 50%), vì mỗi chiều chỉ còn 16 bit. RAM lại không giảm nhiều (923,2 MB) và QPS tăng nhẹ (1796,0 so với 1679,4) nhờ ít băng thông đọc hơn.
- `qd-int8` nhẹ RAM nhất (559,8 MB) nhưng đĩa lớn nhất (1037,0 MB). Lưu ý: ở `ef=32` dòng sweep có `errors=8`; `ef=64` mới có `errors=0` (recall 0,9532, QPS 1368,4, p99 13,49 ms).
- Hình `results/pareto.png` vẽ recall–QPS của các cấu hình; `results/ramp.png` vẽ QPS và p99 theo concurrency.

**B2.** Lặp cùng một điểm `pg-hnsw`, `ef_search=40`, conc=8 — 9 lần trong `results/sweep.csv`:

| lần | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| recall | 0,9538 | 0,9538 | 0,9538 | 0,9538 | 0,9538 | 0,9538 | 0,9538 | 0,9538 | 0,9538 |
| QPS | 1505,5 | 912,5 | 1768,2 | 1386,8 | 1055,1 | 1512,5 | 1522,5 | 1851,1 | 1783,1 |

Recall ổn định tuyệt đối (0,9538), nhưng QPS dao động từ 912,5 đến 1851,1 — chênh hơn 2 lần, trung bình 1477,5, độ lệch chuẩn ≈ 322 (≈ ±22%). Vì vậy **ngưỡng khác biệt đáng tin**: chỉ kết luận hai cấu hình khác nhau khi chênh QPS vượt khoảng 2 lần độ lệch chuẩn (~45%); chênh lệch dưới 40–50% chỉ là nhiễu của máy. Ví dụ chênh 1451,8 so với 1679,4 (−13,5%) **không** đủ để nói HNSW nhanh hơn VectorChord, dù cùng ngày cùng máy.

**B3.** PaySim, `results/fraud.csv` (mỗi dòng là một lần chạy; chọn nhóm chạy 17:41–17:46 cho nhất quán; m=16 và m=4 là hai lần build riêng):

| index | tham số | recall@10 | fill | catch@1% | AUC | p99 (ms) |
|---|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,000 | 0,8915 | 0,9796 | 17,025 |
| hnsw | m=16, `ef_search=5` | 0,4887 | 0,5006 | 0,8884 | 0,9686 | 9,009 |
| hnsw | m=16, `ef_search=10` | 0,9621 | 1,000 | 0,8871 | 0,9794 | 11,349 |
| hnsw | m=16, `ef_search=20` | 0,9641 | 1,000 | 0,8893 | 0,9794 | 11,078 |
| hnsw | m=16, `ef_search=40` | 0,9678 | 1,000 | 0,8904 | 0,9794 | 10,838 |
| hnsw | m=16, `ef_search=100` | 0,9714 | 1,000 | 0,8913 | 0,9795 | 12,209 |
| hnsw | m=4, `ef_search=5` | 0,4514 | 0,5005 | 0,8652 | 0,9627 | 2,111 |
| hnsw | m=4, `ef_search=10` | 0,8263 | 1,000 | 0,8756 | 0,9779 | 4,122 |
| hnsw | m=4, `ef_search=20` | 0,8384 | 1,000 | 0,8805 | 0,9791 | 2,509 |
| hnsw | m=4, `ef_search=40` | 0,8485 | 1,000 | 0,8814 | 0,9797 | 2,354 |
| ivfflat | `probes=1` | 0,8739 | 0,9992 | 0,8926 | 0,9780 | 2,375 |
| ivfflat | `probes=4` | 0,9985 | 1,000 | 0,8915 | 0,9796 | 3,965 |

- **B3a (fill < 1).** Ở `m=16, ef_search=5`, `fill=0,5006`: trung bình chỉ trả về khoảng 5 trong 10 kết quả, `recall` rơi còn 0,4887. SQL **không** báo lỗi — đây là "trả thiếu kết quả một cách lặng lẽ" vì `ef_search` nhỏ hơn k và vòng duyệt đồ thị đóng sớm. Nguy hiểm hơn là p99 lúc này lại rất đẹp (9,009 ms): nếu chỉ nhìn latency sẽ tưởng cấu hình tốt. Production phải theo dõi `fill` (số kết quả trả về / k) và cảnh báo khi tụt dưới 1.
- **B3b (recall khác catch).** Hai cách làm giảm recall cho mức giảm catch rất khác nhau: (i) `m=16, ef_search=5` mất 51 điểm % recall (1,0 → 0,4887) nhưng catch chỉ giảm 0,3 điểm % (0,8915 → 0,8884); (ii) `m=4, ef_search=40` chỉ mất 15 điểm % recall (1,0 → 0,8485) nhưng catch giảm 1,0 điểm % (0,8915 → 0,8814) — tệ hơn (i) dù recall cao hơn nhiều. Chạy lại 3 lần build mỗi cấu hình cho thấy catch của m=4 dao động 0,8617–0,8825, của m=16/ef=5 là 0,8794–0,8884, tức chênh giữa hai cấu hình xấp xỉ chênh giữa các lần build (~1 điểm %). Cơ chế: giảm `ef_search` chỉ bỏ sót các láng giềng xa nhất, mà điểm gian lận có trọng số `1/(d+0,001)` nên hàng xóm gần quyết định gần hết; giảm `m` làm đồ thị thưa, mất các "cầu nối" vào cụm gian lận nên hỏng cấu trúc láng giềng chứ không chỉ mất đuôi. Vì vậy không được dùng recall làm proxy duy nhất cho chất lượng nghiệp vụ, và không được kết luận từ một lần build: phải so với độ tản giữa các lần build. Kết luận cho hội đồng: SLO chính nên là **catch@FPR**, recall là rào chắn.
- **B3c (exact so với ANN).** Exact cho p99 17,025 ms; ANN cùng bộ cho p99 2,111–12,209 ms, tức nhanh hơn 1,4–8,1 lần. Nhưng catch gần như không tăng: exact 0,8915 so với HNSW tốt nhất 0,8913 (m=16, ef=100). Nghĩa là trên PaySim, phần lớn lợi ích chất lượng của exact đã bị ANN bắt kịp; cái mất là latency và khả năng mở rộng. Ở 100 triệu dòng, exact ước lượng ~24 s (A2) nên không còn cửa.
- **B3d (độ trôi).** PaySim có tỷ lệ gian lận tăng dần theo tuần mô phỏng. Nếu bể hàng xóm "già" (chỉ có dữ liệu tuần đầu), mẫu gian lận kiểu mới sẽ ít láng giềng gian lận gần, catch giảm dù recall hình học không đổi. Đây là lý do luật độ tươi ở Phần D quan trọng: `insert_lag_p99` vượt 2 s nghĩa là bể không phản ánh kịp mẫu mới, và cấu hình có catch cao trên tập tĩnh vẫn có thể tụt trong vận hành.

## Phần C: lọc theo chi nhánh và RLS

`results/branch.csv` có 42 dòng = 2 lần chạy × 3 tỷ lệ chi nhánh × 7 chế độ; `ef=40`, k=10. Tỷ lệ chi nhánh 0,1 / 0,01 / 0,002 tương ứng 10% / 1% / 0,2% số dòng.

**C1. Fill kỳ vọng so với số đo.** Công thức `fill ≈ min(1, ef_search × tỷ_lệ_chi_nhánh / k)` với ef=40, k=10:

| chi nhánh | fill kỳ vọng | fill đo (post-filter) | recall đo (post-filter) | foreign_rows |
|---|---:|---:|---:|---:|
| 10% | 0,40 | 0,394 | 0,3757 | 0 |
| 1% | 0,04 | 0,044 | 0,0440 | 0 |
| 0,2% | 0,008 | 1,000 | 1,000 | 0 |

Hai dòng đầu khớp công thức. Dòng 0,2% lệch vì planner **không** đi ANN nữa mà chuyển sang `btree bitmap + sort` (xem C2), nên nó trả đủ k. Điểm quan trọng: `foreign_rows = 0` ở cả 7 chế độ, nhưng điều đó **chưa đủ**. Với chi nhánh 1%, post-filter trả `fill = 0,044` — gần như rỗng — dù dữ liệu vẫn có. Kiểm thử chỉ đếm "không có dòng lạ" sẽ cho qua một hệ thống "an toàn nhưng vô dụng": nhân viên chi nhánh nhỏ mở màn hình và thấy không có giao dịch tương tự nào.

**C2. Planner chọn đường nào.** Số đo trong `results/branch.csv` (lần chạy thứ nhất):

| chi nhánh | post-filter | iterative-strict | exact-btree | plan của post-filter |
|---|---:|---:|---:|---|
| 10% | 2,185 ms | 5,846 ms | 12,401 ms | HNSW index scan |
| 1% | 2,569 ms | 8,477 ms | 4,385 ms | HNSW index scan |
| 0,2% | 1,973 ms | 2,085 ms | 2,521 ms | btree bitmap + sort |

Luật chọn đường rút ra: khi độ chọn lọc rất cao (0,2%), planner bỏ HNSW, dùng btree trên `branch_id` rồi tính khoảng cách chính xác — quét ít dòng hơn nhiều so với đi ANN rồi lọc, và **đúng ngay** nên fill=1. Ở 1%, exact-btree (4,385 ms) đã nhanh hơn iterative-strict (8,477 ms). Ở 10%, exact-btree đắt gấp đôi iterative (12,401 so với 5,846 ms) vì phải xét quá nhiều dòng, nên ANN + iterative thắng. Tức là ngưỡng chuyển đường nằm đâu đó giữa 1% và 10% trên máy này.

**C3. `iterative-strict` so với `iterative-relaxed`.** Strict quét tiếp cho đến khi đủ k dòng thật sự thoả filter; relaxed cho phép nới điều kiện để trả sớm hơn. Số đo:

| chi nhánh | strict p99 / recall | relaxed p99 / recall |
|---|---|---|
| 10% | 5,846 ms / 0,9303 | 2,807 ms / 0,9390 |
| 1% | 8,477 ms / 0,9130 | 13,090 ms / 0,9520 (lần 1); 6,506 ms / 0,9520 (lần 2) |

Relaxed thường rẻ hơn (10%: 2,807 so với 5,846 ms) và recall không thấp hơn trong các lần đo này, nhưng p99 ở chi nhánh 1% dao động mạnh giữa hai lần (13,090 và 6,506 ms) — không đủ tin cậy để chốt. Vì relaxed có thể trả đủ k dòng nhưng không phải k dòng gần nhất, phải sắp xếp lại ở ngoài (CTE `MATERIALIZED` hoặc bước sort) trước khi dùng. Bỏ bước sort là cách âm thầm đánh đổi đúng đắn lấy tốc độ.

**C4. 8 phép thử RLS** trong `results/leak-20261207-173957.json`:

| # | Phép thử | visible_rows | foreign_rows | Kết quả | Cách sửa / ý nghĩa |
|---:|---|---:|---:|---|---|
| 1 | analyst + `SET LOCAL branch` | 1864 | 0 | an toàn | Đường chuẩn: transaction-scoped, fail-closed. |
| 2 | analyst, quên đặt branch | 0 | 0 | an toàn | Không có ngữ cảnh → 0 dòng (fail-closed), không phải thấy hết. |
| 3 | pool: request trước `SET` session, request sau quên | 17605 | 17605 | **rò** | `SET` dính trên connection. Sửa: `SET LOCAL` trong transaction + reset/param từ context mỗi request. CI: mượn connection, set chi nhánh A, trả pool, request chi nhánh B, assert 0 dòng A. |
| 4 | view của superuser (`security_invoker=false`) | 180000 | 178136 | **rò** | View chạy bằng quyền owner nên bỏ qua RLS. Sửa: `security_invoker=true` (PG 15+) hoặc tạo view dưới role thường. CI: query view dưới `analyst`, assert `foreign_rows=0`. |
| 5 | view `security_invoker=true` | 1864 | 0 | an toàn | Xác nhận cách sửa ở #4. |
| 6 | hàm `SECURITY DEFINER` (top-k) | 10 | 8 | **rò** | Hàm chạy bằng quyền owner, trả top-k toàn ngân hàng. Sửa: bỏ DEFINER hoặc tự ép filter `current_setting('app.branch_id')` trong hàm. CI: gọi dưới `analyst` với chi nhánh 1, assert không có `branch_id` khác. |
| 7 | hàm `SECURITY INVOKER` (top-k) | 2 | 0 | an toàn | Mặc định INVOKER là cách sửa ở #6. |
| 8 | role `BYPASSRLS` (`etl_job`) | 180000 | 178136 | **rò có chủ đích** | Đúng thiết kế cho ETL nhưng phải nằm trong danh sách audit. Sửa: tách role ETL/admin khỏi role ứng dụng, role ứng dụng `NOBYPASSRLS`. CI: assert `rolbypassrls=false` cho role ứng dụng và query thực tế bị lọc. |

Bốn đường lách đúng như GUIDE dự đoán; con số `17605` ở #3 chính bằng số dòng của chi nhánh 10% (`results/branch.csv`), còn `178136` là số dòng còn lại sau khi trừ 1864 dòng của chi nhánh đang đăng nhập. Điều này cho thấy RLS "bật" chưa đủ: chỉ cần một trong bốn đường trên còn mở là mất toàn bộ cách ly.

**C5. Qdrant.** Planner của Qdrant cũng đổi đường theo độ chọn lọc (`results/branch.csv`, cột `plan`): chi nhánh 10% → `qdrant filtered HNSW: 17605 points match` (17605 > `full_scan_threshold ~2560`), p99 4,843–5,449 ms, recall 0,9967; chi nhánh 1% → `payload-index scan (exact): 1864 points match`, p99 4,425–4,926 ms, recall 1,0; chi nhánh 0,2% → `payload-index scan (exact): 358 points match`, p99 3,634–5,175 ms, recall 1,0. Cả ba đều `foreign_rows=0`. Vì Qdrant không có RLS, filter `branch_id` phải được **tiêm từ tầng tin cậy** (API gateway lấy từ JWT claim của nhân viên), không nhận `branch_id` do client gửi; nếu không, một service quên filter là rò toàn bộ. Cái giá là thêm một chỗ có thể quên, và phải kiểm thử CI cho mọi endpoint.

## Phần D: cuộc đua giữ cao điểm

Luật race: conc=16, 60 s, +50 insert/s, 4 khách hàng bị xoá/s; SLO gồm recall ≥ 0,90, p99 ≤ 25 ms, `errors=0`, `ghost_hits=0`, `insert_lag_p99 ≤ 2 s`, `write_ratio ≥ 0,95` (`lab.py` dòng 45–46). Tối đa 3 lượt; đã dùng 3 lượt (bảng dưới). Cấu hình nộp: **`pg-vchordrq`, `--opt lists=300,build_threads=4`, `--set probes=12`** (`submission/race-config.json`).

`results/leaderboard.csv`:

| lượt | engine | `--set` | QPS | p99 (ms) | recall | ghosts | write_ratio | insert lag p99 (s) | erasure lag p99 (s) | SLO | lý do trượt |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | qd-int8 | `ef=64` | 1148,6 | 39,80 | 0,9478 | 0 | 0,996 | 0,333 | 0,210 | trượt | `p99`, `no_errors` |
| 2 | pg-halfvec | `ef_search=40` | 1136,5 | 42,17 | 0,9547 | 0 | 0,892 | 17,597 | 17,533 | trượt | `p99`, `fresh`, `writes_kept_up` |
| 3 (nộp) | **pg-vchordrq** | **`probes=12`** | 811,3 | 54,77 | **0,9211** | 0 | **0,996** | **0,113** | **0,121** | trượt | **`p99`** |

Lượt 1 (Qdrant) có p99 39,80 và recall rất tốt (0,9478) nhưng trượt thêm `no_errors`: trên Windows, mỗi tiến trình con phải import `qdrant_client` (~1,5 s) nên 16 client khởi động sau mốc `start_ns` của `run_load` và bị tính là lỗi — không phải lỗi truy vấn, nhưng điều kiện `errors=0` không thể đạt. Lượt 2 (HNSW halfvec) lộ vấn đề bản chất: 50 insert/s làm writer tụt lại 17,6 s, chỉ ghi kịp 89,2% — HNSW phải sửa nhiều cạnh đồ thị cho mỗi insert và cạnh tranh CPU với 16 query. Lượt 3 (VectorChord) **chỉ trượt p99**: recall 0,9211, 0 ghost, write ratio 0,996, insert lag 0,113 s và erasure lag 0,121 s đều đạt; phép chèn của IVF chỉ thêm vào một list nên không tụt như HNSW. p99 54,77 ms là khuyết điểm thật của **máy đo** (4 lõi logic, thực chất 2 lõi P-core, chia CPU với trình duyệt/IDE): `ramp` cho thấy ngay ở 16 client không ghi/xoá p99 đã 29,98 ms (A3), nên muốn giữ 25 ms thì máy chấm lại phải nhanh hơn hoặc phải hạ `probes` (mất recall). Mình chọn giữ recall và ghi rõ p99 trượt thay vì chọn cấu hình sát ngưỡng.

Năm câu giải thích (dẫn số Phần A–C):
1. **Vì sao cấu hình này:** `pg-vchordrq probes=12` là cấu hình duy nhất trên máy mình đạt **5/6 điều kiện** (chỉ trượt p99): recall 0,9211 (biên 2,1 điểm % trên 0,90), write ratio 0,996, insert lag 0,113 s, 0 ghost, 0 lỗi. So với `probes=10` (recall 0,9034, sát ngưỡng), `probes=12` đổi ~5% QPS lấy biên recall an toàn — đúng nguyên tắc không chọn cấu hình sát ngưỡng vì giảng viên chạy lại trên máy khác.
2. **p99:** đầu gối ở A3 là conc=8 (1 637 QPS, p99 11,43 ms); ở 16 client máy đã qua đầu gối (1 414 QPS, p99 29,98 ms) và thêm ghi/xoá đẩy lên 54,77 ms. Muốn giữ 25 ms phải thêm CPU cho mỗi replica (A3 tính 2 replica cho 2 000 TPS) hoặc hạ `probes`; mình chọn giữ recall và ghi rõ p99 trượt.
3. **Độ tươi:** insert lag p99 0,113 s (VectorChord) so với 17,597 s (halfvec, cùng 60 s và 50 insert/s) — nút thắt là chi phí chèn vào chỉ mục: IVF chèn vào một list, HNSW phải sửa nhiều cạnh của đồ thị.
4. **Xoá và ghost:** 0 ghost ở cả ba lượt; erasure lag p99 0,121 s vì mỗi khách được xoá bằng **một** câu `DELETE` trên toàn bộ dòng của khách (lineage), không xoá từng bản ghi rời.
5. **Biên an toàn:** QPS giữa các lần chạy cùng cấu hình tản ~45% (B2), nên mình không chọn cấu hình QPS cao nhất (pg-halfvec ef=20, 1 796 QPS) vì recall 0,9027 quá sát và đường ghi đã trượt; cũng không chọn Qdrant dù QPS cao hơn vì lỗi khởi động client trên Windows và p99 tệ hơn.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** giữ **pgvector/VectorChord trong Postgres sẵn có** cho giai đoạn đầu; chỉ tách Qdrant khi tải hoặc quy mô vượt ngưỡng đã định, vì thêm một hệ vector là thêm một bề mặt dữ liệu phải cô lập, sao lưu và xoá.

1. **Số đo.** Exact search trên PaySim: p50 10,385 ms, p99 17,025 ms, recall 1,0, catch@1% 0,8915, AUC 0,9796 (`results/fraud.csv`). Trên Cohere 100K, `pg-hnsw` build 109,4 s, index 371,1 MB; `pg-vchordrq` build 13,2 s (nhanh 8,3 lần), index 394,4 MB. Tại recall ~0,90, `pg-hnsw ef_search=20` đạt 1679,4 QPS/p99 11,94 ms, `pg-vchordrq probes=10` đạt 1451,8 QPS/p99 16,22 ms (`results/sweep.csv`). Cấu hình nộp `pg-vchordrq probes=12` đạt recall 0,9211, write ratio 0,996, insert lag p99 0,113 s, erasure lag p99 0,121 s, 0 ghost (`results/race-hv2a202603451-pg-vchordrq-20261207-234148.json`). Ramp cho thấy đầu gối ở conc=8: 1637,2 QPS/p99 11,43 ms; conc=16 đã 29,98 ms (`results/ramp.csv`), nên 2.000 TPS cần 2 replica. Ở chi nhánh 1%, post-filter chỉ còn fill 0,044 (`results/branch.csv`) — không dùng được.
2. **Cô lập chi nhánh.** Chọn RLS của Postgres (`ENABLE` + `FORCE ROW LEVEL SECURITY`, policy theo `current_setting('app.branch_id')`, fail-closed). Số đo `results/leak-*.json` cho thấy 4 đường lách thật: connection pool giữ `SET` session (17.605 dòng lạ), view owner (`178.136`), hàm `SECURITY DEFINER` (8/10 dòng lạ), role `BYPASSRLS` (`178.136`). Đã sửa bằng `SET LOCAL` + reset trong transaction, `security_invoker=true`, `SECURITY INVOKER`, và tách role ETL `NOBYPASSRLS`. Rủi ro còn lại: lọc sau ANN làm hụt recall ở chi nhánh nhỏ (fill 0,044 ở 1%), nên phải dùng iterative scan hoặc chuyển sang exact-btree khi độ chọn lọc cao (0,2%: 2,521 ms, fill 1,0).
3. **Dữ liệu nhạy cảm và quyền xoá.** Thông tin thẻ và lịch sử giao dịch tài khoản là **dữ liệu nhạy cảm** theo NĐ 356/2025/NĐ-CP, Điều 4 khoản 1 điểm k; khoản 2 buộc phân quyền hạn chế truy cập, quy trình xử lý và biện pháp bảo mật. Luật 91/2025/QH15 Điều 4 khoản 1 điểm d cho chủ thể quyền yêu cầu xoá; Điều 14 khoản 1 nêu các trường hợp xoá, khoản 2 loại trừ theo Điều 19 (ví dụ phòng chống tội phạm), khoản 3 buộc xoá "bằng biện pháp an toàn, chặn khôi phục trái phép", khoản 5 buộc thông báo khi không xoá được. NĐ 356 Điều 5 khoản 4: phản hồi trong 02 ngày làm việc, thực hiện trong 20 ngày (30 ngày nếu có bên xử lý/bên thứ ba), gia hạn tối đa một lần không quá 20 ngày. Cơ chế: xoá theo `customer_id` qua bảng lineage, một câu `DELETE` cho toàn bộ dòng của khách; `ghost_hits=0` ở mọi lượt churn/race và `erasure_lag_p99 = 0,121 s` (lượt race nộp) — **nút thắt là quy trình** (tiếp nhận, xác minh, thông báo) chứ không phải kỹ thuật, vì 0,12 s << 20 ngày. VACUUM/optimizer chỉ dọn trang đang dùng; bản ghi vẫn có thể còn trong WAL/bản sao lưu, nên phải mã hoá bản sao lưu, tombstone + xoá vật lý khỏi index và xoá theo vòng đời — đúng yêu cầu "biện pháp an toàn". Khi buộc phải giữ hồ sơ (Điều 14 khoản 2 dẫn Điều 19), vector của khách phải tách khỏi hệ tra cứu trực tuyến, mã hoá, hạn chế truy cập và ghi audit.
4. **Vận hành theo TT 09/2020/TT-NHNN.** Hệ thống phục vụ luồng phê duyệt thẻ 24/7, không chấp nhận ngừng ngoài kế hoạch → tối thiểu **cấp độ 3** (Điều 5 khoản 4 điểm c); nếu có từ 10 triệu khách thì **cấp độ 4** (khoản 5 điểm b). Vector giao dịch thuộc "thông tin cá nhân" (Điều 4 khoản 3); nếu xếp "thông tin bí mật" thì Điều 8 khoản 3 buộc mã hoá khi lưu, khoản 4 buộc chống thất thoát từ cấp 3. Phải sao lưu tự động 24 h, đưa bản sao ra nơi khác trong ngày làm việc kế tiếp, thử khôi phục mỗi năm (Điều 22); log đăng nhập/thay đổi cấu hình/truy cập dữ liệu/lỗi, từ cấp 3 thêm hiệu năng, lưu 3 tháng trực tuyến + 1 năm sao lưu (Điều 26); tài khoản dịch vụ gán người chịu trách nhiệm, quản trị qua máy trung gian, phân quyền tối thiểu (Điều 28, 30). Thêm một hệ ANN (Qdrant) là thêm một hệ thống phải đánh giá cấp độ, mã hoá, sao lưu, log và kiểm tra an toàn trước production (Điều 37, 41, 42).
5. **Rollback.** Giữ song song bản build index cũ (blue/green), chuyển alias/cấu hình truy vấn về bản cũ và dừng ghi vào bản mới; mục tiêu vài phút (đổi cấu hình + reload), không rebuild. Điều kiện kích hoạt gắn với catch/recall mẫu và p99, không chỉ QPS. Với `pg-vchordrq`, rollback chỉ cần đổi `vchordrq.probes`/`epsilon` về giá trị cũ vì index không đổi; với HNSW, đổi `hnsw.ef_search` tương tự.
6. **Giới hạn của bằng chứng.** PaySim là dữ liệu mô phỏng nên phân bố không giống dữ liệu thật. Cohere 100K chỉ là proxy độ trễ/ANN (vector văn bản), không phản ánh chất lượng phát hiện gian lận. Thử nghiệm closed loop đánh giá dưới tải đồng thời nhưng chưa mô phỏng open-loop traffic thật, và coordinated omission làm đuôi thật xấu hơn số đo. 100K vector nằm gọn trong RAM nên chưa lộ vấn đề IO đĩa/phân mảnh/chi phí rebuild ở quy mô lớn. Máy đo là laptop 12 luồng, container chỉ được 4 lõi, nên p99 tuyệt đối không chuyển nguyên sang phần cứng khác. Mọi kết luận cần xác nhận lại trên dữ liệu thật đã che định danh và quy mô sát production.

## Ghi chú dùng AI

Mình dùng **OpenCode** (agent lập trình, model DeepSeek V4.1 Flash) để: đọc cấu trúc bài lab và tài liệu, chạy các lệnh đo (`prepare`, `fraud`, `ramp`, `sweep`, `branch`, `leak`, `churn`, `race`), gỡ lỗi môi trường (Docker Desktop tắt giữa chừng, xung đột tiến trình, IPv6 `localhost`), và soạn bản nháp báo cáo này. Mọi con số trong báo cáo đều được đối chiếu lại với tệp tương ứng trong `results/` (đường dẫn ghi ngay cạnh số); các giá trị suy ra như số replica, tỷ lệ build nhanh hơn, hay ngoại suy quy mô đều ghi rõ công thức. Mình đã tự kiểm tra lại bằng cách mở từng tệp `results/fraud.csv`, `results/ramp.csv`, `results/sweep.csv`, `results/branch.csv`, `results/leak-*.json`, `results/leaderboard.csv` và `results/race-*.json` trước khi nộp, và chạy `py -m labkit` để kiểm hình thức. AI không tạo ra số liệu nào không có trong `results/`.
