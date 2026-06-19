# Reflection — Day 17 (≤ 200 words)

Answer briefly, in your own words. This is graded on reasoning, not length.

1. **The flywheel.** Day 13 emitted agent traces; today you turned them into an
   eval set and DPO pairs that Day 22 will train on. Which step in
   `traces → Bronze → datasets` would break most silently in production if you
   got it wrong — and how would you detect it?

2. **Decontamination.** Your run dropped 2 of 3 preference pairs because their
   prompts were in the eval set. What concretely goes wrong if you *skip* this
   step and train on those pairs? How would the lie show up in your metrics?

3. **Point-in-time.** The naive join leaked a future `lifetime_spend` into the
   training row. Describe one feature in a system you know that would be
   dangerous to join without an `ASOF`/point-in-time guard.

4. **Graph vs vector.** From `kg_demo.py`, name one question the knowledge graph
   answers well that flat chunk retrieval (`embed.py`) would struggle with, and
   one where the graph is overkill.

_Write your answers below._


### 1. The flywheel: traces → Bronze → datasets

**Bước dễ vỡ âm thầm nhất:** `traces_to_bronze` nếu hàm `flatten()` không đệ quy hết cây span (ví dụ chỉ flat 1 level), thì các span con bị mất — eval set và preference pairs sẽ thiếu dữ liệu, nhưng pipeline vẫn chạy, không crash, không warning.

**Cách phát hiện:** so sánh `n_spans` (kỳ vọng 21 spans từ 8 traces) với kỳ vọng tối thiểu. Nếu `n_spans < n_traces * 2` là có vấn đề. Cũng có thể assert rằng mỗi trace root có depth=0 và các span con có depth>0.

---

### 2. Decontamination

Kết quả thực tế: 3 raw preference pairs → 2 bị drop → còn 1 clean pair. 2 cặp bị loại vì prompt của chúng ("Can I return a widget...", "What warranty does a gadget...") nằm trong eval set.

**Nếu bỏ qua decontamination:** mô hình DPO sẽ train trên chính các câu hỏi dùng để eval. Kết quả là eval accuracy bị inflate — mô hình "thuộc" đáp án, không thực sự generalize. Trên production, performance thấp hơn eval rất nhiều. Metric bị đánh lừa: DPO loss giảm, eval accuracy cao, nhưng silent regression.

---

### 3. Point-in-time features

Naive join dùng `MAX(lifetime_spend)` cho cả 3 events, trả về 300.0 cho u100 (giá trị chưa tồn tại đến ngày 04/06/2026), còn u101 không bị leak. Kết quả: 2/3 rows bị leak (u100). ASOF join chỉ trả về 50.0 và 120.0 — đúng giá trị *tại hoặc trước* thời điểm event.

**Feature nguy hiểm nếu join thiếu ASOF:** `total_transactions`, `lifetime_value`, `days_since_last_activity` — bất kỳ metric tích lũy nào cũng sẽ leak tương lai nếu join giá trị "mới nhất" vào một event trong quá khứ.

---

### 4. Graph vs vector

**Graph trả lời tốt:** "Widget ship từ đâu?" — cần 2 hop: widget → accessory → Hanoi fulfillment center. Vector RAG thất bại vì fact bị chia làm 2 chunk riêng biệt, không chunk nào chứa cả "widget" và "hanoi". Kết quả `vector_foil` confirm: `single_chunk_answers_it = False`.

**Graph overkill:** "Widget có return policy gì?" — toàn bộ câu trả lời nằm trong 1 câu trong `sample.md`. Vector RAG top-1 retrieval trả về đúng chunk đó. Graph traversal cho câu hỏi 1-hop là dư thừa.

