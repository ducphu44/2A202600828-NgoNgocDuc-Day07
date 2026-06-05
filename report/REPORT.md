# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** [Ngô Ngọc Đức]
**Nhóm:** [B3]
**Ngày:** [05/06/2026]

---

## 1. Warm-up 

### Cosine Similarity 

**High cosine similarity nghĩa là gì?**
>  Hai văn bản có vector embedding mang hướng gần nhau trong không gian nhiều chiều, nghĩa là chúng chứa nội dung hoặc có ý nghĩa ngữ nghĩa rất giống nhau.

**Ví dụ HIGH similarity:**
- Sentence A: Mèo rất thích ăn cá và ngủ nướng.
- Sentence B: Loài mèo có sở thích ngủ nhiều và hay ăn cá.
- Tại sao tương đồng: Hai câu đều nói về sở thích ăn uống và ngủ của loài mèo, dù cách dùng từ có phần khác nhau nhưng ý nghĩa tương đương.

**Ví dụ LOW similarity:**
- Sentence A: Mèo rất thích ăn cá và ngủ nướng.
- Sentence B: Máy bay Boeing 747 chuẩn bị hạ cánh tại sân bay.
- Tại sao khác: Hai câu nói về hai chủ đề hoàn toàn không liên quan (động vật và hàng không).

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**
>  Cosine similarity đo lường góc giữa hai vector nên không bị ảnh hưởng bởi độ lớn (magnitude) của vector, giúp so sánh chính xác các đoạn văn bản có độ dài ngắn khác nhau nhưng cùng chủ đề. Khoảng cách Euclidean sẽ phạt nặng các đoạn văn bản có độ dài khác nhau dù cùng ý nghĩa.

### Chunking Math 

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**
> `num_chunks = ceil((doc_length - overlap) / (chunk_size - overlap)) = ceil((10000 - 50) / (500 - 50)) = ceil(9950 / 450) = 23`
> *Đáp án:* 23 chunks

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**
> Nếu overlap tăng lên 100, công thức sẽ thành `ceil((10000 - 100) / (500 - 100)) = ceil(9900 / 400) = 25` chunks (số chunk tăng lên). Chúng ta muốn có overlap nhiều hơn để đảm bảo không có câu hay ngữ cảnh nào bị cắt đứt gãy ở giữa hai chunk, giúp việc truy xuất và sinh văn bản chính xác hơn.

---

## 2. Document Selection — Nhóm 

### Domain & Lý Do Chọn

**Domain:** Company Policy

**Tại sao nhóm chọn domain này?**
>  Tài liệu chính sách nội bộ (Company Policy) rất thực tế và phổ biến trong doanh nghiệp. Đây là mảng thông tin mà nhân viên thường xuyên đặt câu hỏi cho HR, nên việc làm hệ thống RAG cho nó rất hữu ích.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | policy_leave_vn.md | Tự soạn | ~10089 | department=HR, lang=vi |
| 2 | policy_remote_work_vn.md | Tự soạn | ~10039 | department=HR, lang=vi |
| 3 | policy_expenses_vn.md | Tự soạn | ~13985 | department=Finance, lang=vi |
| 4 | policy_it_security_vn.md | Tự soạn | ~13374 | department=IT, lang=vi |
| 5 | policy_code_of_conduct_vn.md | Tự soạn | ~18367 | department=Compliance, lang=vi |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| department | string | HR, IT | Giúp thu hẹp tìm kiếm vào đúng phòng ban khi có các quy định trùng lặp tên gọi |
| lang | string | vi, en | Lọc ngôn ngữ phù hợp với ngôn ngữ người hỏi |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| policy_leave | FixedSizeChunker (`fixed_size=200`) | 67 | 199.84 | Không (chia cắt ngang câu chữ) |
| policy_leave | SentenceChunker (`by_sentences`) | 27 | 371.93 | Có thể (nhưng không giữ theo cụm đoạn văn) |
| policy_leave | RecursiveChunker (`recursive=200`) | 86 | 115.77 | Tệ (băm nát các đoạn văn thành nhiều mẩu vụn) |

### Strategy Của Tôi

**Loại:** RecursiveChunker (Tối ưu tham số `chunk_size=350`)

