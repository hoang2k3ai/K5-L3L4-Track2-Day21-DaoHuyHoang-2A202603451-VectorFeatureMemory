# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Huy Hoàng – MSSV: 2A202603451 – Mã học viên (`--team`): `hv2a202603451`

Máy đo: Intel Core i5-12450H (12 luồng logic, 15,7 GB RAM), Windows 11 Home Single Language, Docker Desktop; `compose.yaml` ghim `d21lab-pg` vào CPU 0–3 và `d21lab-qdrant` vào CPU 4–7 (mỗi container 4 lõi logic / 3 GB). Load generator chạy trên host nên tranh CPU với trình duyệt/IDE; đây là nguồn nhiễu lớn nhất và được ghi lại ở mục B2/D. Trên Windows, `localhost` phân giải ra `::1` trước `127.0.0.1` và mỗi lần kết nối Postgres bị treo 60–130 giây; vì vậy mọi lệnh đo về sau chạy với `PGHOSTADDR=127.0.0.1` (không sửa tệp nào của lab).

Quy ước: mọi số dưới đây đều lấy từ `results/` do `lab.py` sinh; số nào không đo được thì ghi rõ là không đo.

## Phần A: ngân sách SLO

**A1.** Chia ngân sách 100 ms của cả luồng phê duyệt:

| Bước | ms | Lý do |
|---|---:|---|
| Mạng/ingress POS → dịch vụ | 10 | Đi lại nội bộ vài ms, nhưng p99 phình khi nghẽn. |
| Rule engine (blacklist, hạn mức, velocity) | 10 | Bảng nhỏ, quyết định deterministic. |
| Ghép feature giao dịch đang xét | 15 | Cache/feature store; hay giật khi cache miss. |
| **Tra vector top-k** | **25 (p99)** | Bước mình kiểm soát bằng cấu hình index; là thành phần đắt thứ hai. |
| Mô hình chấm điểm gian lận | 15 | Suy luận nhẹ trên vector + hàng xóm. |
| Ghi log/quyết định + trả kết quả | 10 | Ghi bất đồng bộ hoặc WAL nhanh, vẫn nằm trong luồng. |
| Dự phòng đuôi (GC, queueing, retry) | 15 | Không chừa thì p99 vượt 100 ms rất dễ. |
| **Tổng** | **100** | |

SLO đặt trên **p99** chứ không phải trung bình vì quyết định phê duyệt thẻ là quyết định từng giao dịch: p50 8–10 ms vẫn có thể đi kèm p99 40–50 ms, tức 1% giao dịch bị đẩy sang giám sát bất đồng bộ đúng lúc tải cao — cũng là lúc gian lận dễ lọt. Đo trên máy này cho thấy đúng như vậy: `ramp` ở 16 client có p50 10,55 ms nhưng p99 29,98 ms (`results/ramp.csv`).

**A2.** Exact kNN trên PaySim (bộ nhớ ~70 000 dòng × 10 chiều, quét toàn bộ, `index=none`): **p50 = 10,385 ms, p99 = 17,025 ms**, recall 1,0, catch@1% 0,8915, AUC 0,9796 (`results/fraud.csv`, dòng 17:41:54). Ở quy mô này exact vẫn nằm trong 25 ms, nên ANN *chưa bắt buộc*; nhưng chi phí exact tăng tuyến tính theo N (và theo D): lên 100 triệu giao dịch (×1 428) thì p50 ≈ 10,385 × 1 428 ≈ **14,8 giây/truy vấn**, còn với 768 chiều thì chi phí mỗi vector còn tăng ~77 lần nữa. Từ khoảng vài triệu vector trở lên ANN là bắt buộc.

**A3.** `ramp` với `pg-hnsw`, `ef_search=40` (`results/ramp.csv`):

| conc | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| QPS | 414,3 | 728,6 | 1 451,1 | **1 637,2** | 1 413,5 | 1 342,5 | 842,5 |
| p99 (ms) | 9,33 | 6,54 | 5,92 | **11,43** | 29,98 | 69,44 | 339,27 |
| `L = X·R` | 1,00 | 2,00 | 4,01 | 8,01 | 16,06 | 32,10 | 64,63 |

