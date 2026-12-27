# REPORT_FACTS: Rust Book RAG

Fact sheet for the capstone report. Every value below is copied from files in this repository (`results/`, `data/`,
`config.py`, `docs/`) or from commands run on the development machine on 2026-11-26. Values that could not be
verified are marked `NOT AVAILABLE`.

---

## 1. Project identity

- **Title:** Rust Book RAG: a source-grounded Q&A assistant for *The Rust Programming Language*
- **GitHub repository:** https://github.com/Macenthius/ZaRAGreus (branch `main`; the project files are at the repo root)
- **Description:** A Retrieval-Augmented Generation (RAG) application. It answers questions about the Rust programming
  language using only passages retrieved from the official Rust Book. The book's markdown source is cleaned, split into
  header-aware chunks, embedded with `BAAI/bge-small-en-v1.5`, and stored in a Chroma vector database. At query time,
  dense and BM25 retrieval are fused with Reciprocal Rank Fusion. A relevance gate refuses off-topic questions. A small
  local LLM (Qwen2.5 via Ollama) writes the answer from the numbered passages only. A Streamlit UI shows the streamed
  answer together with its sources, scores and links to the online book.
- **Target users:** students and developers learning Rust who want quick answers they can check against the book.
- **Problem / information need:** the Rust Book is long (111 pages, 201,287 words after inlining code). Answers to
  specific questions (e.g. "What are the lifetime elision rules?") are spread across chapters, and general-purpose
  chatbots can give answers that are not traceable to an authoritative source. The system gives answers tied to the
  book's text, with sources, and refuses when the book does not cover the question.

## 2. Environment

| Item | Value |
|---|---|
| OS | Microsoft Windows 11 Home Single Language, version 10.0.26300 (build 26300) |
| Python | 3.12.10 (venv `.venv`) |
| fastembed | 0.9.1 |
| chromadb | 1.5.9 |
| rank_bm25 (`rank-bm25`) | 0.2.2 |
| streamlit | 1.67.0 |
| requests | 2.34.2 |
| pytest | 9.2.0 |
| also pinned | matplotlib 3.11.2, numpy 2.5.5 |
| installed transitively (not pinned) | onnxruntime 1.32.0, tokenizers 0.23.3 |
| Ollama | 0.40.18 |
| CPU | 13th Gen Intel(R) Core(TM) i5-13420H, 8 cores / 12 logical processors |
| RAM | 15.7 GB |
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU; Intel(R) UHD Graphics (integrated) |

`ollama list`:

| NAME | ID | SIZE |
|---|---|---|
| qwen2.5:1.5b | 65ec06548149 | 986 MB |
| qwen2.5:0.5b | a8b0c5157701 | 397 MB |

During the session, Ollama's `/api/ps` reported qwen2.5:0.5b as `Q4_K_M` quantised, 494.03M parameters, with
`size_vram` equal to the model size, i.e. loaded on the GPU. This was observed live and is not saved in a results file.
Embeddings (fastembed / ONNX Runtime) ran on the CPU.

## 3. Knowledge base

Source: `data/corpus_manifest.json` and `results/corpus_stats.json`.

| Fact | Value |
|---|---|
| Source repo | https://github.com/rust-lang/book |
| Commit SHA | `c976903459e37407cfa6964530ea3469957b3549` |
| Licence | MIT OR Apache-2.0 |
| Authors (from `title-page.md`) | Steve Klabnik, Carol Nichols, and Chris Krycho, with contributions from the Rust Community |
| Book version note (from `title-page.md`) | assumes Rust 1.99.1 (released 2026-10-15) or later, `edition = "2024"` |
| Fetch date | 2026-11-26 |
| Markdown files copied | 112 (111 indexed; `SUMMARY.md` used only for titles) |
| Listing (code) files copied | 669 (only files referenced by include directives) |
| Total words, raw markdown | 182,303 (`total_words` in manifest, before includes are inlined) |
| Documents after cleaning | 111 |
| Chapters / appendix pages | 21 / 8 |
| Words after cleaning (code inlined) | 201,287 |
| Headings | 528 |
| Code blocks | 950 |
| Unresolved include directives after cleaning | 0 |
| `data/raw` size on disk | 2.6 MB |

**Cleaning (`rag/ingest.py`):**
- `{{#include path}}` and `{{#rustdoc_include path}}` are inlined from the copied listing files, honouring `:anchor`
  specs (only the `// ANCHOR: name` ... `// ANCHOR_END: name` region) and `:start:end` line ranges. Anchor marker lines
  are removed. Directives whose file is missing are dropped.
- HTML comments, `<img>` tags and simple HTML tags are removed. `<span class="filename">` and other `<span>` tags keep
  their text. The book's custom `<Listing number=.. file-name=.. caption=..>` tag becomes a text line
  `Listing N | Filename: X | caption`. Code fences are left intact.
- Metadata per document: `file`, `chapter_number` (appendices = 100), `chapter_title` (title of the chapter's `-00-`
  landing page from `SUMMARY.md`), `page_title`, `url` = `https://doc.rust-lang.org/book/<file>.html`.

**Quality issues noticed:**
- The book uses the custom `<Listing>` tag rather than only `<span class="filename">`; both had to be handled (DEV_LOG).
- **Known unfixed bug** (DEV_LOG): 26 of 424 `<Listing>` tags have a caption that contains `>` (e.g. `JoinHandle<T>`).
  The regex `<Listing([^>]*)>` stops at that `>`, so a caption fragment plus `">` leaks into the chunk text. It is
  visible in chunk `ch16-01-threads::004::3e0f5e` as ``Listing 16-2 | Filename: src/main.rs` from `thread::spawn` to
  guarantee the thread is run to completion">``. Code is unaffected. It was left unfixed so the recorded results stay
  valid.
- Reference-style link definitions (e.g. `[string-slices]: ch04-03-slices.html#string-slices`) are not removed and
  appear in some chunks (seen in chunk `ch20-03-advanced-types::011::da4b0c`).

## 4. Chunking

**Parameters (`config.py`):**

| Parameter | Value |
|---|---|
| `CHUNK_TARGET_TOKENS` | 350 |
| `CHUNK_OVERLAP_RATIO` | 0.15 |
| `MIN_CHUNK_WORDS` | 30 |
| `TOKENS_PER_WORD` (token estimate) | 1.3 (tokens = words x 1.3; no tokenizer) |

**Rules (`rag/chunking.py`):**
1. Split each page at markdown headings. `#` lines inside code fences are ignored, because Rust hidden lines start with
   `#`. Each section keeps its heading stack.