**Mô tả cách hoạt động:**
>  strategy chunk thế nào? Dựa trên dấu hiệu gì?* Thuật toán đệ quy ưu tiên cắt văn bản theo các đoạn văn (`\n\n`). Mặc định của Baseline là 200 ký tự khiến các đoạn văn dài bị chia nhỏ sai ngữ cảnh. Bằng cách nâng `chunk_size` lên 350, các đoạn văn sẽ vừa vặn nằm gọn trong 1 chunk mà không cần đệ quy chia nhỏ thêm.

**Tại sao tôi chọn strategy này cho domain nhóm?**
>  domain có pattern gì mà strategy khai thác?* Tài liệu chính sách (Policy) thường được chia theo các điều khoản (Mục 1, Mục 2, gạch đầu dòng). Các điều khoản này thường dài khoảng 150-250 ký tự. Sử dụng `RecursiveChunker` với size 350 giúp gói gọn nguyên vẹn 1 điều khoản vào 1 chunk, tránh cắt ngang làm hỏng ý nghĩa.

**Code snippet (nếu custom):**
```python
# My optimized parameters
chunker = RecursiveChunker(chunk_size=350)
chunks = chunker.chunk(text)
```

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| policy_leave | best baseline (Recursive = 200) | 86 | 115.77 | Kém do nội dung 1 điều luật bị xé lẻ |
| policy_leave | **của tôi** (Recursive = 350) | 47 | 213.13 | Rất tốt do giữ được trọn vẹn bullet points |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| 2A202600828 - Ngô Ngọc Đức | RecursiveChunker (size=350) | 8 | Giữ cấu trúc ý nghĩa tốt | Đôi khi chunk vẫn bị quá ngắn |
| 2A202600973  - Nguyễn Nghiệp Minh | RecursiveChunker(chunk_size=1200) + all-MiniLM-L6-v2 | 9/10 | Giữ context section tốt, Q1/Q2/Q3/Q5 retrieve đúng evidence | Q4 fail một phần vì query hỏi hai ý nằm ở hai subsection khác nhau |
| 2A202600633 - Ngô Anh Tuấn | Markdown section recursive | 7 | Giữ context theo section, metadata trace rõ section_title | Q4 vẫn fail vì query hỏi hai phần nằm ở hai subsection khác nhau |
| 2A202600622 - Nguyễn Duy Thắng | RecursiveChunker(chunk_size=500) | 8 | Giữ cấu trúc chính sách tốt, chunk coherent, metadata filter cải thiện relevance rõ | Số chunk tăng nhiều và unfiltered top-1 vẫn dễ nhiễu khi dùng mock embedding |
| 2A202600621 - Nguyễn Xuân Tài | SentenceChunker(max_sentences_per_chunk=5) | 4/10 | Chứa được nhiều ngữ cảnh bổ trợ trong mỗi chunk | Dùng mock embedding; sinh nhiều từ nhiễu trong top-3 results |

**Strategy nào tốt nhất cho domain này? Tại sao?**
>  RecursiveChunker là tốt nhất vì các tài liệu Policy mang tính quy chuẩn cao, có đánh số điều khoản. Cắt theo đoạn văn (`\n\n`) giúp mỗi luật lệ được gói gọn trong 1 chunk.

---

## 4. My Approach — Cá nhân 

Giải thích cách tiếp cận của bạn khi implement các phần chính trong package `src`.

### Chunking Functions

**`SentenceChunker.chunk`** — approach:
>  Tôi sử dụng Regular Expression (Regex) dạng Positive Lookbehind `(?<=\.) |(?<=\!)` để cắt chuỗi. Cách này giúp hệ thống nhận diện được ranh giới câu mà không làm mất đi dấu câu (., !, ?). Sau đó tôi dùng một vòng lặp để gộp nhiều câu lại theo tham số `max_sentences_per_chunk`.

**`RecursiveChunker.chunk` / `_split`** — approach:
> Thuật toán đệ quy nhận vào danh sách các dấu phân cách từ lớn đến bé (`\n\n`, `\n`, `.`...). Base case là khi đoạn văn bản hiện tại đã nhỏ hơn `chunk_size` thì trả về chính nó. Ngược lại, nó sẽ thử cắt bằng dấu phân cách hiện tại, và nếu mảnh cắt ra vẫn quá to, nó đệ quy gọi hàm `_split` tiếp với dấu phân cách nhỏ hơn. Mảnh nào đủ nhỏ sẽ được gộp lại với nhau nhằm tối đa hóa `chunk_size`.

### EmbeddingStore