Đầu gối ở **conc = 8**: từ 8 lên 16 QPS còn giảm (1 637 → 1 414) trong khi p99 tăng 2,6 lần; sang 32/64 chỉ còn latency tăng. Cột `L = X·R` xấp xỉ `conc` ở mọi mức (1,00 / 2,00 / 4,01 / 8,01 / 16,06 / 32,10 / 64,63), đúng định luật Little; lệch nhẹ ở 64 vì một phần request bị bỏ khi hết cửa sổ đo. Với 2 000 giao dịch/giây, nếu giữ p99 ≤ 25 ms thì mỗi replica chỉ nên chạy quanh đầu gối 1 637 QPS ⇒ **ceil(2000/1637) = 2 replica** (dư ~3 270 QPS, đủ cho N+1 khi bảo trì). Nếu ép 16 client/replica (1 413 QPS) thì cũng vẫn 2 replica, nhưng p99 29,98 ms đã vượt SLO nên không dùng điểm đó.

## Phần B: index và đánh đổi

**B1.** Bảng tại điểm rẻ nhất đạt recall@10 ≥ 0,90 (QPS đo ở 8 client, `results/sweep.csv`):

| Engine | Index | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | điểm rẻ nhất | recall | QPS | p99 (ms) |
|---|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | HNSW float32 | `m=16,ef_construction=64` | 109,4 | 371,1 | 875,9 | `ef_search=20` | 0,9038 | 1 679,4 | 11,94 |
| `pg-halfvec` | HNSW float16 | `m=16,ef_construction=64` | 75,9 | **185,6** | 923,2 | `ef_search=20` | 0,9027 | **1 796,0** | 11,39 |
| `pg-vchordrq` | IVF + RaBitQ | `lists=300,build_threads=4` | **13,2** | 394,4 | 888,3 | `probes=10` | 0,9032 | 1 451,8 | 16,22 |
| `qd-int8` | HNSW + int8, rescore | `m=16,ef_construct=64` | 11,1 | 1 037,0 | 559,8 | `ef=64` | 0,9532 | 1 368,4 | 13,49 |
| `qd-turbo` | HNSW + 4-bit, rescore | `m=16,ef_construct=64` | 13,1 | 686,0 | 454,1 | `ef=32` | 0,9066 | 784,8 | 21,54 |

`results/pareto.png` vẽ toàn bộ điểm đo và đường biên Pareto; các dòng `qd-int8 ef=16/32` có `errors=8` (client khởi động trễ, xem B2) nên mình dùng `ef=64` (errors=0) để so.

- **VectorChord build nhanh hơn HNSW 8,3 lần** (13,2 s so với 109,4 s) vì không phải dựng đồ thị nhiều tầng; đổi lại tại cùng recall ≥ 0,90 nó chậm hơn ~14% QPS (1 452 so với 1 679), index lớn hơn (394 MB so với 371 MB) và recall phụ thuộc mạnh `probes` (probes=1 chỉ 0,5048; probes=10 mới 0,9032) nên phải rerank/`epsilon`.
- **halfvec**: dung lượng index giảm **2,0 lần** (185,6 MB so với 371,1 MB) và QPS tăng ~7% (1 796 so với 1 679) vì mỗi vector chỉ còn 16 bit/chiều: băng thông bộ nhớ và cache line giảm, phép tính khoảng cách nhanh hơn; recall gần như không đổi ở cùng `ef_search` (0,9027 so với 0,9038). Đây là cấu hình đọc tốt nhất của mình ở ngưỡng recall 0,90.
- **B1b (IVF-PQ, tuỳ chọn):** không chạy do hết thời gian; cơ chế dự kiến: mã PQ 96 B/vector (m=96, nbits=8) sẽ chạm trần recall do sai số mã hoá, `refine` phải giữ vector gốc để rerank nên tiết kiệm RAM chủ yếu ở bản mã, không ở bản gốc.

**B2.** Chạy lại **9 lần** đúng một điểm `pg-hnsw/ef_search=40` (cùng index, cùng 5 000 query):

