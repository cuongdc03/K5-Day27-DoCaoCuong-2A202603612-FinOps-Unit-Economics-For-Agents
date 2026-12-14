# Bài làm Ngày 27 · FinOps

Họ tên: Đỗ Cao Cường
Mã sinh viên: 2A202603612

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.
> Kết quả chạy: `pytest -q` → 55 passed. Deliverable: `cost_ledger.txt` (bài 1), `showback.md` (bài 2), `pareto.csv` (bài 3), `gate_results.txt` (bài 7).

## Bài 1 · Unit economics

1. Per call, B (Haiku, $0.0005) rẻ hơn A (Sonnet, $0.0100) đúng **20 lần**. Nhưng per resolved ticket, B là $0.6486 so với A là $0.1652, tức **đắt hơn ≈3.9 lần**. Term chiếm phần lớn cost của B là **human escalation**: $45.0 trong tổng $45.4 (≈99%), vì B chỉ giải quyết 70/100 ticket nên 30 ticket phải chuyển sang người. Model call của B chỉ tốn $0.20.
2. Tổng cost của A = $3.2 + 8·h (8 ticket escalate), của B = $0.4 + 30·h (30 ticket escalate); chia cho số ticket resolved: (3.2 + 8h)/92 = (0.4 + 30h)/70 ⇒ **h ≈ $0.085/ticket**. Nếu một lần escalation rẻ hơn ≈$0.085 thì B mới rẻ hơn per resolved ticket; với $1.50 thì A thắng rõ.
3. "Requests served" và "per token" chỉ đo **đầu vào** (lượng việc/lượng token), không đo **kết quả** (ticket được giải quyết). Model rẻ per token vẫn có thể thua per ticket vì retry nhiều call hơn và tỉ lệ giải quyết thấp đẩy việc sang người. Đội vận hành thấy dashboard "cost per call giảm 20×" và tưởng đã tiết kiệm trong khi cost thực tế tăng gần 4×.

## Bài 2 · Visibility & attribution