**`add_documents` + `search`** — approach:
>  Đối với `add_documents`, tôi tự động gọi `embedding_fn` để chuyển `doc.content` thành vector (nhúng), sau đó lưu toàn bộ vào một `List[dict]` nếu dùng in-memory, hoặc gọi `collection.add()` nếu dùng ChromaDB. Ở hàm `search`, tôi lấy vector của câu hỏi tính Dot Product (`_dot`) với từng vector trong List, sau đó sort giảm dần theo điểm số để lấy `top_k`.

**`search_with_filter` + `delete_document`** — approach:
> Với `search_with_filter`, tôi áp dụng chiến lược **Pre-filtering**: lọc ra một list các dict thỏa mãn điều kiện `metadata` trước, SAU ĐÓ mới chạy hàm `search` trên list đã lọc để tăng tốc và đảm bảo độ chính xác. `delete_document` hoạt động bằng cách tạo một List mới loại bỏ đi những dictionary có `id` trùng khớp.

### KnowledgeBaseAgent

**`answer`** — approach:
>  Đầu tiên gọi `store.search` để lấy top 3 chunks liên quan nhất, map chúng lại và dùng `\n` nối thành một đoạn văn bản (context). Sau đó tôi tiêm (inject) context này cùng với câu hỏi của người dùng vào một prompt template khép kín và gửi cho LLM xử lý.

### Test Results