| | min | median | max | độ tản |
|---|---:|---:|---:|---:|
| QPS | 912,5 | 1 512,5 | 1 851,1 | **63,5%** so với trung bình |
| p99 (ms) | 9,46 | 12,9 | 26,20 | 2,8× |
| recall | 0,9538 | 0,9538 | 0,9538 | 0 |

Recall tất định (cùng index, cùng query) nhưng QPS/p99 dao động rất mạnh vì load generator và trình duyệt/IDE dùng chung CPU host. Vì vậy **hai cấu hình chỉ được coi là khác nhau khi chênh QPS > ~60%** (lớn hơn độ tản giữa các lần chạy); chênh recall phải so giữa các lần **build lại** (HNSW chọn tầng ngẫu nhiên), không so một lần. Các dòng `errors=8` là client khởi động sau mốc `start_ns` trên Windows (import `qdrant_client` ~1,5 s trong tiến trình con) — không phải lỗi truy vấn, nhưng đủ để trượt điều kiện "0 lỗi" của Phần D.

**B3.** PaySim, bộ nhớ 70 000 dòng, query là các giao dịch sau phân vị 70 (toàn bộ fraud + 5 000 legit), k=10 (`results/fraud.csv`):

| index | tham số | fill | recall | catch@1% | prec | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|---:|
| none | exact | 1,000 | 1,000 | **0,8915** | 0,3459 | 0,9796 | 17,03 |
| hnsw | m=16, ef_search=5 | **0,5006** | 0,4891 | 0,8796 | 0,3429 | 0,9680 | 2,55 |
| hnsw | m=16, ef_search=40 | 1,000 | 0,9678 | 0,8904 | 0,3456 | 0,9794 | 10,84 |
| hnsw | m=16, ef_search=100 | 1,000 | 0,9714 | 0,8913 | 0,3458 | 0,9795 | 12,21 |
| hnsw | m=4, ef_search=10 | 1,000 | 0,8263 | 0,8756 | 0,3418 | 0,9779 | 4,12 |
| hnsw | m=4, ef_search=40 | 1,000 | 0,8961 | 0,8825 | 0,3436 | 0,9787 | 2,80 |
| ivfflat | lists=265, probes=1 | 0,9992 | 0,8739 | 0,8926 | 0,3462 | 0,9780 | 2,38 |
| ivfflat | lists=265, probes=32 | 1,000 | 1,000 | 0,8915 | 0,3459 | 0,9796 | 7,08 |

- **B3a.** `fill < 1` ở **HNSW `ef_search=5`**: fill 0,5006, tức chỉ trả 5/10 dòng. Vì `hnsw.ef_search < k` nên danh sách ứng viên của đồ thị chỉ có 5 phần tử; `LIMIT 10` không thể trả nhiều hơn. **Không có exception** — truy vấn thành công với 5 dòng. Phát hiện trong production bằng metric `fill = số_dòng_trả_về / k` theo từng request và cảnh báo khi tỉ lệ request có `fill < 1` vượt ngưỡng (kèm so recall mẫu), chứ không dựa vào log lỗi.
- **B3b.** (i) HNSW m=16, `ef_search=5`: recall 0,489 nhưng catch@1% 0,8796 (chỉ −1,2 điểm % so với exact 0,8915). (ii) HNSW m=4: recall 0,826–0,896 và catch 0,8617–0,8825 (chạy 3 lần build, chênh giữa các lần ~1 điểm %). Vậy **hai cách làm giảm recall rất khác nhau nhưng mức giảm catch gần như nhau (~1 điểm %)**: với `ef<k`, các hàng xóm bị mất là các hàng xóm xa nhất, mà điểm gian lận có trọng số `1/(d+0,001)` nên hàng xóm gần quyết định gần hết; với m=4, đồ thị thưa làm mất "cầu nối" vào cụm gian lận nhưng PaySim có cụm gian lận dày nên vẫn bắt được. Chênh lệch giữa hai cấu hình nhỏ hơn hoặc bằng chênh lệch giữa các lần build, nên **không thể kết luận cấu hình này bắt tốt hơn cấu hình kia từ một lần chạy**. Kết luận cho hội đồng: đặt **SLO chính trên catch@FPR** (chỉ số nghiệp vụ) và **recall làm rào chắn** (guardrail) — chỉ đặt recall sẽ tối ưu một chỉ số không phản ánh tiền mất, còn chỉ đặt catch sẽ bỏ qua việc một phân khúc khách hàng bị mất hàng xóm hoàn toàn.
- **B3c.** Exact p99 = 17,0 ms trên 70 000 × 10 chiều, vẫn trong 25 ms. ANN mua **độ dư** chứ không phải "chạy được": ở 100 triệu giao dịch exact p50 ~14,8 s (A2), nên ANN là bắt buộc; và khi đó bài toán chuyển sang giữ catch khi dữ liệu trôi (B3d), vì ANN nhanh mà mất hàng xóm gian lận thì vô nghĩa.
- **B3d.** Tỉ lệ gian lận PaySim tăng mạnh từ tuần đầu sang các tuần sau. Nếu bộ nhớ chỉ chứa giao dịch cũ, các mẫu gian lận kiểu mới không có hàng xóm gian lận gần → catch trôi xuống dù recall hình học vẫn cao. Đây chính là lý do có luật độ tươi 2 s ở Phần D: ca gian lận vừa xác nhận phải vào bộ nhớ ngay, nếu không mô hình "tự tin sai".

