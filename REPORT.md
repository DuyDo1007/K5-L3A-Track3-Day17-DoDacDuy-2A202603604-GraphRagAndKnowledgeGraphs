# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Đỗ Đắc Duy · **MSSV:** 2A202603604 · **Provider / model:** `LLM_PROVIDER=deepseek`, `MODEL_STRONG=deepseek-ai/deepseek-v4.1-flash-1017`, `MODEL_FAST=zai-org/glm-5.3-flash`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
Vì các hệ thống đều gọi chung hàm chat(), chung client, chung MODEL_STRONG (ở bước trả lời) và chung cả max_tokens, chỉ khác mỗi phần context đưa vào, kể cả cache hit cũng giữ nguyên latency gốc nên đo input/output token với latency đều công bằng. Mỗi thread giữ bộ đếm riêng bằng threading.local() (usage()), khi chạy song song qua imap() / pmap() thì mỗi worker reset rồi _merge() vào Usage của thread gọi.
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
Các trường metadata trong header của mỗi trang data/raw là url, title, section, prev, next, links, symbols (khi nạp qua load_pages() có thêm slug và markdown). Phần prev/next dùng để tạo cạnh NEXT trong lớp deterministic của knowledge graph (Part 5); links dùng cho agent đi từ trang này sang trang tiếp qua follow_links (Part 3) và cạnh LINKS_TO (Part 5); còn symbols dùng để thống kê top symbol (Part 1), tạo node sym:/obj: + cạnh MENTIONS/MEMBER_OF (Part 5) và khớp nhãn làm seeds() cho GraphRAG (Part 6).
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?
Đó là: single_hop, multi_hop, cross_component, aggregation, conflict, unanswerable. Em đoán là khả năng cao flat RAG sẽ thua ở multi_hop, conflict và có thể cả aggregation.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng** | **110** |

Trang dài nhất / ngắn nhất: graph-nexus-timeline-js-api (41,246 ký tự, 6,357 từ) / examples-teammessages (105 ký tự, 19 từ) · Số cặp gần trùng: 16 (ví dụ graph-nexus-timeline-react-accessibility -> graph-nexus-timeline-js-accessibility) · Top symbol: Chart.load (12 trang), Chart.layout (10), Chart.foreground (8), Chart.setProperties / Chart.expand / Chart.merge / Chart.options / Graph.neighbours (6).

Nhận xét: Nhiều trang bị trùng lặp nhau nên dễ chiếm hết slot top-k khi retrieve chunk, lại có trang xung đột thông tin với nhau (như phần PDF export). Độ dài file cũng chênh lệch quá lớn, từ 105 ký tự (examples-teammessages) đến 41,246 ký tự / 6,357 từ (graph-nexus-timeline-js-api), thêm nữa thông tin một API bị rải ra nhiều trang nên cắt chunk cố định rất dễ mất ngữ cảnh.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| q01 | graph-nexus-integrations-webgl | 1/1 | 1/1 |
| q04 | graph-nexus-basics-combos, graph-nexus-basics-layout-basics | 2/2 | 2/2 |
| q09 | graph-nexus-basics-combos, graph-nexus-basics-map-mode | 1/2 | 1/2 |
| q10 | graph-nexus-basics-map-mode, graph-nexus-features-3d-view | 1/2 | 1/2 |
| q11 | graph-nexus-about-security, graph-nexus-features-pdf-export, graph-nexus-integrations-third-party-libraries | 2/3 | 3/3 |
| q18 | graph-nexus-about-deprecation-process, graph-nexus-installing-upgrading | 1/2 | 1/2 |
| q23 | graph-nexus-about-performance, graph-nexus-basics-combos, graph-nexus-basics-layout-basics | 3/3 | 3/3 |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?
Breadcrumb giúp BM25 tìm từ khóa chính xác hơn kể cả khi chunk bị cắt bé và toàn dùng đại từ, vì vẫn còn tên trang và tên mục đi kèm. Còn tách camelCase và dotted.names giúp khớp cả câu hỏi ngôn ngữ tự nhiên lẫn tên hàm API nên dễ trúng hơn.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| q01 (dừng ngay bước 1) | 1 | answer() | sufficient=True ngay bước 1 |
| q25 (phải follow_links) | 4 | search(Svelte installation) -> follow_links(graph-nexus) -> open_page(graph-nexus-installing-using-graph-nexus-with-plain-javascript) -> answer() | sufficient=True ở bước 4 |
| q24 (unanswerable) | 3 | search(...) -> search(...) -> search(...) | Bị kẹt (hành động lặp không thêm bằng chứng mới), sufficient=False |