1. Trong log prod, **acme tốn nhất**: $0.1320 (40.8%), tiếp theo lawfirm $0.1160 (35.8%), startup_x $0.0487 (15.1%). Nhưng nhóm `(untagged)` là $0.0270 (8.3%) và lớn hơn khoảng cách acme − lawfirm ($0.016), nên nếu phần untagged thuộc về lawfirm thì thứ hạng đảo ngược. Kết luận chỉ chắc chắn sau khi tag đầy đủ. Theo spend, 5.8% spend prod thiếu tag bắt buộc (req-007 thiếu `user_id`, req-008 thiếu `feature`).
2. Gateway **từ chối (HTTP 400) request thiếu `user_id`, `feature` hoặc `model` ngay ở cổng** như `finops_trace_tagging.py`, kèm thông báo lỗi rõ tag nào thiếu. Để không chặn nhầm: áp luật cho env `prod` trước, cho môi trường dev/staging chỉ cảnh báo, và để SDK/middleware tự điền tag mặc định (`user_id` từ auth, `model` từ request) để client hợp lệ ít phải sửa.
3. Bắt đầu bằng **showback**: chỉ hiển thị cost cho từng tenant, chưa tính tiền. Rủi ro: showback không có hậu quả tài chính nên tenant/team dễ bỏ qua, trong khi dữ liệu tag vẫn chưa chuẩn. Chargeback ngay thì ngược lại, tag sai sẽ tính nhầm tiền và gây tranh chấp nội bộ.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, ngưỡng được chọn là **0.6**: resolution 90.5%, $0.00199/resolved so với baseline Sonnet $0.00819/resolved (98.3%). Tiết kiệm **≈75.6% cost per resolved ticket** (≈77.6% tổng cost).
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu chuyển từ 0.6 lên **1.0** (escalate toàn bộ). Mỗi ticket thất bại tốn thêm $1.5, lớn hơn rất nhiều so với cost model (cỡ $0.001–0.01), nên resolution rate quyết định cost per resolved: tăng ngưỡng giảm số ticket fail và cost tổng giảm theo, dù trả thêm cho Sonnet.
3. Cascade đắt hơn gọi thẳng Sonnet khi escalation rate cao, vì ticket escalate **trả cả hai lần call** (Haiku rồi Sonnet): ở ngưỡng 1.0 (100% escalate) $0.00860 so với $0.00819 (+5%), chính là phần cost Haiku bị lãng phí. Với human cost $1.5 thì mọi ngưỡng đều đắt hơn Sonnet-only ($0.03413), vì Haiku không bao giờ có resolution cao hơn Sonnet.
4. Cần kiểm: tập eval thật (không giả lập) và đủ lớn; confidence của Haiku có **được calibrate** không (confidence cao nhưng sai là rủi ro lớn nhất); phân bố ticket dễ/khó có ổn định theo thời gian và theo tenant không; p95 latency (cascade cộng thêm 1 call); độ chênh khi model/giá đổi; và rollout dần (canary) kèm giám sát resolution rate.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn Sonnet: **TTL 5m ≈ 20.8%**, **TTL 1h ≈ 51.3%** (Haiku: 21.7% và 52.6%). TTL 1 giờ (write 2×) chỉ đáng khi prefix được dùng lại thường xuyên trong 1 giờ nhưng khoảng cách giữa các lần gọi dài hơn 5 phút (làm cache 5m hết hạn, hit rate thấp), và hit rate với TTL 1h vượt ≈51%.
2. Khi order ID đứng đầu, mọi request có prefix khác nhau từ token đầu tiên nên **không có phần chung** để khớp cache (mô phỏng: 2 hit / 8 miss, so với 9 hit / 1 miss). Nhưng breakpoint vẫn đặt sau tools, nên mỗi request vẫn **ghi cache với write premium 1.25×** cho 8,000 token chẳng bao giờ được đọc lại. Kết quả là đắt hơn cả không cache.
3. Sau cache (hit 80%), $0.01004/request, trong đó output 500 token × $10/MTok = $0.005 ≈ **50% cost**. Đòn bẩy tiếp theo: giảm output (giới hạn độ dài, định dạng ngắn), chuyển bớt sang model rẻ hơn (cascade), hoặc Batch API (−50%) cho workload không cần realtime.
4. Đã chạy trên `llama-server` (llama.cpp build 12977, Qwen3-4B Q4_K_M, Metal, 1 slot, `cache_prompt=true`), prefix thu nhỏ còn ≈3,000 token cho nhanh. Gửi 10 request với cùng chuỗi order như `simulate_hits` (A1, B2, C3, A1, B2, D4, E5, F6, G7, H8), mỗi layout chạy trên server khởi động mới:

   | Layout | Hit (tái dùng >50% prompt) | Token tái dùng | TTFT trung vị | TTFT request miss |
   |---|---:|---:|---:|---:|
   | Prefix ổn định trước | **9/10** | 89.5% | **126 ms** | ≈8,200 ms (chỉ request đầu) |
   | Order ID lên đầu | **2/10** | 20.2% | **8,765 ms** | ≈8,300–8,950 ms |

   Hit rate khớp mô phỏng (9/1 và 2/8). Với layout tốt, request hit chỉ tính lại 18 token mới (phần order + question) nên TTFT giảm ≈65 lần. Với order ID lên đầu, server chỉ tái dùng được 7 token đầu chung ("### order") nên gần như mọi request tính lại ≈3,017 token; chỉ hai request lặp lại order cũ (A1, B2) còn hit vì khớp trọn prompt, và TTFT ở các request đó rơi về 141–216 ms. Lưu ý: trên llama.cpp không có write premium như API Anthropic, nên cái giá ở đây là **latency (và tính toán)**, không phải tiền; thí nghiệm dùng một máy, một model nên con số chỉ mang tính tương đối.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85 với embedding trigram: **8 hit, trong đó 7 là false hit, tức false-hit rate 88%**. Khách hỏi "đơn #48213 ở đâu" có thể nhận trạng thái của đơn #48291, tức lộ thông tin đơn của người khác, hoặc nhận sai trạng thái hoàn tiền / hủy đơn, gây khiếu nại và rủi ro bảo mật.
2. Ở ngưỡng 0.95 hit = 0, tức cache không còn tác dụng: false hit biến mất nhưng paraphrase đúng (0.51–0.92) cũng bị loại hết. Near-miss có điểm (0.82–0.93) ngang hoặc cao hơn paraphrase thật, nên **similarity không phân tách được hai nhóm**; tăng ngưỡng chỉ đánh đổi hit rate lấy an toàn, không giải quyết gốc rễ.
3. Entity guard (so sánh từ có chữ số) bỏ sót khác biệt **không nằm ở số**: phủ định/khẳng định ("có" vs "không", "được" vs "không được"), ngày tháng và số viết bằng chữ ("ngày mai" vs "thứ hai"), tên riêng/địa danh không chứa chữ số, số viết bằng chữ ("năm mươi" vs "năm"), và những câu phụ thuộc ngữ cảnh người dùng/hội thoại.
4. Đã đo bằng `gemini-embedding-001` trên đúng 16 cặp. Paraphrase đạt 0.93–0.996, near-miss đạt 0.86–0.95; cả hai nhóm đều cao hơn hẳn so với trigram, nhưng vẫn **chồng lấn**:

   | Ngưỡng | Hits | False hits | False-hit rate | Với entity guard |
   |---|---:|---:|---:|---|
   | 0.80 / 0.85 | 16 | 8 | 50% | 8 hit, 0 false |
   | 0.90 | 13 | 5 | 38% | 8 hit, 0 false |
   | 0.95 | 5 | 0 | 0% | 5 hit, 0 false |

   Với embedding thật, false-hit **rate** ở 0.85 giảm từ 88% xuống 50% chỉ vì paraphrase giờ cũng vượt ngưỡng (mẫu số tăng); số false hit tuyệt đối lại **tăng** từ 7 lên 8, tức cả 8 near-miss đều lọt vào cache. Vậy bẫy không nhẹ đi: nó chỉ bị che bởi con số phần trăm đẹp hơn. Muốn hết false hit phải nâng ngưỡng lên 0.95, khi đó chỉ còn 5/8 paraphrase hit. Entity guard vẫn loại sạch false hit ở mọi ngưỡng và giữ được cả 8 paraphrase ở ngưỡng 0.85. (Chú ý: mẫu chỉ có 16 cặp, nên các con số chỉ mang tính minh hoạ.)