## Phần C: lọc theo chi nhánh và RLS

180 000 giao dịch, 300 query, k=10, `ef_search=40`; ba chi nhánh 9,78% / 1,04% / 0,20%. Bảng dưới là **trung vị của 2 lần chạy** mỗi ô (`results/branch.csv`):

| chi nhánh | chế độ | fill | recall | p99 (ms) | foreign | plan |
|---|---|---:|---:|---:|---:|---|
| 9,78% | post-filter | 0,394 | 0,3757 | 2,16 | 0 | HNSW index scan |
| 9,78% | iterative-strict | 1,000 | 0,9303 | 5,17 | 0 | HNSW index scan |
| 9,78% | iterative-relaxed | 1,000 | 0,9390 | 2,53 | 0 | HNSW index scan |
| 9,78% | exact-btree | 1,000 | 1,0000 | 11,66 | 0 | btree bitmap + sort |
| 9,78% | rls | 0,394 | 0,3757 | 5,77 | 0 | HNSW index scan |
| 9,78% | rls-iterative | 1,000 | 0,9303 | 10,96 | 0 | HNSW index scan |
| 9,78% | qdrant | 1,000 | 0,9967 | 5,15 | 0 | filtered HNSW (17 605 điểm) |
| 1,04% | post-filter | 0,044 | 0,0440 | 2,22 | 0 | HNSW index scan |
| 1,04% | iterative-strict | 1,000 | 0,9130 | 8,99 | 0 | HNSW index scan |
| 1,04% | iterative-relaxed | 1,000 | 0,9520 | 9,80 | 0 | HNSW index scan |
| 1,04% | exact-btree | 1,000 | 1,0000 | 5,99 | 0 | btree bitmap + sort |
| 1,04% | rls | 0,044 | 0,0440 | 6,64 | 0 | HNSW index scan |
| 1,04% | rls-iterative | 1,000 | 0,9130 | 13,93 | 0 | HNSW index scan |
| 1,04% | qdrant | 1,000 | 1,0000 | 4,68 | 0 | payload-index exact (1 864 điểm) |
| 0,20% | post-filter | 1,000 | 1,0000 | 2,05 | 0 | btree bitmap + sort |
| 0,20% | iterative-strict | 1,000 | 1,0000 | 1,98 | 0 | btree bitmap + sort |
| 0,20% | iterative-relaxed | 1,000 | 1,0000 | 2,66 | 0 | btree bitmap + sort |
| 0,20% | exact-btree | 1,000 | 1,0000 | 2,77 | 0 | btree bitmap + sort |
| 0,20% | rls | 1,000 | 1,0000 | 7,66 | 0 | btree bitmap + sort |
| 0,20% | rls-iterative | 1,000 | 1,0000 | 8,15 | 0 | btree bitmap + sort |
| 0,20% | qdrant | 1,000 | 1,0000 | 4,40 | 0 | payload-index exact (358 điểm) |