Số liệu đo được so với flat:
- q01: agentic 2 calls (913 in / 444 out, $0.00044) vs flat 1 call (585 in / 189 out, $0.00024).
- q24: agentic 4 calls (4,547 in / 181 out, $0.00135) vs flat 1 call (951 in / 17 out, $0.00027).
- q25: agentic 5 calls (11,155 in / 414 out, $0.00330) vs flat 1 call (846 in / 24 out, $0.00025).
- Trung bình toàn 25 câu: agentic 2.2 calls (1,999 in / 257 out, $0.0007/q) vs flat 1.0 call (1,048 in / 196 out, $0.0004/q). Số call của agentic tăng hơn gấp đôi so với flat: câu dễ thì chỉ tốn thêm 1 bước judge là trả lời luôn, còn câu khó hoặc unanswerable thì phải tốn nhiều step hơn để tìm thêm hoặc chốt là thiếu bằng chứng.

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn từ `data/wiki/_lint.md`):
  > CONFLICT: the PDF writer is built into Nexus and needs no extra dependency, import or script tag [graph-nexus-features-pdf-export] vs PDF export in Nexus uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries]; upgrading notes further state that legacy UMD installations using PDF export must replace pdfkit.standalone.cjs and svg-to-pdfkit.cjs [graph-nexus-installing-upgrading].
  - Kết quả kiểm tra trên trang gốc (data/raw/): Đúng sự thật.
- Chi phí index wiki (out/index_costs.json): 132 lời gọi (110 enrich + 22 compile), 214,681 token vào / 218,001 token ra (1862.8s, $0.1517).

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Node (1,205): Feature (274), Symbol (266), Option (165), Page (110), Value (107), Component (90), Method (69), Event (44), Library (42), Mode (16), Section (11), Object (11) | 1,205 | deterministic + llm |
| MENTIONS (434), LINKS_TO (347), MEMBER_OF (256), IN_SECTION (110), NEXT (95) | 1,242 | deterministic |
| CONFIGURED_BY (258), REQUIRES (230), PART_OF (220), DEFAULT_IS (92), IGNORES (54), ALTERNATIVE_TO (40), INCOMPATIBLE_WITH (34), REPLACED_BY (21) | 949 | llm |
| MENTIONED_IN (1,361), RELATED (834) | 2,195 | derived |

- Tỉ lệ triple bị loại (out/triple_audit/ qua 110 trang gốc, tổng 949 triple): sai shape 0% (0), sai ontology 0% (0), sai evidence 0% (0), chấp nhận 949/949 (100%).
- 3 triple hữu ích nhất (trong out/triples.jsonl):
  1. combo().open [Method] --INCOMPATIBLE_WITH--> map mode [Mode] (graph-nexus-basics-map-mode): giải đáp thẳng ý chính của câu q09 về việc combo không mở được trong map mode.
  2. layouts [Method] --IGNORES--> items inside combos [Component] (graph-nexus-about-performance): trả lời đúng phần đầu của câu multi-hop q23 (vì sao combo giúp layout chạy nhanh hơn).
  3. bind [Method] --REPLACED_BY--> on [Method] (graph-nexus-basics-events-basics): bắt được đúng quan hệ API cũ bị thay thế khi người dùng hỏi về migration hay deprecation.
- 1 triple sai lọt qua bộ lọc, và vì sao lọt:
  Transfer volumes [Feature] --REQUIRES--> On [Value] với evidence "Transfer volumes Off On" (examples-centrality). Nó lọt qua bộ lọc vì Feature, Value đều đúng ENTITY_TYPES, REQUIRES đúng RELATIONS, còn chuỗi "Transfer volumes Off On" có thật nguyên văn trong trang ví dụ nên qua được evidence_ok(), dù thực chất đây chỉ là chữ của nút gạt Off/On trên giao diện demo chứ không phải ràng buộc kỹ thuật.

## 6. GraphRAG

