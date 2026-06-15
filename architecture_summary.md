# System Architecture Summary: Finance RAG

This document provides a factual description of the system architecture for the Finance RAG project, detailing the ingestion pipeline, database storage layout, and query orchestration workflow.

---

## 1. Ingestion & Preprocessing Pipeline

The ingestion pipeline converts raw OCR'd financial reports in `.txt` format into structured vector and relational data stored in DuckDB and Qdrant.

### Document Scanning & Processing Flow
1. **Scanning**: The main entry point is the Prefect flow in [prefect_ingestion_flow.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/flows/prefect_ingestion_flow.py). The task `scan_ocr_files` searches the raw OCR directory (`data/A32`) recursively for files matching the pattern `**/*_extracted.txt`.
2. **Parsing**: For each file, `ingest_file` instantiates the `FinancialReportParser` in [parser.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/ingestion/parser.py) to read and parse the text content.
3. **DuckDB Ingestion**: The parsed document metadata and chunks are stored locally in DuckDB via `DuckDBStore` in [store.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/ingestion/store.py).
4. **Vector Sync**: The chunk embeddings and their corresponding metadata payloads are synced to Qdrant Cloud via `QdrantSync` in [vector_sync.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/ingestion/vector_sync.py).

### Chunking Strategy
The splitting and chunking logic is implemented in the `FinancialReportParser.parse_file` method:
- **Page Splitting**: The document content is split into pages using the regular expression pattern `=====\s*PAGE\s+(\d+)\s*=====`. If no markers exist, the entire document is treated as page 1.
- **Table Extraction**: Within each page, HTML tables are extracted using regex:
  ```python
  tables = re.findall(r"(<table>.*?</table>)", page_text, re.DOTALL)
  ```
  These are treated as distinct chunks with a `chunk_type` of `"table"`.
- **Text Chunking**: The page content is cleaned by substituting tables with a `[TABLE_PLACEHOLDER]`. The remaining text is split using a sliding character window:
  - **Chunk Size**: `800` characters
  - **Overlap**: `150` characters
  - **Logic**: The ending boundary of each window is adjusted to align with the next space character (within `30` characters of the target size) to avoid splitting words. Only non-empty strings that do not equal the placeholder are chunked.

### Metadata Extraction
Metadata is structured using Pydantic models defined in [models.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/schemas/models.py):

*   **Document-level Metadata (`DocumentSchema`)**:
    *   `doc_id`: Unique document ID (UUIDv4)
    *   `file_name`: Original file name (e.g., `BCTC 2018_extracted.txt`)
    *   `company_id`: Company code (defaults to `"A32"`)
    *   `fiscal_year`: Extracted from the filepath using regex `\b(20\d{2})\b`
    *   `report_type`: Report type (defaults to `"Kiemtoan"`)
    *   `raw_file_path`: Absolute local path to the raw `.txt` file
    *   `total_pages`: Total pages parsed
    *   `total_chunks`: Total chunks generated
*   **Chunk-level Metadata (`ChunkSchema`)**:
    *   `chunk_id`: Unique chunk ID (UUIDv5 DNS derived from `f"{doc_id}_page_{page_num}_table_{t_idx}"` for tables or `f"{doc_id}_page_{page_num}_text_{start}"` for text)
    *   `doc_id`: UUIDv4 string linking to the parent document
    *   `company_id`: Company code (`"A32"`)
    *   `fiscal_year`: Fiscal year
    *   `report_type`: Report type (`"Kiemtoan"`)
    *   `page_num`: 1-based page index
    *   `chunk_index`: Sequence index within the document
    *   `text_content`: Text string or HTML table content
    *   `chunk_type`: Type of chunk (`"text"` or `"table"`)
    *   `extracted_facts`: Extracted key numbers or metrics formatted as semicolon-separated lists. Extracted in parallel using `gpt-5.4-mini` (configured under `PLANNER_MODEL`). This extraction runs on all text chunks containing digits and on table chunks shorter than 2000 characters.
    *   `metadata`: Custom dictionary (contains `{"table_index": t_idx}` for table chunks, and `{}` for text chunks)

### Embedding Model
- **Model Name**: FPT Cloud's `Vietnamese_Embedding` (configured via `FPT_EMBEDDING_MODEL` which defaults to `"Vietnamese_Embedding"`).
- **Dimension Size**: `1024` dimensions (with `COSINE` distance configuration in Qdrant).
- **Prefix Template**: Before embedding, a prefix is prepended to the chunk text:
  ```python
  f"Báo cáo tài chính năm {c.fiscal_year} trang {c.page_num}: {c.text_content}"
  ```