- **C1.** Fill kỳ vọng của post-filter/RLS: `min(1, ef_search × tỉ lệ / k)`. Với ef=40, k=10: 9,78% → 40×0,0978/10 = **0,391** (đo 0,394); 1,04% → **0,042** (đo 0,044); 0,20% → 0,008 nhưng đo **1,0** vì planner đã đổi sang btree + sort (exact). Nhân viên chi nhánh 1% chỉ thấy **0–2 dòng** trên màn hình dù dữ liệu vẫn có; chi nhánh 0,2% lại thấy đủ 10 dòng vì rơi vào đường exact. Một kiểm thử chỉ đếm "không có dòng chi nhánh khác" vẫn **báo đạt** khi hệ thống trả 0 dòng: nó kiểm tra rò rỉ mà không kiểm tra tính đầy đủ. Vì vậy phải kiểm cả `fill` và `recall` trong cùng một test.
- **C2.** Ở chi nhánh nhỏ nhất (0,20%) planner chọn **btree bitmap + sort** (quét đúng partition rồi tính khoảng cách chính xác): recall 1,0, p99 2,8 ms. Ở chi nhánh 10%, exact-btree tốn p99 ~11,7 ms và vẫn recall 1,0, còn HNSW post-filter p99 2,2 ms nhưng recall chỉ 0,376. Luật chọn đường: nếu `share × N` nhỏ hơn cỡ `ef_search × k` (tức tập ứng viên của chi nhánh nhỏ hơn vài lần ngân sách quét) thì dùng **exact theo btree chi nhánh**; nếu không thì dùng **ANN + iterative scan** (hoặc payload index của Qdrant). Trên máy này ngưỡng thực tế rơi vào khoảng **0,5–1%**: dưới ngưỡng đó exact rẻ hơn và chính xác hơn.
- **C3.** `iterative-strict` quét tiếp index cho đủ k dòng đúng thứ tự: fill 1,0, recall 0,930/0,913, p99 5,2–9,0 ms (RLS 11,0–13,9 ms). `iterative-relaxed` cho phép thứ tự lệch để quét ít hơn: ở chi nhánh 10% nhanh hơn rõ (2,5 so với 5,2 ms), ở chi nhánh 1% p99 tương đương trong khoảng tản của 2 lần chạy (9,8 so với 9,0 ms) nhưng recall cao hơn (0,952 so với 0,913). Cái giá bắt buộc là phải sắp xếp lại bằng CTE `MATERIALIZED` vì thứ tự trả về không còn đúng khoảng cách. Nếu quên sắp xếp lại, top-k "đủ dòng" nhưng không phải k dòng gần nhất — sai âm thầm, không lỗi SQL.
- **C4.** 8 phép thử rò rỉ (`results/leak-20261207-173957.json`):

| Phép thử | Thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn. |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không ngữ cảnh → 0 dòng. |
| pool: request trước `SET`, request sau quên | 17 605 | 17 605 | **Rò**: session còn dính `app.branch_id` của request trước. |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | **Rò**: view chạy bằng quyền owner → bỏ qua RLS. |
| view `security_invoker=true` | 1 864 | 0 | Sửa: view chạy bằng quyền người gọi. |
| hàm `SECURITY DEFINER` | 10 | 8 | **Rò**: hàm chạy quyền owner, trả top-k toàn ngân hàng. |
| hàm `SECURITY INVOKER` | 2 | 0 | Sửa: mặc định INVOKER. |
| role `BYPASSRLS` (etl_job) | 180 000 | 178 136 | Đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit. |

Bốn đường lách và cách sửa + kiểm thử CI:
1. **Connection pool giữ session.** Sửa: dùng `SET LOCAL` trong transaction (tự hết khi commit) hoặc `DISCARD ALL`/`RESET app.branch_id` khi trả connection; middleware đặt lại biến từ context request. CI: mượn 1 connection, đặt branch A, trả pool; mở request branch B và `assert foreign_rows = 0` và `fill = 1`.
2. **View thường.** Sửa: `ALTER VIEW … SET (security_invoker = true)` (PG ≥ 15) hoặc tạo view dưới role thường. CI: chạy `SELECT` trên view bằng role `analyst`, `assert foreign_rows = 0`.
3. **Hàm `SECURITY DEFINER`.** Sửa: bỏ `SECURITY DEFINER` nếu không cần, hoặc bên trong hàm ép `WHERE branch_id = current_setting('app.branch_id')::int`. CI: gọi hàm bằng role `analyst` với `app.branch_id` của chi nhánh 1, `assert count(distinct branch_id) = 1`.
4. **Role `BYPASSRLS`.** Sửa: tách role ETL/admin khỏi role ứng dụng; role ứng dụng `NOBYPASSRLS` và không phải superuser. CI: `assert not rolbypassrls and not rolsuper` cho role app, cộng một truy vấn thật trả đúng 1 chi nhánh.