2. Split sections into blocks: paragraphs (blank lines or a bare `>` quote line end a paragraph) and whole fenced code
   blocks. A code block is split, on lines and re-fenced, only if it alone exceeds the target. An oversized prose block
   (e.g. a long table) is split on lines.
3. Greedily pack blocks to about 350 estimated tokens. When a chunk is full, the next one starts with the trailing
   blocks of the previous chunk, up to 15% of the target. If the last block is too large to carry, its last ~40 words
   are carried instead, for prose only, so code is never duplicated in pieces.
4. A small trailing chunk (under 2 x `MIN_CHUNK_WORDS`) is merged into its neighbour. Chunks under 30 words are dropped.
5. The heading path, e.g. `Understanding Ownership > References and Borrowing`, is prepended to the chunk text.
   Consecutive duplicate titles are removed.

**Metadata per chunk:** `chunk_id` (`<file-stem>::<index>::<md5-6>`), `file`, `chapter_number`, `chapter_title`,
`page_title`, `url`, `heading_path`, `n_words`, `has_code`.

**Chunk statistics (`results/chunk_stats.json`):**

| Statistic | Value |
|---|---|
| chunk_count | 1096 |
| words_mean | 196.4 |
| words_median | 215.0 |
| words_min | 30 |
| words_max | 314 |
| est_tokens_mean_incl_heading | 274.3 |
| pct_with_code | 64.0 |

**Why these choices** (from code comments and `docs/DEV_LOG.md`):
- **Header-aware:** the book is organised by headings. The heading path makes every chunk self-describing and gives the
  sources panel a readable location.
- **Code kept whole:** 950 code blocks, and 64.0% of chunks contain code. Splitting a listing would separate code from
  its explanation and break exact quoting.
- **350 tokens:** the ablation (section 8) shows 350 gives the best dense MRR@10 (0.983). Hybrid MRR@10 is within 0.002
  of the 200-token setting (0.879 vs 0.881) with 41% fewer chunks. 500 tokens is clearly worse. Four chunks fit inside
  `num_ctx` 4096.
- **Problem fixed during development:** the first run produced an 812-word chunk, because the "Stack and the Heap"
  blockquote uses `>` lines as paragraph separators. Treating a bare `>` line as a break, and splitting oversized prose
  blocks, reduced the maximum to 314 words.

## 5. Embeddings and vector DB

| Fact | Value |
|---|---|
| Embedding model | `BAAI/bge-small-en-v1.5` via fastembed. fastembed downloaded the ONNX export `Qdrant/bge-small-en-v1.5-onnx-Q` (build log) |
| Dimension | 384 |
| Normalisation | Vectors are unit-length: measured L2 norms 1.0 for passages and for a query |
| Query prefix | `Represent this sentence for searching relevant passages: ` (queries only, not passages) |
| Batch size | 64 |
| Vector DB | `chromadb.PersistentClient` at `chroma_db/`, collection `rust_book`, metadata `{'hnsw:space': 'cosine'}` |
| Embeddings | passed explicitly to `collection.add(...)` (no Chroma embedding function) |
| Similarity | `1 - cosine distance` returned by Chroma |
| Number of vectors | 1096 |
| Embedding time | 183.3 s (`results/index_stats.json`) |
| Total index build time | 196.5 s (ingest + chunk + embed + store) |
| Index size on disk (`chroma_db/`) | 19 MB (`du -sh`) |
| Idempotency | `build_index.py` deletes and recreates the collection on every run |

## 6. Retrieval pipeline

Parameters (`config.py`): `RETRIEVAL_MODE = "hybrid"`, `TOP_K = 4`, `CANDIDATES_PER_RETRIEVER = 20`, `RRF_K = 60`,
`RELEVANCE_THRESHOLD = 0.70`.

- **Dense:** the query is embedded with the bge prefix, and Chroma returns the top `max(20, top_k)` chunks by cosine
  similarity.
- **BM25:** `rank_bm25.BM25Okapi` over all 1096 chunk texts, built in memory at start-up from Chroma. The tokenizer
  lowercases text, keeps identifiers such as `vec<t>`, `rc<refcell<t>>`, `&mut` and `std::collections`, also emits their
  base parts (`vec`, `rc`, `std`, `collections`), and removes a small stopword list. Results with score 0 are discarded.
- **Hybrid:** Reciprocal Rank Fusion of the dense top-20 and BM25 top-20, `score(d) = sum 1/(60 + rank)` with rank
  starting at 1, ties broken by chunk id. The top 4 are kept.
- **Relevance gate:** the dense search always runs. If the best dense cosine similarity is below 0.70, the pipeline
  returns `I couldn't find this in the Rust Book.` without calling the LLM.
- **Per hit:** text, metadata, dense score (None if not in the dense top-20), BM25 score (None if not in the BM25
  top-20), fused score (hybrid only), and rank.

**Threshold tuning** (`scripts/tune_threshold.py` -> `results/threshold_tuning.json`, `results/threshold_sweep.png`):
- Best dense similarity, answerable: min 0.7082, max 0.8917, mean 0.8039. Unanswerable: min 0.4569, max 0.7076, mean 0.5871.
- Sweep from 0.50 to 0.85; objective = correct-refusal rate minus false-refusal rate, ties go to the lower threshold.
  The script's `chosen_threshold` is **0.71** (false refusals 0.033, correct refusals 1.0, objective 0.967).
- **Configured value is 0.70** (false refusals 0.0, correct refusals 0.9, objective 0.9). DEV_LOG reason: at 0.71 the
  gate separates u10 (0.7076) from q10 (0.7082) by only 0.0006, which is overfitting to this set. The prompt's refusal
  rule was meant as a second line of defence.
- Caveat: the threshold was tuned on the same 40 questions used for evaluation.

**Key signatures:**
```python
# rag/retrieval.py
def tokenize(text: str) -> list[str]
def rrf_fuse(rankings: list[list[str]], k: int = config.RRF_K) -> list[tuple[str, float]]
class Retriever:
    def __init__(self, store: VectorStore, embedder: Embedder) -> None
    def dense(self, query: str, n: int) -> list[tuple[str, float]]
    def bm25_search(self, query: str, n: int) -> list[tuple[str, float]]
    def retrieve(self, query: str, mode: str = config.RETRIEVAL_MODE, top_k: int = config.TOP_K,
                 threshold: float = config.RELEVANCE_THRESHOLD) -> RetrievalResult
# rag/pipeline.py
class RAGPipeline:
    def ask(self, question: str, mode: str = config.RETRIEVAL_MODE, top_k: int = config.TOP_K,
            model: str | None = None) -> Answer
    def ask_stream(self, question: str, mode: str = config.RETRIEVAL_MODE, top_k: int = config.TOP_K,
                   model: str | None = None) -> tuple[Answer, Iterator[str]]
# Answer fields: question, answer, sources, refused, best_dense, mode, model, used_fallback, warning,
#                latency {retrieve_ms, generate_ms}
```