- q11: flat top-6 gồm ['graph-nexus-integrations-third-party-libraries', 'graph-nexus-about-security', 'graph-nexus-basics-architecture', 'graph-nexus', 'graph-nexus-features-chart-export', 'graph-nexus-features-pdf-export']. Subgraph GraphRAG (HUB_DEGREE=40) thăm 258 nodes, 588 edges, đi qua 64 trang (có đủ 3 gold pages của q11), rồi textualize() chọn tối đa 40 facts và 6 passages. Cả hai bên đều kéo được đủ 3 gold pages (recall = 1.0), nhưng flat gọn hơn (trung bình 1,048 token vào) còn graph nhồi nhiều ngữ cảnh hơn (2,769 token vào). Vì cả hai đều không có bước gắn cờ mâu thuẫn sẵn như CONFLICT: của wiki nên đều trả lời nghiêng về phía PDFKit và cùng chỉ được 0.5 điểm ở q11.
- Bỏ hub cut-off (HUB_DEGREE không giới hạn): subgraph tăng lên 497 nodes (~1.93x), 1,467 edges (~2.49x), 103 trang (gần hết 110 trang). Lúc này các hub bậc cao như Nexus, Chart, Graph kéo theo cả loạt trang không liên quan (Timeline, Angular, Vue...), làm loãng ngân sách MAX_FACTS=40 và MAX_PAGES=6, dễ đẩy đoạn bằng chứng cần thiết ra ngoài và làm câu trả lời nhiễu hơn.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 36% | 0% | 7.90 | 1.0 | 70 / 760 | 0.0003 | 0 |
| flat | 92% | 93% | 4.60 | 1.0 | 1048 / 196 | 0.0004 | 0 |
| agentic | 94% | 92% | 8.60 | 2.2 | 1999 / 257 | 0.0007 | 0 |
| wiki | 86% | 98% | 3.23 | 1.0 | 3889 / 212 | 0.0012 | 0 |
| graph | 84% | 96% | 3.48 | 1.0 | 2769 / 208 | 0.0009 | 0 |
| hybrid | 86% | 98% | 3.03 | 1.0 | 2826 / 230 | 0.0009 | 0 |

Accuracy theo loại câu (out/benchmark.md):

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 50% | 75% | 75% | 100% | 75% | 75% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 17% | 100% | 100% | 50% | 67% | 67% |
| multi_hop (n=4) | 50% | 88% | 88% | 100% | 75% | 100% |
| single_hop (n=13) | 38% | 96% | 100% | 85% | 92% | 88% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

1. Hệ thống thắng ở từng loại câu, và vì sao (đối chiếu với dự đoán ở mục 0.1):
   - single_hop (n=13): agentic thắng (100%), tiếp theo là flat (96%), vì giữ nguyên văn đoạn gốc nên không bị rớt chi tiết (như q16 agentic 1.0 vs flat 0.5; còn q19 flat/agentic 1.0 trong khi wiki 0.0 do bị nén mất cách sửa lỗi TypeScript).
   - cross_component (n=3): flat với agentic đều 100%, thắng hẳn graph/hybrid (67%) và wiki (50%), ví dụ q14 (flat/agentic 1.0 còn graph/hybrid 0.0 do kéo nhầm ngữ cảnh nên từ chối trả lời) hay q09 (wiki 0.0).
   - multi_hop (n=4): wiki và hybrid đạt 100% nhờ gom được thông tin nhiều trang, ví dụ q18 (wiki 1.0 ghép đủ chu kỳ major 1 năm và báo trước 6 tháng, còn flat/agentic 0.5).
   - aggregation (n=2): wiki thắng (100% vs 75%), như q07 thì wiki kể đủ betweenness, PageRank, eigencentrality, còn flat/graph/hybrid thiếu betweenness.
   - conflict (n=1, q11): wiki thắng (100% vs 50%) vì có sẵn dòng CONFLICT: từ lúc compile.
   - unanswerable (n=2, q24, q25): cả 5 hệ thống retrieval đều đạt 100%, chỉ closed_book bị 0%.
   - Đối chiếu với dự đoán ở mục 0.1: đoán đúng một phần. Đúng là flat thua wiki ở conflict (50% vs 100%), aggregation (75% vs 100%) và nhỉnh kém ở multi_hop (88% vs 100%). Nhưng tính chung cả 25 câu thì flat (92%) và agentic (94%) vẫn hơn hẳn wiki/graph/hybrid (84-86%) vì single_hop + cross_component chiếm tới 16/25 câu, cần nguyên văn chunk hơn là bản tóm tắt.
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:
   Recall cao không đảm bảo accuracy cao: wiki (98%), hybrid (98%), graph (96%) đều có gold-page recall cao hơn flat (93%) và agentic (92%) nhưng accuracy lại thấp hơn (84-86% vs 92-94%). Nhiều câu có recall = 1.0 vẫn sai hoặc bị nửa điểm: q19 ở wiki (0.0, wiki nén mất chi tiết sửa lỗi TypeScript), q14 ở graph/hybrid (0.0, có đủ gold page nhưng textualize() chọn nhầm đoạn nhiễu nên hệ thống bảo tài liệu không đề cập), q11 ở flat/graph/hybrid (0.5, không nêu ra mâu thuẫn), và q07 ở flat (0.5, bỏ sót betweenness).
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả):
   - Số liệu chi phí thực tế: flat = $0.000375/q, agentic = $0.000668/q; wiki = $0.001178/q (index $0.1517), graph = $0.000863/q (index $0.1883), hybrid = $0.000888/q (index $0.1883).
   - Cách tính: N_hoa_von = Cost_index / (Cost_baseline/q - Cost_indexed/q) (chỉ hoà vốn được nếu chi phí mỗi câu hỏi của hệ thống có index rẻ hơn baseline).
   - Kết quả: Không bao giờ hoà vốn so với cả flat lẫn agentic, vì mỗi câu hỏi của wiki ($0.001178/q) và graph/hybrid ($0.000863-$0.000888/q) đều tốn tiền hơn hẳn flat ($0.000375/q) và agentic ($0.000668/q) do prompt đầu vào dài gấp 2.6-3.7 lần flat. Nên tiền index chỉ đáng bỏ ra nếu cần xử lý câu conflict/aggregation hoặc cần latency thấp (3.0-3.5s), chứ không tiết kiệm được token lúc hỏi.
   - Bootstrap 1000 lần (95% CI): agentic - flat = +2.00% CI=[+0.00%, +6.00%]; wiki - flat = -6.00% CI=[-20.00%, +6.00%]; graph - flat = -8.00% CI=[-18.00%, +2.00%]; hybrid - flat = -6.00% CI=[-16.00%, +4.00%]. Tất cả các khoảng đều chứa 0, nghĩa là với 25 câu thì chưa đủ cơ sở thống kê để khẳng định hệ thống nào hơn tuyệt đối.