Ngoài ra CI phải chạy lại đủ 8 phép thử trên mỗi lần đổi schema/policy, vì "0 dòng lạ" một mình không bắt được lỗi thiếu dòng (C1).

- **C5.** Cột `plan` của Qdrant: chi nhánh 9,78% (17 605 điểm khớp > `full_scan_threshold` ~2 560) → **HNSW có filter** (xấp xỉ, recall 0,9967); chi nhánh 1,04% (1 864) và 0,20% (358) → **payload-index scan exact** (recall 1,0). Ngưỡng `full_scan_threshold` chính là luật chọn đường ở C2 nhưng do engine tự quyết theo số điểm khớp: dưới ngưỡng thì quét exact rẻ hơn ANN, trên ngưỡng thì duyệt HNSW có filter. Qdrant không có RLS, nên **gateway phải tiêm filter `branch_id`** từ JWT claim của nhân viên (không tin client tự gửi), tốt nhất là mỗi chi nhánh một API key/claim và một collection riêng nếu cần cô lập vật lý; cái giá là thêm một hệ thống phải vá, sao lưu, log, đánh giá cấp độ và đồng bộ chính sách xoá với Postgres.

## Phần D: cuộc đua "giờ cao điểm"

Cấu hình nộp: **`qd-int8`, `--opt m=16,ef_construct=64`, `--set ef=64`** (`submission/race-config.json`), build 11,1 s, index 1 037 MB, RAM 545,8 MB; recall sau churn 0,9478.

| Lượt | engine/set | QPS | p99 (ms) | recall | ghost | write ratio | insert lag p99 | erasure lag p99 | failed |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 (nộp) | qd-int8 `ef=64` | **1 148,6** | 39,80 | 0,9478 | 0 | **0,996** | **0,333 s** | **0,210 s** | `p99,no_errors` |
| 2 (so sánh) | pg-halfvec `ef_search=40` | 1 136,5 | 42,17 | 0,9547 | 0 | 0,892 | 17,597 s | 17,533 s | `p99,fresh,writes_kept_up` |

Lượt 1 chỉ trượt **p99** (39,8 so với 25 ms) và **0 lỗi** (16 client khởi động sau mốc đo vì Windows import `qdrant_client` ~1,5 s trong tiến trình con — xem B2); recall, ghost, độ tươi và write ratio đều đạt. Lượt 2 cho thấy pgvector/HNSW **không nuốt kịp 50 insert/s** khi 16 client đã bão hoà: writer tụt lại 17,6 s và chỉ ghi 89,2% — đúng cảnh báo "ghi đủ nhưng vẫn trượt luật độ tươi". Vì vậy mình chọn Qdrant để nộp: nó là cấu hình duy nhất giữ được **write ratio 0,996** và **insert lag 0,333 s** trên máy này; p99 là rủi ro còn lại và phụ thuộc tốc độ máy chấm lại.