## 7. LLM integration

- **Models:** `qwen2.5:0.5b` (default, `config.LLM_MODEL`, overridable with the `RAG_LLM_MODEL` env var, `--model`
  or the UI sidebar) and `qwen2.5:1.5b` (comparison run).
- **Transport:** `requests` POST to `http://localhost:11434/api/chat` (override with the `OLLAMA_URL` env var); no SDK.
  Timeout 180 s.
- **Generation parameters:** temperature 0.1, `num_ctx` 4096, `num_predict` 400. Streaming (`stream: true`, JSON lines)
  for the UI; non-streaming for evaluation.
- **Refusal detection:** an answer counts as refused if it contains `I couldn't find this in the Rust Book`
  (case-insensitive).
- **Fallback:** if Ollama cannot be reached (`requests.RequestException`), the pipeline returns
  `**[Extractive fallback: LLM unavailable, showing the most relevant passage verbatim]**` followed by the first 160
  words of the top chunk and `[1]`, sets `used_fallback=True` and a warning, and does not crash. This was verified live
  before Ollama was installed (Streamlit AppTest showed the fallback and the sidebar error).

**Prompt template (exact copy of `results/prompt_template.txt`):**
```
=== SYSTEM ===
You are a Rust Book assistant. You answer questions about the Rust programming language using ONLY the numbered context passages from "The Rust Programming Language" book that are given to you.

Rules:
1. Use only facts stated in the context. Do not use outside knowledge.
2. Cite the passages you use with their numbers in square brackets, for example [1] or [2].
3. When you show Rust code, copy it exactly from the context.
4. Keep the answer concise: a short explanation, then code only if it helps.
5. If the context does not contain the answer, reply exactly: I couldn't find this in the Rust Book.

=== USER ===
Context:
{context}

Question: {question}

Answer using only the context above and cite passages like [1].

=== OPTIONS ===
temperature=0.1, num_ctx=4096, num_predict=400
Each context passage is formatted as: [n] (source: <chapter > heading path>)\n<chunk text>
```

## 8. Evaluation

### 8.1 Test set (`eval/questions.json`)
40 questions: **30 answerable** (each with `gold_files` and 2-4 lowercase `key_facts`) and **10 unanswerable**. Key facts
were checked programmatically against the cleaned text of each gold chapter. One fact (q10 "every possibility") did not
match the book and was changed to "all possibilities" before any evaluation was run.

| Answerable topic | Count | | Unanswerable topic | Count |
|---|---|---|---|---|
| ownership | 3 | | general knowledge | 4 |
| enums | 3 | | other language | 4 |
| collections | 3 | | uncovered rust ecosystem (Diesel ORM) | 1 |
| smart pointers | 3 | | other tool (Kubernetes Helm) | 1 |
| borrowing | 2 | | | |
| structs | 2 | | | |
| modules | 2 | | | |
| error handling | 2 | | | |
| lifetimes | 2 | | | |
| testing | 2 | | | |
| concurrency | 2 | | | |
| slices | 1 | | | |
| traits | 1 | | | |
| closures | 1 | | | |
| iterators | 1 | | | |

Not covered by any question: cargo, macros, async (all are in the book).

### 8.2 Retrieval metrics (`results/retrieval_metrics.json`)
30 answerable questions; a hit is a retrieved chunk from a gold file; MRR over ranks 1-10.

| Mode | Hit@1 | Hit@3 | Hit@5 | MRR@10 |
|---|---|---|---|---|
| dense | 0.967 | 1.0 | 1.0 | 0.983 |
| bm25 | 0.6 | 0.867 | 0.933 | 0.737 |
| hybrid | 0.8 | 0.933 | 0.967 | 0.879 |

Chart: `results/retrieval_comparison.png`.

### 8.3 End-to-end answer metrics (`results/answer_metrics_qwen2.5-0.5b.json`, `results/answer_metrics_qwen2.5-1.5b.json`)
Hybrid retrieval, top_k 4, threshold 0.7, 30 answerable + 10 unanswerable questions.

| Metric (JSON key) | qwen2.5:0.5b | qwen2.5:1.5b |
|---|---|---|
| key_fact_coverage_mean | 0.6 | 0.72 |
| key_fact_coverage_mean_non_refused | 0.6 | 0.72 |
| citation_rate_answerable_non_refused | 0.033 | 0.033 |
| correct_refusal_rate | 0.9 | 0.9 |
| correct_refusals_by_gate | 9 | 9 |
| correct_refusals_by_llm | 0 | 0 |
| false_refusal_rate | 0.0 | 0.0 |
| fallback_used | 0 | 0 |
| mean_retrieve_ms | 89.2 | 69.0 |
| mean_generate_ms_when_generated | 3042.0 | 3539.5 |
| median_generate_ms_when_generated | 2825.3 | 3124.4 |

From the per-question records: answerable questions with all key facts = 6/30 (0.5b) and 12/30 (1.5b). Only q15
contains an `[n]` citation in either run. Zero-coverage answers: q04, q08, q27 (0.5b); q04 (1.5b). The 1.5b run's
first question (q01) took 11,545.9 ms to generate (cold model load), which raises its mean.

### 8.4 Chunk-size ablation (`results/chunk_ablation.json`)

| target_tokens | chunks | mean_words | hybrid_hit@3 | hybrid_mrr@10 | dense_hit@3 | dense_mrr@10 | build_and_eval_s |
|---|---|---|---|---|---|---|---|
| 200 | 1842 | 120.0 | 0.967 | 0.881 | 1.0 | 0.967 | 269.6 |
| 350 | 1096 | 196.4 | 0.933 | 0.879 | 1.0 | 0.983 | 162.9 |
| 500 | 817 | 257.4 | 0.933 | 0.852 | 0.933 | 0.893 | 140.6 |

### 8.5 LLM-assisted review (`results/llm_review.csv`, `results/llm_review_summary.json`)
**Graded by Claude (LLM-as-judge), not by a human. The author spot-checked 4 rows (q05, q08, q29 and one further row)
and changed no scores.** The rows are 12 answerable questions sampled with `random.Random(42)`, graded on the
qwen2.5:0.5b answers against the 4 chunks retrieved for each. (This replaces the "manual review" in the original brief;
no human-graded review exists.)