- **Execution**: Managed by the custom wrapper class `FPTCloudEmbedding` (inheriting from LlamaIndex's `BaseEmbedding`) using a batch size of `10`.

---

## 2. Database Storage Architecture

The architecture maintains a dual-database model: DuckDB for metadata/relational search and Qdrant for vector retrieval.

### DuckDB (Metadata & Structured Data)
Initialized locally inside the file designated by `LOCAL_DB_PATH` (defaults to `data/processed/rag_report.duckdb`). It contains two main tables:

#### Table 1: `documents`
| Column Name | Data Type | Key Constraints | Description |
| :--- | :--- | :--- | :--- |
| `doc_id` | `VARCHAR` | `PRIMARY KEY` | Unique UUIDv4 identifier of the document |
| `file_name` | `VARCHAR` | | Name of the parsed file |
| `company_id` | `VARCHAR` | | Company code (e.g. `"A32"`) |
| `fiscal_year` | `INTEGER` | | Financial year of the report |
| `report_type` | `VARCHAR` | | Report type (e.g. `"Kiemtoan"`) |
| `raw_file_path` | `VARCHAR` | | Absolute local file system path |
| `total_pages` | `INTEGER` | | Count of pages |
| `total_chunks` | `INTEGER` | | Count of chunks |

#### Table 2: `chunks`
| Column Name | Data Type | Key Constraints | Description |
| :--- | :--- | :--- | :--- |
| `chunk_id` | `VARCHAR` | `PRIMARY KEY` | Unique UUIDv5 identifier of the chunk |
| `doc_id` | `VARCHAR` | | Foreign key reference to document `doc_id` |
| `company_id` | `VARCHAR` | | Company code |
| `fiscal_year` | `INTEGER` | | Financial year of the report |
| `report_type` | `VARCHAR` | | Report type |
| `page_num` | `INTEGER` | | 1-based page number |
| `chunk_index` | `INTEGER` | | Chunk sequence index in the document |
| `text_content` | `VARCHAR` | | Raw text string or HTML code |
| `chunk_type` | `VARCHAR` | | Type identifier (`"text"` or `"table"`) |
| `extracted_facts` | `VARCHAR` | | Semicolon-separated lists of LLM extracted facts |
| `metadata` | `VARCHAR` | | JSON-serialized dictionary string |

### Qdrant (Vector Storage)
- **Collection Name**: `financial_ocr_chunks` (configured via `settings.QDRANT_COLLECTION`).
- **Vector Dimension**: `1024` dimensions utilizing `COSINE` distance metrics.
- **Index Optimization**: Explicit payload indices are created on `fiscal_year` (`PayloadSchemaType.INTEGER`) and `company_id` (`PayloadSchemaType.KEYWORD`) to support optimized pre-filtering.
- **Payload Structure**:
  ```json
  {
    "doc_id": "string (UUIDv4)",
    "company_id": "string",
    "fiscal_year": "integer",
    "report_type": "string",
    "page_num": "integer",
    "chunk_index": "integer",
    "text_content": "string",
    "chunk_type": "string",
    "extracted_facts": "string",
    "table_index": "integer (only present if chunk_type is 'table')"
  }
  ```

### Linkage & Mapping Mechanism
The correlation between DuckDB and Qdrant is maintained via the `chunk_id` field:
- A stable chunk-level UUIDv5 is generated during parsing using namespace DNS and a deterministic naming pattern (`f"{doc_id}_page_{page_num}_[text/table]_{offset}"`).
- In DuckDB, this is saved as the primary key `chunk_id` in the `chunks` table.
- In Qdrant, this same string UUID is assigned as the point's unique ID (`PointStruct(id=c.chunk_id, ...)`).
- When retrieving or synchronizing, the application queries the database or vector index using this unique ID to fetch identical text content or perform deletion.

---

## 3. LangGraph Workflow (Control Flow & State)

The runtime retrieval and answer generation pipeline is orchestrated using LangGraph in [graph.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/query/graph.py).

```mermaid
graph TD
    START([START]) --> plan_node[plan_node]
    
    plan_node --> route_planning{route_after_planning}
    route_planning -- abstain=True --> abstain_node[abstain_node]
    route_planning -- abstain=False --> retrieve_node[retrieve_node]
    
    retrieve_node --> route_retrieval{route_after_retrieval}
    route_retrieval -- empty context --> abstain_node
    route_retrieval -- has context --> rerank_node[rerank_node]
    
    rerank_node --> route_reranking{route_after_reranking}
    route_reranking -- empty reranked --> abstain_node
    route_reranking -- has reranked --> generate_node[generate_node]
    
    generate_node --> END([END])
    abstain_node --> END
```

### Graph State
The graph execution state is represented by the Python `TypedDict` schema `GraphState`:
```python
class GraphState(TypedDict):
    query: str                       # Original user question
    fiscal_year: Optional[int]       # Target year extracted by the planner (None if multi-year)
    sub_questions: List[str]         # Search sub-questions derived from the main query
    retrieved_contexts: List[Dict[str, Any]] # Deduplicated and merged chunks retrieved from search
    reranked_contexts: List[Dict[str, Any]]  # Page-expanded chunks sorted by rerank relevance score
    answer: str                      # Final answer text generated or refusal message
    abstain: bool                    # Flag indicating if the pipeline should refuse/abstain
    is_multi_year: bool              # Flag representing if query targets multiple fiscal years
    analysis_years: List[int]        # List of years involved in the query
```

### Graph Nodes
The graph comprises five functional nodes:

#### 1. `plan_node`
- **Input**: `GraphState` containing the raw user `"query"`.
- **Internal Action**: Invokes `QueryPlanner.plan_query` (in [planner.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/query/planner.py)) using `gpt-5.4-mini`. The planner returns a `QueryPlan` JSON schema specifying:
  - The primary target year `fiscal_year`.
  - A list of `sub_questions` (1 to 3 search phrases).
  - The `abstain` flag (set to `True` if the query specifically and solely targets the year 2022, as no report is available).
  - The `is_multi_year` boolean flag.
  - A list of `analysis_years`.
  - **Programmatic Fallbacks**: 
    - If "2022" is mentioned but other years are also present (multi-year), `abstain` is forced to `False`.
    - If no year is specified and it's a general question, the planner defaults to querying all years: `[2017, 2018, 2019, 2020, 2021, 2023, 2024, 2025]`.
- **Output**: State updated with `fiscal_year`, `sub_questions`, `abstain`, `is_multi_year`, and `analysis_years`.

#### 2. `retrieve_node`
- **Input**: `GraphState` with `"sub_questions"`, `"fiscal_year"`, `"is_multi_year"`, and `"analysis_years"`.
- **Internal Action**: Iterates through sub-questions and target years, invoking `HybridRetriever.retrieve_hybrid_rrf` (in [retriever.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/query/retriever.py)). 
  - Combines Qdrant Dense Vector Search (via FPT Vietnamese query embedding) and DuckDB Keyword Search (using SQL `ILIKE`) using Reciprocal Rank Fusion (RRF).
  - Chunks retrieved multiple times accumulate their RRF scores.
  - For multi-year requests, it retrieves and groups chunks by year, selecting the top 8 scoring chunks per year to balance contexts across the queried timeline.
- **Output**: State updated with `"retrieved_contexts"`.

#### 3. `rerank_node`
- **Input**: `GraphState` with `"retrieved_contexts"`, `"query"`, `"is_multi_year"`.
- **Internal Action**: 
  - Takes the top retrieved chunks (up to `80` if multi-year, `40` if single year) and scores them against the query using `FPTCloudReranker` (in [reranker.py](file:///d:/Trường Đại Học Công Thương/Năm 3_HUIT/Học kỳ 6/NLP_10-k/Finance_Report_RAG-main/src/rag_report/query/reranker.py)) using the `bge-reranker-v2-m3` model.
  - Filters out any context with a score below `min_score` (`0.35`).
  - From the filtered results, it selects the top N (`28` if multi-year, `10` if single year) and extracts unique `(fiscal_year, page_num)` pairs.
  - **Page Sibling Expansion**: Queries DuckDB to fetch *all* chunks (sorted by `chunk_index`) belonging to those unique pages. This reconstructs the original layout of the relevant document pages.
- **Output**: State updated with `"reranked_contexts"` containing the expanded pages.

#### 4. `abstain_node`
- **Input**: `GraphState`.
- **Internal Action**: Sets the standard refusal message.
- **Output**: State updated with `"answer"` set to `"Không tìm thấy số liệu để trả lời"` and `"abstain"` set to `True`.

#### 5. `generate_node`
- **Input**: `GraphState` with `"reranked_contexts"` and `"query"`.
- **Internal Action**: 
  - Validates quality thresholds: if `reranked_contexts` has fewer than `ABSTAIN_MIN_CONTEXTS` (1) chunk or if the maximum rerank score is less than `ABSTAIN_MIN_RERANK_SCORE` (0.20), it routes the state to the `abstain_node`.
  - Compiles the context strings and invokes `REPORT_MODEL` (`deepseek-v4-pro`) to write a detailed response in Vietnamese, requiring source citations formatted as `[BCTC <year>, trang <page_num>]`.
  - Performs a safety check on the output: if it is short (< 80 characters) and contains refusal keywords, it is overridden to the standard response: `"Không tìm thấy số liệu để trả lời"`.
- **Output**: State updated with the final `"answer"`.

### Edges & Routing Logic

The graph uses the following conditional routing logic:

1.  **After Planning (`route_after_planning`)**:
    *   If `state["abstain"]` is `True`, route to `abstain_node`.
    *   Otherwise, route to `retrieve_node`.
2.  **After Retrieval (`route_after_retrieval`)**:
    *   If `state["retrieved_contexts"]` is empty, route to `abstain_node`.
    *   Otherwise, route to `rerank_node`.
3.  **After Reranking (`route_after_reranking`)**:
    *   If `state["reranked_contexts"]` is empty, route to `abstain_node`.
    *   Otherwise, route to `generate_node`.