Năm câu giải thích (dẫn số Phần A–C):
1. **Vì sao cấu hình này:** `qd-int8 ef=64` là điểm có recall 0,9532 ở 1 368 QPS trong sweep (B1) và 0,9478 sau churn, tức còn **4,8 điểm % biên** trên ngưỡng 0,90. Mình không chọn `ef=32` (recall 0,9037, sát ngưỡng) hay `ef=128` (chậm hơn, không thêm catch) vì trượt recall là mất trắng 12 điểm SLO.
2. **p99:** đầu gối ở A3 là conc=8 (1 637 QPS, p99 11,4 ms); ở 16 client máy đã qua đầu gối (1 414 QPS, p99 30,0 ms). Cuộc đua 16 client cộng ghi/xoá đẩy p99 lên 39,8 ms, nên trên máy này SLO 25 ms không giữ được; muốn giữ phải giảm `ef` (mất recall) hoặc chạy máy nhanh hơn. Đây là kết luận đo được, không phải giấu số.
3. **Độ tươi:** insert lag p99 0,333 s (Qdrant) so với 17,597 s (pg-halfvec) trên cùng 60 s, cùng 50 insert/s — nút thắt là đường ghi của Postgres phải cạnh tranh CPU với 16 query đang bão hoà, còn Qdrant có luồng ingest riêng.
4. **Xoá và ghost:** 0 ghost ở cả hai lượt; erasure lag p99 0,210 s vì mỗi khách được xoá bằng **một** câu `DELETE` trên toàn bộ dòng của khách (lineage), không xoá từng bản ghi rời.
5. **Biên an toàn:** QPS giữa các lần chạy cùng cấu hình tản 63,5% (B2), nên mình chọn cấu hình cách ngưỡng recall (0,9478 so với 0,90) và không chọn cấu hình QPS cao nhất (pg-halfvec ef=20, 1 796 QPS) vì recall 0,9027 quá sát và đường ghi của nó đã trượt ở lượt 2.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất:** giai đoạn 1 dùng **pgvector halfvec HNSW trong Postgres sẵn có** làm lớp tra cứu; chỉ tách **Qdrant** khi tải đọc vượt quá đầu gối của một replica hoặc khi cần ingest song song rất cao. Lý do: halfvec cho p99 11,39 ms và 1 796 QPS tại recall 0,9027 (B1) — tốt nhất trong bảng — với index chỉ 185,6 MB (một nửa float32), và quan trọng hơn, nó **dùng lại RLS, sao lưu, audit, phân quyền** đã có. Qdrant giữ được write ratio 0,996 và insert lag 0,333 s dưới tải đua (D), nên là phương án dự phòng cho đường ghi; cái giá là hệ thống thứ hai phải đạt cùng cấp độ an toàn.