| id | correct | grounded | note (from CSV) |
|---|---|---|---|
| q01 | 1 | 1 | All three ownership rules stated verbatim from [1]. |
| q03 | 0.5 | 1 | Copy types stay valid is right; omits that String is moved and s1 invalidated. |
| q04 | 0 | 0 | Wrong: calls the reference rules 'lifetime elision rules'; real rules were in chunk [2]. |
| q05 | 0 | 0 | Invents 'Rust returns a valid reference'; misses the compile-time error. |
| q08 | 0 | 0 | Wrong method definition; never mentions self, the actual difference. |
| q09 | 0.5 | 1 | Vague; misses that Option<T> and T are distinct types forcing None handling. |
| q18 | 0.5 | 0 | Only describes From error conversion, garbled; misses early return of Err / unwrapping Ok. |
| q19 | 0.5 | 0 | Says use where clause but shows <T: ...> syntax; code spliced from two listings. |
| q21 | 1 | 1 | Correct 'entire duration of the program'; omits string-literal example. |
| q24 | 1 | 1 | Names FnOnce, FnMut, Fn correctly; FnMut description omits mutation. |
| q25 | 0 | 0 | Describes iterator adapters, not laziness; misses 'no effect until consumed'. |
| q29 | 1 | 0 | Correct thread::spawn + join code; prose wrongly says loop prints 1 to 10 (1..10 is 1-9). |

| Summary | Value |
|---|---|
| mean_correct | 0.5 (4 x 1, 4 x 0.5, 4 x 0) |
| mean_grounded | 0.417 |
| answers citing [n] | 0 of 12 |

Grounded was judged on claim support only, because no answer cited anything. Under a strict reading that also
requires correct citations, every row would score 0.

## 9. Sample queries and outputs

All examples come from `results/answers_qwen2.5-0.5b.json` (hybrid, top_k 4). Scores: dense = cosine similarity,
bm25 = BM25 score, fused = RRF score; `None` = not in that retriever's top 20.

**Example 1 (good): q01 "What are the three rules of ownership in Rust?"**
Best dense 0.8474; key facts 4/4; retrieve 35.8 ms, generate 2463.3 ms.
> - Each value in Rust has an _owner_.
> - There can only be one owner at a time.
> - When the owner goes out of scope, the value will be dropped.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch04-01-what-is-ownership::005::43e548 | Understanding Ownership > What Is Ownership? > Ownership Rules | 0.8474 | 14.495 | 0.03279 |
| 2 | ch04-01-what-is-ownership::000::7a9bba | Understanding Ownership > What Is Ownership? | 0.846 | 13.644 | 0.03226 |
| 3 | ch04-01-what-is-ownership::008::a85218 | Understanding Ownership > What Is Ownership? > The String Type | 0.7606 | 10.935 | 0.03008 |
| 4 | ch04-01-what-is-ownership::022::fed145 | Understanding Ownership > What Is Ownership? > Ownership and Functions | 0.7369 | 9.671 | 0.02744 |

Note: correct and verbatim from chunk 1 (LLM review: correct 1, grounded 1), but with no `[n]` citation.

**Example 2 (good): q13 "Are struct fields public when the struct is marked pub?"**
Best dense 0.8321; key facts 3/3; retrieve 133.4 ms, generate 3357.7 ms.
> We can make each field public or not on a case-by-case basis. In Listing 7-9, we've defined a public
> `back_of_house::Breakfast` struct with a public `toast` field but a private `seasonal_fruit` field. This models the
> case in a restaurant where the customer can pick the type of bread that comes with a meal, but the chef decides
> which fruit accompanies the meal based on what's in season and in stock. The available fruit changes quickly, so
> customers can't choose the fruit or even see which fruit they'll get.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch07-03-paths-for-referring-to-an-item-in-the-module-tree::012::d2074c | Packages, Crates, and Modules > Paths for Referring to an Item in the Module Tree > Making Structs and Enums Public | 0.8321 | 21.046 | 0.03279 |
| 2 | ch07-03-paths-for-referring-to-an-item-in-the-module-tree::014::834818 | (same heading) | 0.8207 | 18.998 | 0.03175 |
| 3 | ch07-03-paths-for-referring-to-an-item-in-the-module-tree::013::451dc0 | (same heading) | 0.7818 | 19.399 | 0.03175 |
| 4 | ch05-03-method-syntax::004::8a1880 | Using Structs to Structure Related Data > Methods > Method Syntax | 0.7344 | 16.155 | 0.02854 |

Note: all key facts are present and the right section was retrieved. The answer implies, rather than states, that
fields are private by default. This row is not in the LLM-review sample.

**Example 3 (good): q16 "How do I insert a value into a HashMap only if the key has no value?"**
Best dense 0.8181; key facts 2/2; retrieve 109.8 ms, generate 3375.3 ms.
> To insert a value into a HashMap only if the key has no value, you can use the `or_insert` method on the `Entry`
> enum. This method returns a mutable reference to the value for the corresponding `Entry` key if that key exists, and
> if not, it inserts the parameter as the new value for this key and returns a mutable reference to the new value. This
> technique is much cleaner than writing the logic ourselves and, in addition, plays more nicely with the borrow checker.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch08-03-hash-maps::006::926d60 | Common Collections > Storing Keys with Associated Values in Hash Maps > Updating a Hash Map > Adding a Key and Value Only If a Key Isn't Present | 0.8181 | 25.555 | 0.03252 |
| 2 | ch08-03-hash-maps::005::466715 | ... > Updating a Hash Map > Overwriting a Value | 0.7735 | 28.255 | 0.03227 |
| 3 | ch08-03-hash-maps::007::f9ac55 | ... > Adding a Key and Value Only If a Key Isn't Present | 0.7992 | 15.491 | 0.03151 |
| 4 | ch08-03-hash-maps::002::d1b3f4 | ... > Accessing Values in a Hash Map | 0.7401 | 23.743 | 0.03126 |

Note: correct; the `entry` + `or_insert` explanation matches the retrieved section. No code example and no citation.