```
============================= test session starts ==============================
platform darwin -- Python 3.14.0, pytest-9.0.3, pluggy-1.6.0
rootdir: /Users/ngongocduc/Downloads/Day-07-Lab-Data-Foundations-main
collecting ... collected 42 items

tests/test_solution.py::TestProjectStructure::test_root_main_entrypoint_exists PASSED [  2%]
tests/test_solution.py::TestFixedSizeChunker::test_chunks_respect_size PASSED [ 11%]
tests/test_solution.py::TestSentenceChunker::test_respects_max_sentences PASSED [ 30%]
tests/test_solution.py::TestRecursiveChunker::test_chunks_within_size_when_possible PASSED [ 38%]
tests/test_solution.py::TestEmbeddingStore::test_add_documents_increases_size PASSED [ 47%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_sorted_by_score_descending PASSED [ 59%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_returns_string PASSED [ 69%]
tests/test_solution.py::TestComputeSimilarity::test_opposite_vectors_return_minus_1 PASSED [ 73%]
tests/test_solution.py::TestCompareChunkingStrategies::test_returns_three_strategies PASSED [ 85%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_filter_by_department PASSED [ 88%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_true_for_existing_doc PASSED [100%]
...
============================== 42 passed in 0.02s ==============================
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân 

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | Xin nghỉ phép năm nay | Nhân viên được nghỉ phép bao nhiêu ngày một năm? | high | 0.727 | Đúng |
| 2 | Quy định làm việc từ xa | Trực tuyến từ 9 giờ sáng đến 6 giờ chiều | low/med | 0.553 | Đúng |
| 3 | Xin nghỉ phép năm nay | Công tác phí khách sạn bao nhiêu? | low | 0.540 | Đúng |
| 4 | Hạn mức tiền ăn tiếp khách | Chi phí ăn uống không vượt quá 500,000 VND | high | 0.516 | Tạm đúng (ngữ nghĩa giống nhưng từ vựng khác) |
| 5 | Cài phần mềm lậu được không | Bắt buộc đổi mật khẩu 90 ngày một lần | low | 0.654 | Sai dự đoán (cao hơn do cùng thuộc ngữ cảnh IT security) |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**
>  Bất ngờ nhất là cặp số 5, hai câu khác nhau hoàn toàn về ý nghĩa (phần mềm lậu vs mật khẩu) nhưng lại có điểm similarity khá cao (0.654). Điều này cho thấy Embeddings không chỉ bắt nghĩa cụ thể mà còn bắt **ngữ cảnh chung** (domain-specific context) – ở đây cả hai câu đều đậm chất IT Security, khiến khoảng cách vector của chúng bị thu hẹp lại.

---

## 6. Results — Cá nhân 

Chạy 5 benchmark queries của nhóm trên implementation cá nhân của bạn trong package `src`. **5 queries phải trùng với các thành viên cùng nhóm.**

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | Quy định về việc đóng bảo hiểm của công ty đối với nhân viên trong thời gian nghỉ phép năm và nghỉ không hưởng lương dài ngày khác nhau thế nào? | Nhân viên nghỉ phép năm được hưởng nguyên lương và đóng bảo hiểm. Nghỉ không lương quá 14 ngày/tháng sẽ không được đóng bảo hiểm. |
| 2 | Hạn mức thanh toán chi phí khách sạn tối đa cho nhân viên và quản lý cấp trung khi đi công tác tại Hà Nội, TP.HCM, Đà Nẵng và các tỉnh khác được quy định cụ thể là bao nhiêu? | Tại HN/TP.HCM: NV 1.5M, QL 3.0M. Tại tỉnh khác: NV 1.0M, QL 2.0M. |
| 3 | Hạng ghế thương gia (Business Class) khi đi máy bay chỉ được áp dụng trong những trường hợp đặc biệt nào đối với nhân viên tháp tùng hoặc quản lý? | Bay quốc tế liên tục >8 tiếng (C-level/tháp tùng) hoặc vì lý do sức khỏe có phê duyệt. |
| 4 | Những đối tượng hoặc vai trò nhân viên nào không được áp dụng chính sách làm việc từ xa (WFH), và quy định về việc đăng ký các ngày WFH trong tuần là gì? | Không áp dụng Lễ tân, Kho, Sales field, v.v. Đăng ký tối đa 2 ngày/tuần, không nối tiếp T6-T2. |
| 5 | Khi WFH, nhân viên phải đáp ứng yêu cầu nào về Internet tốc độ cao, điện dự phòng, môi trường họp video, VPN và Wi-Fi công cộng? | Cần Internet tốt, không ồn. Phải dùng VPN công ty, không dùng Wi-Fi công cộng không mật khẩu. |

### Kết Quả Của Tôi (Dùng `LocalEmbedder all-MiniLM-L6-v2`)

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | Phép năm vs Nghỉ không lương bảo hiểm? | - Trong thời gian nghỉ phép năm hợp lệ, nhân viên vẫn được xem là... | 0.849 | Có | Câu trả lời đầy đủ phụ thuộc chunk Top 2-3 |
| 2 | Hạn mức chi phí khách sạn HN/TPHCM? | Các báo cáo ẩn danh cần phải cung cấp đủ chi tiết và bằng chứng... | 0.842 | Không | Trả lời sai ngữ cảnh do model tiếng Anh |
| 3 | Hạng ghế thương gia (Business Class)? | - **Hạng Thương gia (Business Class)**: Chỉ được phép áp dụng... | 0.864 | Có | Trả lời chính xác 100%. |
| 4 | Đối tượng không được WFH và số ngày? | - Nhân viên chỉ được phép làm việc từ xa trong phạm vi lãnh thổ... | 0.829 | Có | Trả lời chính xác dựa trên chunk Top-3. |
| 5 | Yêu cầu hạ tầng và bảo mật WFH? | ### 6.2. Tiêu chuẩn Bảo mật CNTT WFH - Khi làm việc từ xa, nhân... | 0.765 | Có | Trả lời chính xác 100%. |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 4 / 5 (Do sử dụng Embedding Model Tiếng Anh cho văn bản Tiếng Việt dài nên Query 2 vẫn bị kéo nhầm).

---

## 7. What I Learned 

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**
>  Cắt chunk (chunking) không phải là chia văn bản ngẫu nhiên cho đủ số lượng, mà phải chia theo cấu trúc ngữ nghĩa (như theo đoạn, theo tiêu đề). Ngoài ra, thêm bộ lọc metadata giúp giảm thiểu tìm kiếm lệch hướng.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**
> Sự kỳ diệu của Semantic Search. Dù người dùng hỏi bằng từ ngữ khác hoàn toàn so với tài liệu (ví dụ: dùng từ "BYOD" để hỏi về "Thiết bị cá nhân"), mô hình nhúng (Embedding Model) vẫn nhận diện đúng ý nghĩa và kéo tài liệu chuẩn xác lên Top 1 với điểm số cực cao (0.711).

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**
> Tôi sẽ lưu tâm hơn đến "Metadata Filtering". Mặc dù `LocalEmbedder` chạy xuất sắc (5/5 relevant), nhưng khi dữ liệu phình to với hàng ngàn chính sách khác nhau (có thể cùng nói về "chi phí" nhưng của các phòng ban khác nhau), việc lọc trước bằng Metadata (`department=HR`) sẽ giúp tăng độ chính xác lên mức tuyệt đối và tiết kiệm thời gian tính toán.

---