## Bài 6 · Log sampling

1. Giảm **5.9×** (50,000 → 8,538 log; giữ 98/98 ERROR). Thấp hơn "10–100×" vì tail sampling giữ 100% trace "đáng chú ý" (có WARN ≈5%, ERROR ≈2%, chậm >10s ≈3%, cost >$1 ≈1%, tổng khoảng 10%+ số trace) và mỗi trace đó giữ đủ 10 log; ngoài ra 10% INFO của phần còn lại cũng giữ lại. Dữ liệu giả lập có tỉ lệ lỗi/chậm cao hơn thực tế, nên con số production thường cao hơn.
2. Dùng chung `bucket(trace_id)` để **giữ hoặc bỏ cả trace nhất quán**: nếu tung xu riêng cho từng log, trace bị thủng (có bước 3 nhưng thiếu bước 2), không dựng lại được luồng agent để debug. Cùng bucket đảm bảo log INFO được giữ thì log DEBUG của cùng trace (ngưỡng thấp hơn) cũng nhất quán theo thứ bậc, và kết quả ổn định giữa các lần chạy / các service.
3. Head sampling quyết định **trước khi biết kết quả** của trace, nên không biết trace sẽ chậm >10s hay tốn >$1; nó bỏ sót chính các trace outlier đắt và chậm, vốn là cái cần debug nhất (và cả trace ERROR nếu lỗi xảy ra muộn). Tail sampling quyết định sau khi trace kết thúc nên phải buffer trace trong lúc chờ.
4. Tăng tỉ lệ INFO/DEBUG theo **ngân sách có kiểm soát**: ví dụ lấy mẫu 1% đầy đủ trace bình thường (cả INFO + DEBUG) để xem pattern, hoặc bật tạm DEBUG cao hơn theo `tenant`/`feature`/`user_id` đang điều tra trong một khoảng thời gian (TTL), kèm trần ngân sách GB/ngày. Tính trước bằng `log_cost` để biết chi phí tăng thêm.

## Bài 7 · Cut-validation gate

1. **Haiku-only** rẻ nhất (−94% cost) nhưng bị loại vì eval 0.818 < 0.90 tối thiểu và giảm 0.102 so với baseline (> 0.02 cho phép). Nó rẻ vì dùng model nhỏ cho mọi ticket, nhưng chất lượng giảm quá mức SLO cho phép (khách nhận nhiều câu trả lời sai hơn).
2. Không scale về 0 hoàn toàn: giữ **1 instance ấm (min replicas = 1)** trong giờ thấp điểm, hoặc chỉ scale-to-zero ngoài giờ làm việc và **pre-warm** trước giờ cao điểm (theo lịch), cùng route request ban đêm sang API được quản lý khi instance đang cold. Cách này giữ được phần lớn khoản tiết kiệm ban ngày/đêm mà cold start không còn nằm trên đường đi của request, nên TTFT p95 có thể về dưới SLO 800 ms (cần đo lại bằng chính gate này).
3. Mục đích của việc cắt là **giảm cost**; nếu cost không giảm (thực tế +11%) thì ship chỉ thêm rủi ro và công sức vận hành mà không có lợi. Ứng viên order-ID-lên-đầu bật cache nhưng prefix không còn chung, nên vẫn trả write premium, không có read. Gate dùng `>=` để cost bằng nhau cũng fail ("không giảm" = không có tiết kiệm). Đây cũng là phản biện với ảo giác "đã bật cache nên chắc chắn rẻ hơn".
4. Gắn vào **CI của repo cấu hình router/prompt** (chạy khi PR đổi model, ngưỡng cascade, thứ tự prompt, cấu hình cache), chặn merge khi exit code là 1, và chạy lại định kỳ trên traffic thật. Quyền override: chỉ owner của SLO (engineering lead hoặc FinOps owner) cùng product owner, bằng phê duyệt có ghi lý do và thời hạn, ghi lại trong PR để audit.