**Example 4 (failure): q04 "What are the rules of references in Rust?"**
Best dense 0.817; key facts 0/3; retrieve 140.7 ms, generate 2515.3 ms.
> The rules of references in Rust are called the `Lifetime Elision Rules`. These rules are a set of particular cases
> that the compiler will consider, and if your code fits these cases, you don't need to write the lifetimes explicitly.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch10-03-lifetime-syntax::019::2335fd | Generic Types, Traits, and Lifetimes > Validating References with Lifetimes > Lifetime Elision | 0.7983 | 12.028 | 0.03151 |
| 2 | ch15-05-interior-mutability::001::6c3676 | Smart Pointers > RefCell<T> and the Interior Mutability Pattern > Enforcing Borrowing Rules at Runtime | 0.7952 | 13.04 | 0.03089 |
| 3 | ch10-03-lifetime-syntax::020::d5dfc4 | Generic Types, Traits, and Lifetimes > Validating References with Lifetimes > Lifetime Elision | 0.7767 | 9.666 | 0.02743 |
| 4 | ch15-00-smart-pointers::001::64dcc0 | Smart Pointers | 0.7792 | 7.765 | 0.02597 |

Note: wrong. No chunk from the gold file `ch04-02-references-and-borrowing.md` is in the top 4. Hybrid ranked the gold
file first at rank 5, while dense alone ranked it at rank 1 (`retrieval_metrics.json`). The rules were present in chunk
2 (a recap in ch15-05), but the model used chunk 1 instead.

**Example 5 (refusal): u01 "What is the capital of France?"**
Best dense 0.4569 (below 0.70): refused by the gate; generate 0.0 ms.
> I couldn't find this in the Rust Book.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch08-02-strings::010::aa5af6 | Common Collections > Storing UTF-8 Encoded Text with Strings > Indexing into Strings > Internal Representation | 0.4189 | 5.975 | 0.03041 |
| 2 | appendix-06-translation::000::eaf2be | F - Translations of the Book > Appendix F: Translations of the Book | 0.4569 | None | 0.01639 |
| 3 | ch12-05-working-with-environment-variables::002::97afd1 | An I/O Project: Building a Command Line Program > Working with Environment Variables > Writing a Failing Test for Case-Insensitive Search | None | 6.576 | 0.01639 |
| 4 | ch06-02-match::004::779504 | Enums and Pattern Matching > The match Control Flow Construct > Patterns That Bind to Values | 0.4361 | None | 0.01613 |

Note: correct refusal; the LLM was not called.

**Example 6 (refusal): u02 "How do I write a list comprehension in Python?"**
Best dense 0.6854 (below 0.70): refused by the gate; generate 0.0 ms.
> I couldn't find this in the Rust Book.

| # | chunk_id | heading_path | dense | bm25 | fused |
|---|---|---|---|---|---|
| 1 | ch01-02-hello-world::006::871c52 | Getting Started > Hello, World! > Compilation and Execution | None | 11.42 | 0.01639 |
| 2 | ch04-03-slices::002::d36472 | Understanding Ownership > The Slice Type | 0.6854 | None | 0.01639 |
| 3 | ch13-01-closures::009::8fbff1 | Functional Language Features: Iterators and Closures > Closures > Capturing References or Moving Ownership | None | 8.118 | 0.01613 |
| 4 | ch19-01-all-the-places-for-patterns::008::a95307 | Patterns and Matching > All the Places Patterns Can Be Used > for Loops | 0.6622 | None | 0.01613 |

Note: correct refusal, but with a margin of only 0.0146 below the threshold.

**Extra failure worth reporting: u10 "How do I declare a goroutine and a WaitGroup in Go?"** Best dense 0.7076, just
above 0.70, so the gate let it through. The model wrote a Go program with `sync.WaitGroup` from outside knowledge,
ignoring the refusal rule. Retrieved: `ch07-04-...::002::343532` (dense 0.7076), `ch20-01-unsafe-rust::020::9e2d3f`
(bm25 7.819), `ch09-02-...::012::6186f7` (bm25 6.407), `ch17-03-more-futures::002::f21d97` (dense 0.6977). The 1.5b
model also answered it with Go code.

## 10. Application

**Files in `app/`:** `streamlit_app.py` (93 lines).

**Features:**
- Question text box; the answer streams in with `st.write_stream`.
- Sources panel: for each retrieved chunk, `[n] chapter title - heading path`, the dense / bm25 / rrf scores, a
  "read online" link to `doc.rust-lang.org/book/...`, and the full chunk text in an expander (with word count and
  chunk id).
- Sidebar: retrieval mode radio (hybrid / dense / bm25), top_k slider (1-8, default 4), Ollama model text box (default
  `qwen2.5:0.5b`), "Show latency" toggle, Ollama status (green "Ollama OK", yellow "model not pulled", or red
  "not reachable ... extractive fallback"), and the gate threshold caption.
- Refusal message showing the best-match similarity and the threshold when the gate triggers. Info message when the
  LLM itself refuses. Error message when the fallback is used.
- 5 clickable example questions.
- The pipeline is cached with `@st.cache_resource`.
- Smoke test (`results/streamlit_smoke_test.txt`): "What are the three rules of ownership?" gave the three rules,
  4 sources, `Retrieve: 98 ms | Generate: 2276 ms | mode: hybrid | best dense: 0.751`, and no exceptions.

**Run:**
```powershell
cd rust-book-rag            # repo root
.\.venv\Scripts\Activate.ps1
ollama pull qwen2.5:0.5b    # once
streamlit run app/streamlit_app.py   # opens http://localhost:8501
```

**Screenshots to take:**
1. **Main page with an answer and sources:** start the app and keep mode = hybrid, top_k = 4, "Show latency" on. Click
   the example button "What are the three rules of ownership?" and wait for the streamed answer. Expand the chunk-text
   expander under source [1]. Capture the answer, the latency caption and the sources panel.
2. **Refusal:** type "What is the capital of France?" and press Enter. Capture the yellow box showing "I couldn't find
   this in the Rust Book. Best match similarity was 0.457, below the relevance threshold of 0.70, so the LLM was not
   called."
3. **Sidebar settings:** with Ollama running, capture the sidebar showing the mode radio, the top_k slider, the model
   box, the latency toggle and the green "Ollama OK - `qwen2.5:0.5b`" status. Optional: switch the mode to `dense`,
   re-ask, and capture the difference in sources.
4. **Terminal showing the eval run:** in a second terminal (venv active), run `python scripts/evaluate.py`. Capture the
   `dense` / `bm25` / `hybrid` metric lines and the `[n/40] ... refused=... cov=...` progress lines. The final
   `Answer metrics: {...}` line ends the run, which takes about 2-3 minutes. Note that this overwrites the
   `results/answers_*` files with a fresh run, whose numbers may differ slightly. To avoid that, screenshot
   `results/eval_run_qwen2.5-0.5b.log` instead, which is the log of the recorded run.