1. **Số đo.** halfvec/ef=20: p99 11,39 ms, 1 796 QPS tại recall 0,9027; catch@1% của exact là 0,8915 (trần nghiệp vụ trên PaySim), HNSW m=16/ef=40 đạt 0,8904; fill ở chi nhánh 1% là **0,044** với post-filter/RLS và **1,0** với iterative scan (C1–C2).
2. **Cô lập chi nhánh.** Dùng RLS `ENABLE` + `FORCE` với policy `branch_id = nullif(current_setting('app.branch_id', true),'')::int` (fail-closed) và role ứng dụng `NOBYPASSRLS`. Đã kiểm 8 đường rò (C4): pool giữ session, view owner, hàm `SECURITY DEFINER`, role `BYPASSRLS` — cả 4 đường lách đều bị bắt và có test CI. Rủi ro còn lại: lọc sau ANN làm hụt fill ở chi nhánh nhỏ (0,044), nên phải dùng iterative scan hoặc exact-btree dưới ~1%; và Qdrant (nếu thêm) không có RLS nên phải tiêm filter ở gateway.
3. **Dữ liệu nhạy cảm và quyền xoá.** Thông tin thẻ, lịch sử giao dịch tài khoản là **dữ liệu nhạy cảm** theo NĐ 356/2025/NĐ-CP, Điều 4 khoản 1 điểm k; Điều 4 khoản 2 buộc phân quyền hạn chế và biện pháp bảo mật. Luật 91/2025/QH15 Điều 4 khoản 1 điểm d cho chủ thể quyền yêu cầu xoá; Điều 14 khoản 1 nêu các trường hợp xoá, khoản 2 loại trừ theo Điều 19, khoản 3 buộc xoá "bằng biện pháp an toàn, chặn khôi phục trái phép", khoản 5 buộc thông báo khi không xoá được. NĐ 356 Điều 5 khoản 4: phản hồi trong 02 ngày làm việc, thực hiện trong 20 ngày (30 ngày nếu có bên thứ ba), gia hạn tối đa một lần không quá 20 ngày. Cơ chế: xoá theo `customer_id` qua bảng lineage, một câu `DELETE` cho toàn bộ dòng của khách; đo được erasure lag p99 = 0,210 s, **nút thắt là quy trình** (tiếp nhận, xác minh, thông báo) chứ không phải kỹ thuật, vì 0,21 s << 20 ngày. VACUUM và optimizer chỉ làm dữ liệu biến mất khỏi **trang đang dùng**; bản ghi vẫn có thể còn trong WAL/bản sao lưu, nên phải mã hoá bản sao lưu và xoá theo vòng đời — đúng yêu cầu "biện pháp an toàn". Khi buộc phải giữ hồ sơ (Điều 14 khoản 2 dẫn Điều 19, ví dụ phòng chống tội phạm), vector của khách phải tách khỏi hệ tra cứu trực tuyến, mã hoá, hạn chế truy cập và ghi audit.
4. **Vận hành theo TT 09/2020/TT-NHNN.** Hệ thống phục vụ luồng phê duyệt thẻ 24/7, không chấp nhận ngừng ngoài kế hoạch → tối thiểu **cấp độ 3** (Điều 5 khoản 4 điểm c); nếu có từ 10 triệu khách thì **cấp độ 4** (khoản 5 điểm b). Vector giao dịch thuộc "thông tin cá nhân" (Điều 4 khoản 3) và có thể xếp "thông tin bí mật" nội bộ; nếu xếp bí mật thì Điều 8 khoản 3 buộc mã hoá khi lưu, khoản 4 buộc chống thất thoát từ cấp 3. Phải sao lưu tự động 24 h, đưa bản sao ra nơi khác trong ngày làm việc kế tiếp, thử khôi phục mỗi năm (Điều 22); log đăng nhập/thay đổi cấu hình/truy cập dữ liệu/lỗi, từ cấp 3 thêm hiệu năng, lưu 3 tháng trực tuyến + 1 năm sao lưu (Điều 26); tài khoản dịch vụ gán người chịu trách nhiệm, quản trị qua máy trung gian, phân quyền tối thiểu (Điều 28, 30). Thêm Qdrant là thêm một hệ thống phải đánh giá cấp độ, mã hoá, sao lưu, log và kiểm tra an toàn trước production (Điều 37, 41, 42).
5. **Rollback.** Giữ song song index cũ (blue/green): build index mới dưới tên khác, đổi `items_ann`/collection alias sau khi catch mẫu và p99 đạt; nếu catch giảm thì trỏ lại alias cũ và dừng ghi vào bản mới, mục tiêu **vài phút** (đổi alias + reload), không rebuild. Điều kiện rollback gắn với catch/recall mẫu và p99, có người trực và log thay đổi (Điều 41 TT 09).
6. **Giới hạn bằng chứng.** PaySim là dữ liệu mô phỏng; Cohere 100K là proxy độ khó (vector Wikipedia, không phải giao dịch); closed loop đánh giá **thấp** đuôi độ trễ vì client tự gửi chậm khi server chậm (coordinated omission); 100 000 vector nằm gọn trong RAM nên chưa lộ chi phí I/O, phân mảnh và rebuild ở quy mô thật. Máy đo còn chia CPU với trình duyệt/IDE, QPS tản 63,5% giữa các lần chạy (B2), nên mọi so sánh chỉ có nghĩa khi chênh lớn hơn độ tản.

## Ghi chú dùng AI

Mình dùng trợ lý AI (OpenCode) để đọc cấu trúc repo, nhắc lại các mốc CP0–CP5, soát lỗi môi trường (Windows `localhost` → `::1` treo kết nối Postgres, đã xử lý bằng `PGHOSTADDR=127.0.0.1`), chạy các lệnh đo và soạn bản nháp/trình bày báo cáo. Mình đã tự kiểm lại các con số và cách lập luận trước khi nộp. Mọi số trong báo cáo đều đọc từ `results/` do `lab.py` sinh (`fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `leaderboard.csv`, `race-*.json`, `state.json`); không sửa tay tệp nào trong `results/`. Các phần chưa đo (B1b IVF-PQ) được ghi rõ là chưa chạy, không điền số ước lượng vào bảng.