4. Kiểm tra tay 5 câu: đồng ý với judge 3/5 (60%).
   Cụ thể 5 ca kiểm tra trong out/bench_results.jsonl: q11 (wiki) judge 1.0 (đồng ý, chỉ ra đúng mâu thuẫn); q11 (graph) judge 0.5 (đồng ý, chọn 1 phía); q19 (wiki) judge 0.0 (đồng ý, từ chối sai); q07 (agentic) judge 0.5 (không đồng ý vì hơi gắt: đáp án nêu đúng cả 3 độ đo, thêm thông tin Degrees/Closeness đúng như docs nhưng vẫn bị trừ điểm); q18 (hybrid) judge 1.0 (không đồng ý vì thiếu nhất quán: thiếu ý "major versions are released roughly once a year" y hệt q18 (flat) bị 0.5 nhưng bản hybrid lại được 1.0). Thiên lệch có thể có khi judge cùng model với generator (deepseek-ai/deepseek-v4.1-flash-1017): dễ tự ưu tiên văn phong câu trả lời của chính mình (self-preference), thích câu dài hơn (verbosity bias), và chấm các ca ranh giới 0.5 vs 1.0 chưa ổn định.

Giới hạn của kết quả: cỡ mẫu nhỏ (25 câu, riêng conflict chỉ có 1 câu, aggregation/unanswerable có 2 câu nên sai 1 câu là lệch 4%), chỉ chạy 1 lần (chạy lại lấy từ cache), judge dùng cùng model với generator, và giá token ($0.28 / $0.42 mỗi 1M token trong .env) chỉ là giá cấu hình tham khảo chứ chưa chắc là giá thực tế chính xác.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn flat RAG (heading chunking + BM25) làm mặc định, kết hợp dùng thêm agentic cho câu hỏi khó và chạy wiki lint định kỳ vì trên benchmark 25 câu, flat đạt 92% accuracy (và 100% ở cross_component với unanswerable) mà chi phí rẻ nhất ($0.0004/q, không mất tiền index) lại dễ cập nhật khi docs sửa. agentic chỉ nhỉnh hơn +2% (94%) nhưng đắt gần gấp đôi ($0.0007/q) và chậm hơn (8.60s), còn wiki với graph/hybrid vừa thấp điểm hơn (84-86%) vừa đắt hơn mỗi câu ($0.0009-$0.0012/q) nên không bao giờ hoà vốn, riêng phần lint của wiki thì rất đáng dùng offline để bắt mâu thuẫn tài liệu như q11."*