5. Optional: `python -m pytest -v` showing `18 passed`.

## 11. Architecture

Mermaid diagram (copied from `docs/architecture.md`; PNG at `docs/architecture.png`):

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion pipeline (offline: fetch_corpus.py + build_index.py)"]
        A[rust-lang/book<br/>GitHub repo] -->|shallow clone| B[data/raw<br/>111 .md pages + listings]
        B --> C[ingest.py<br/>resolve includes,<br/>strip HTML, metadata]
        C --> D[chunking.py<br/>header-aware,<br/>~350 tok, 15% overlap,<br/>code fences intact]
        D --> E[embeddings.py<br/>fastembed<br/>bge-small-en-v1.5]
        E --> F[(Chroma<br/>chroma_db/<br/>cosine)]
    end

    subgraph Query["Query pipeline (online: pipeline.py)"]
        Q[User question<br/>Streamlit UI] --> QE[embed query<br/>with bge prefix]
        QE --> DR[Dense top-20<br/>Chroma]
        Q --> BR[BM25 top-20<br/>code-aware tokenizer]
        F -.-> DR
        F -.->|all chunks at startup| BR
        DR --> RRF[Reciprocal Rank Fusion<br/>k = 60 -> top_k = 4]
        BR --> RRF
        DR --> G{Relevance gate<br/>best cosine >= 0.70?}
        G -- no --> R[Refuse:<br/>I couldn't find this<br/>in the Rust Book.]
        G -- yes --> P[llm.py prompt builder<br/>numbered context + strict rules]
        RRF --> P
        P --> O[Ollama /api/chat<br/>qwen2.5:0.5b, temp 0.1]
        O -->|stream| UI[Answer with citations<br/>+ sources panel]
        O -. unreachable .-> X[Extractive fallback<br/>best chunk, labelled]
        X --> UI
    end
```

**Workflow, ingestion (run once):**
1. `scripts/fetch_corpus.py` shallow-clones `rust-lang/book`, copies the 112 `src/*.md` files and the 669 listing files
   they include into `data/raw/`, and records the commit SHA in `data/corpus_manifest.json`.
2. `rag/ingest.py` cleans each page: it inlines `{{#include}}` / `{{#rustdoc_include}}` directives (anchored regions or
   line ranges only), removes HTML comments, images and `<Listing>` / `<span>` wrappers (keeping file names and captions
   as text), and derives metadata (`file`, `chapter_number`, `chapter_title`, `url`). `SUMMARY.md` provides the titles.
3. `rag/chunking.py` splits each page at headings (ignoring `#` lines inside code), then packs paragraphs and whole code
   blocks into chunks of about 350 estimated tokens with about 15% overlap, and prepends the heading path.
4. `rag/embeddings.py` embeds every chunk with `BAAI/bge-small-en-v1.5` (fastembed, ONNX, 384-d).
5. `rag/store.py` writes ids, texts, metadata and embeddings to a persistent Chroma collection using cosine distance.

**Workflow, per question:**
1. The question is embedded with the bge query prefix and searched in Chroma (dense top-20).
2. The question is tokenised with the code-aware tokenizer and scored with BM25 over all chunks (BM25 top-20).
3. Hybrid mode fuses both rankings with RRF, `score = sum 1/(60 + rank)`, and keeps the top 4.
4. Relevance gate: if the best dense cosine similarity is below 0.70, the pipeline refuses without calling the LLM.
5. Otherwise the 4 chunks are numbered `[1]..[4]` and placed in the prompt (section 7).
6. Ollama generates the answer, streamed to the UI. If Ollama is unreachable, the extractive fallback is shown.
7. The UI shows the answer, latency, and the sources panel.

## 12. Repository structure

Excluding `.venv`, `chroma_db`, `__pycache__`, `.pytest_cache` and `.git`. `data/raw/` holds 112 `.md` files and
`data/raw/listings/` holds 669 listing files (not listed individually).

```
rust-book-rag/  (repo root of github.com/Macenthius/ZaRAGreus)
├── .gitignore                      ignores .venv, chroma_db, __pycache__, .env, .pytest_cache
├── NOTICE.md                       corpus attribution and licence
├── README.md                       overview, setup (PowerShell + bash), results, limitations
├── REPORT_FACTS.md                 this fact sheet
├── config.py                       all tunables and paths (51 lines)
├── requirements.txt                pinned dependencies
├── app/
│   └── streamlit_app.py            Streamlit UI
├── data/
│   ├── corpus_manifest.json        source repo, commit, counts, fetch date, licence
│   └── raw/                        unmodified Rust Book .md files + listings/
├── docs/
│   ├── DEV_LOG.md                  per-phase log of decisions, problems and fixes
│   ├── architecture.md             Mermaid diagram + workflow
│   └── architecture.png            matplotlib rendering of the architecture
├── eval/
│   └── questions.json              40-question test set
├── rag/
│   ├── __init__.py                 package marker
│   ├── ingest.py                   load + clean markdown, resolve includes, metadata, corpus stats
│   ├── chunking.py                 header-aware chunker + chunk stats
│   ├── embeddings.py               fastembed wrapper (query prefix)
│   ├── store.py                    Chroma wrapper
│   ├── retrieval.py                tokenizer, dense, BM25, RRF, relevance gate
│   ├── llm.py                      prompt builder, Ollama client, extractive fallback
│   └── pipeline.py                 RAGPipeline.ask / ask_stream -> Answer
├── results/
│   ├── corpus_stats.json, chunk_stats.json, index_stats.json
│   ├── retrieval_metrics.json, retrieval_comparison.png
│   ├── threshold_tuning.json, threshold_sweep.png
│   ├── chunk_ablation.json
│   ├── answers_qwen2.5-0.5b.json, answer_metrics_qwen2.5-0.5b.json, eval_run_qwen2.5-0.5b.log, sample_outputs.md
│   ├── answers_qwen2.5-1.5b.json, answer_metrics_qwen2.5-1.5b.json, eval_run_qwen2.5-1.5b.log, sample_outputs_qwen2.5-1.5b.md
│   ├── llm_review.csv, llm_review_summary.json
│   ├── prompt_template.txt
│   ├── pytest_output.txt
│   └── streamlit_smoke_test.txt
├── scripts/
│   ├── fetch_corpus.py             clone book, copy pages + referenced listings, write manifest
│   ├── build_index.py              ingest -> chunk -> embed -> Chroma; writes stats
│   ├── tune_threshold.py           relevance-gate sweep
│   ├── evaluate.py                 retrieval + answer evaluation (--model, --retrieval-only)
│   ├── chunk_ablation.py           200/350/500-token comparison
│   ├── draw_architecture.py        renders docs/architecture.png
│   └── smoke_test_app.py           headless Streamlit AppTest
└── tests/
    ├── conftest.py                 adds project root to sys.path
    ├── test_chunking.py
    ├── test_ingest.py
    ├── test_pipeline.py
    └── test_retrieval.py
```

**Lines of Python (`wc -l`, including blank lines and comments):**

| Folder | Files | Lines |
|---|---|---|
| rag/ | 8 | 868 (chunking 240, ingest 185, llm 129, retrieval 124, pipeline 107, store 54, embeddings 28, __init__ 1) |
| scripts/ | 7 | 604 (evaluate 216, draw_architecture 82, fetch_corpus 81, tune_threshold 77, chunk_ablation 68, build_index 57, smoke_test_app 23) |
| app/ | 1 | 93 |
| tests/ | 5 | 211 (test_pipeline 62, test_chunking 59, test_ingest 59, test_retrieval 26, conftest 5) |
| config.py | 1 | 51 |
| **Total** | 22 | **1,827** |

## 13. Testing

`results/pytest_output.txt`: **18 passed in 6.43s**, 0 failed.

| File | Tests | Covers |
|---|---|---|
| test_chunking.py | 5 | code fences never split; `#` inside code not treated as headings; overlap between consecutive chunks; metadata complete and heading path prepended; oversized code block split and re-fenced |
| test_ingest.py | 5 | anchored `rustdoc_include` resolved (only the anchor region); full include and line-range include; missing include dropped; HTML comments / img / Listing / span cleaned with file names kept; metadata (chapter number, title, URL) |
| test_pipeline.py | 5 | stubbed LLM: prompt contains numbered context and question, latency keys; gate refuses without calling the LLM; LLM refusal detected; extractive fallback when the LLM is down (non-streaming and streaming) |
| test_retrieval.py | 3 | RRF ordering on a toy example (exact score 1/62 + 1/61); single-list RRF keeps order; tokenizer keeps `rc<refcell<t>>`, `&mut`, `vec<t>`, `std::collections` and drops stopwords |

Also: `scripts/smoke_test_app.py` runs the real Streamlit script headless (section 10).

## 14. Problems and fixes

From `docs/DEV_LOG.md` and the session:
1. **Ollama not installed at the start.** An automatic `winget` install was blocked by the environment's permission
   policy, so the author installed Ollama manually. Until then everything else was built, and the extractive fallback
   was verified live.
2. **Custom `<Listing>` tag:** the book source uses `<Listing number= file-name= caption=>` rather than only
   `<span class="filename">`. Handled by converting the tag's attributes to a text line.
3. **812-word chunk:** blockquotes use bare `>` lines as paragraph separators, so the "Stack and the Heap" box became
   one block. Fixed by treating `>` lines as breaks and splitting oversized prose blocks. Maximum chunk size fell to
   314 words.
4. **CRLF line endings broke a scripted patch** (a Python string replace did not match). It was redone with exact
   edits (session; not in DEV_LOG).
5. **Key fact did not match the book:** q10 "every possibility" was changed to "all possibilities" after a programmatic
   check against the chapter text, before any evaluation.
6. **Threshold overfitting:** the sweep picked 0.71 on a 0.0006 margin; 0.70 was configured instead (section 6).
7. **Chart / diagram layout:** the legend covered bars in `retrieval_comparison.png` and the architecture PNG clipped
   its last box. The plotting code was adjusted and the images regenerated (git history: "Add results, documentation
   and dev log").
8. **Ollama cold start:** the first test call took 99.9 s (about 35 s model load); warm calls took about 4.5 s
   (DEV_LOG).
9. **Push failures:** `git push` to `https://github.com/Macenthius/rust-book-rag.git` failed twice with
   "Repository not found". The remote was changed to `https://github.com/Macenthius/ZaRAGreus.git`, and the push
   succeeded.
10. **Ingest bug found during grading:** `<Listing>` captions containing `>` leak text (section 3). Documented, not fixed.

Git history (11 commits, oldest first): add config, requirements and corpus fetcher; add ingestion, chunking,
embeddings, store, retrieval and pipeline; add Streamlit app and pytest suite; add evaluation set, threshold tuning,
evaluation and ablation scripts; add results, documentation and dev log; add end-to-end evaluation results for 0.5b and
1.5b; add headless Streamlit smoke test; fill README results; add LLM-assisted review; document LLM-assisted review and
the Listing bug; record the author's spot-check.

## 15. Limitations (with evidence)

1. **Plain RRF hurts retrieval here:** hybrid MRR@10 0.879 vs dense 0.983. Example: q04 (gold first at rank 5 in hybrid,
   rank 1 in dense) and q08 (no gold chunk in the hybrid top 4; answer "A method is a function that takes a parameter
   and returns a value").
2. **The small LLM does not follow instructions:** citation rate 0.033 for both models (only q15 cites). The prompt's
   refusal rule never fired (`correct_refusals_by_llm` = 0 for both models).
3. **The small LLM hallucinates or distorts:** u10 got a Go program; q05 claims Rust "will automatically return a valid
   reference"; q25 describes iterator adapters instead of laziness; q29 says the loop prints "from 1 to 10" (`1..10`).
4. **Threshold tuned on the test set:** the 0.90 correct-refusal and 0.00 false-refusal rates are optimistic. u10 passed
   the gate at 0.7076 (margin 0.0076), and u02 was refused at 0.6854 (margin 0.0146).
5. **Small, self-written test set:** 40 questions; cargo, macros and async are not covered.
6. **Weak automatic metric:** key-fact coverage is lexical. q27 scored 0 although it explains Rc<T> shared ownership.
   The LLM-assisted review gives mean correct 0.5, lower than the 0.6 coverage.
7. **Review not human-graded:** `llm_review.csv` was graded by an LLM, with 4 of 12 rows spot-checked by the author.
8. **Ingest / chunk-boundary artefacts:** caption leakage in 26 listings (e.g. chunk `ch16-01-threads::004::3e0f5e`);
   reference-link definitions left in chunks; overlap starts chunks with `...`. In q01, chunk 2 ends mid-section at
   `> ### The Stack and the Heap`.
9. **Single document, English only:** the only corpus is the English Rust Book (`appendix-06-translation` lists
   translations, but they are not indexed).
10. **Latency:** about 2.8-3.1 s median generation on this laptop for 0.5b/1.5b. Cold model loads cost 11.5 s (1.5b
    first question) and up to 99.9 s (first-ever call).
11. **Approximate token counts:** tokens are estimated as words x 1.3, not counted with the LLM's tokenizer.

## 16. Future scope

1. Weighted RRF (or dense-only) plus a cross-encoder reranker such as bge-reranker, aimed at q04/q08-type retrieval
   failures.
2. A larger LLM, or post-hoc citation attribution (match answer sentences to chunks), to fix the 0.033 citation rate
   and enforce refusals.
3. A larger, independently written test set with held-out threshold tuning, covering cargo, macros and async.
4. Human grading at scale (or several LLM judges with agreement checks) alongside key-fact coverage.
5. Fix the `<Listing>` caption regex, strip reference-link definitions, count tokens with a real tokenizer, then rebuild
   and re-evaluate. Optionally add the Rust Reference and std docs as extra corpora.

## 17. References

1. Steve Klabnik, Carol Nichols, Chris Krycho, with contributions from the Rust Community. *The Rust Programming
   Language*. https://doc.rust-lang.org/book/ ; source https://github.com/rust-lang/book (commit
   `c976903459e37407cfa6964530ea3469957b3549`), MIT OR Apache-2.0.
2. BAAI bge-small-en-v1.5 model card: https://huggingface.co/BAAI/bge-small-en-v1.5
3. Chroma: https://www.trychroma.com/ , https://github.com/chroma-core/chroma
4. rank_bm25: https://github.com/dorianbrown/rank_bm25
5. fastembed: https://github.com/qdrant/fastembed
6. Ollama: https://ollama.com/ , https://github.com/ollama/ollama
7. Qwen2.5: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct , https://ollama.com/library/qwen2.5
8. Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel,
   T., Riedel, S., Kiela, D. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS 2020.
   https://arxiv.org/abs/2005.11401
9. Cormack, G. V., Clarke, C. L. A., Büttcher, S. (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual
   Rank Learning Methods*. SIGIR 2009.
10. Streamlit: https://streamlit.io/

## 18. Individual contribution notes (sole author)

- **config.py:** central configuration of paths, chunking, embedding, retrieval, gate and LLM parameters (env-var
  overrides for the Ollama URL and model).
- **scripts/fetch_corpus.py:** shallow clone of the book, copying of pages and only the referenced listings, manifest
  with commit SHA.
- **rag/ingest.py:** mdBook include resolution (anchors and line ranges), HTML/Listing cleaning, chapter metadata and
  URLs, corpus statistics.
- **rag/chunking.py:** header-aware sectioning that ignores code-fence headings, block splitting with intact code fences,
  greedy packing with block-level overlap, oversized code/prose splitting, tiny-chunk merging, metadata and stats.
- **rag/embeddings.py / rag/store.py:** fastembed wrapper with the bge query prefix; Chroma persistent cosine store with
  idempotent reset.
- **rag/retrieval.py:** Rust-aware BM25 tokenizer, dense and BM25 retrievers, RRF fusion, relevance gate, per-hit score
  reporting.
- **rag/llm.py:** grounded prompt, Ollama HTTP client (streaming and non-streaming), labelled extractive fallback.
- **rag/pipeline.py:** `RAGPipeline.ask` / `ask_stream` with latency breakdown and refusal detection.
- **scripts/build_index.py, tune_threshold.py, evaluate.py, chunk_ablation.py, draw_architecture.py,
  smoke_test_app.py:** index build with stats; threshold sweep and plot; retrieval and end-to-end evaluation with JSON,
  Markdown and CSV outputs; chunk-size ablation; architecture PNG; headless UI test.
- **app/streamlit_app.py:** UI with streaming, sources panel, sidebar controls, Ollama status, refusal display and
  example questions.
- **eval/questions.json:** 40-question test set, with key facts verified against the chapter text.
- **tests/:** 18 pytest tests.
- **docs/:** README, architecture (Mermaid + PNG), DEV_LOG, NOTICE.

(Implementation was carried out with Claude Code as an AI coding assistant. Report it in line with your course's
AI-use policy.)

---

## Checks not completed / inconsistencies noticed

**Not completed**
- Ollama GPU use is based on a live `/api/ps` reading during the session, not on a stored file. At the time of writing
  no model was loaded (`/api/ps` returned an empty list), so it could not be re-confirmed.
- Total wall-clock time of each evaluation run is `NOT AVAILABLE` from files, because the logs have no timestamps. The
  "under 3 minutes" figure for the 1.5b run in DEV_LOG comes from the session, not a file.
- No screenshots exist yet (section 10 lists the ones to take).
- The identity of the fourth spot-checked row is `NOT AVAILABLE` (not provided).

**Inconsistencies**
1. `results/threshold_tuning.json` says `"chosen_threshold": 0.71`, but `config.py` uses `0.70`. The override is
   explained in DEV_LOG and README, not in the JSON.
2. The original brief named the repo `rust-book-rag`; the code lives at `github.com/Macenthius/ZaRAGreus`, and the
   local folder is `ZaRAGreus/rust-book-rag`.
3. `scripts/evaluate.py` now writes ungraded samples to `results/review_sample.csv`, but that file does not exist,
   because the recorded run wrote `manual_review.csv`, which was later renamed to `llm_review.csv`.
4. The brief asked for a human "manual review"; what exists is an LLM-assisted review with an author spot-check of 4
   rows.
5. The brief's topic list included cargo, macros and async; the test set has no questions on them.
6. `index_stats.json` total build time is 196.5 s; README and DEV_LOG round it to 197 s. The brief asked for no
   rounding, so use 196.5 in the report.
7. The manifest `total_words` (182,303) counts raw markdown before includes are inlined; `corpus_stats.json`
   `words_after_cleaning` (201,287) counts after. Both are correct, but they measure different things.
8. README/DEV_LOG round some figures (e.g. "89 ms", "3,042 ms", "0.42"); the exact stored values are 89.2, 3042.0 and
   0.417.
9. `requirements.txt` pins matplotlib and numpy, which the brief did not list, but does not pin `onnxruntime` (installed
   as a fastembed dependency).
10. **Fixed since this sheet was written:** README and DEV_LOG said u10 passed the gate by 0.0024. The correct margin,
    0.7076 - 0.70 = **0.0076**, is now in both files (commit `4703760`). The 0.0006 gap between u10 (0.7076) and
    q10 (0.7082) was always stated correctly.
