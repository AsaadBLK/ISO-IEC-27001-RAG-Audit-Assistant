# ISO/IEC 27001 RAG Audit Assistant

A single-cell, privacy-first **Retrieval-Augmented Generation (RAG) Compliance Audit Assistant** designed for **ISO/IEC 27001:2022** and **ISO/IEC 27002:2022** audits. Built to run seamlessly on **Google Colab** or **Kaggle** (with T4 GPU acceleration), it indexes your local or Google Drive audit repository and provides strictly evidence-based, cited answers in **English** and **French**.

---

## Key Features

* **Zero-Hallucination Audit Guardrails:** Enforces strict context-only answering with mandatory inline citations (`[1]`, `[2]`), flags contradictions between policies, distinguishes *documented policy* from *implementation evidence*, and checks for outdated ISO 27001:2013 references.
* **Multilingual Support (EN / FR):** Automatically detects the query language and responds in the same language, preserving technical ISO/Audit terminology.
* **Hybrid Retrieval + Reranking:** Combines dense semantic search (`intfloat/multilingual-e5-base`), BM25 lexical matching, cross-lingual query expansion, and cross-encoder reranking (`BAAI/bge-reranker-v2-m3`).
* **Multi-Format Document Ingestion & OCR:** Parses `.pdf`, `.docx`, `.xlsx`, `.pptx`, `.txt`, `.md`, `.csv`, and image files (`.png`, `.jpg`, `.tiff`, etc.). Automatically runs **Tesseract OCR** (`eng+fra+ara+chi_sim`) on scanned PDFs and images embedded inside Word documents.
* **100% Local & Private Execution (Optional Cloud LLM):** Runs `Qwen/Qwen2.5-7B-Instruct` in 4-bit quantization (~5.5 GB VRAM) directly on a free T4 GPU so sensitive audit documents never leave the notebook. Optionally supports `gemini-3.5-flash-lite` via API key.
* **Incremental Indexing & Drive Backup:** Tracks file MD5 hashes in `manifest.json` to skip already-indexed files on re-runs and periodically backs up the local ChromaDB vector store to Google Drive.

---

## Repository & Folder Structure

When uploading this project to GitHub, organize your repository and Google Drive/Kaggle directories as follows:

 
iso27001-rag-audit-assistant/          # Recommended GitHub Repository Name
├── iso27001_rag_audit_assistant.ipynb # Main single-cell notebook (or .py script)
├── README.md                          # Project documentation
└── requirements.txt                   # Optional dependency reference

 

### Expected Data Directory Structure (Google Drive / Kaggle / Local)

By default, the notebook looks for your audit documentation inside the **`iso27001`** folder:

* **Google Colab:** `/content/drive/MyDrive/AsaadHQ/iso27001/`
* Base directory (`DRIVE_BASE_DIR`): `/content/drive/MyDrive/AsaadHQ`
* Documents subfolder (`DOCS_SUBFOLDER`): `iso27001`
* Vector index backup path: `/content/drive/MyDrive/AsaadHQ/index/iso27001/`


* **Kaggle:** `/kaggle/input/iso27001/`
* Dataset folder (`KAGGLE_DOCS_DIR`): `/kaggle/input/iso27001`


* **Local Execution:** `./iso27001/`

 
AsaadHQ/
├── iso27001/                          # <-- Place all your audit documents here (DOCS_SUBFOLDER)
│   ├── Policies/
│   │   ├── Access_Control_Policy.pdf
│   │   └── Information_Security_Policy.docx
│   ├── Procedures/
│   └── Evidence_Logs/
└── index/
    └── iso27001/                      # <-- Auto-generated ChromaDB backup folder

 

---

## Quick Start

### 1. Google Colab (Recommended)

1. Upload the notebook to Google Colab.
2. Enable GPU acceleration: **Runtime > Change runtime type > T4 GPU**.
3. Create the folder `AsaadHQ/iso27001` in your **Google Drive** and upload your ISMS policies, procedures, SoA, and audit evidence.
4. Run the cell. Grant Google Drive access when prompted.
5. Once loaded, click the generated public Gradio link (`https://....gradio.live`) to open the audit interface.

### 2. Kaggle

1. Create a private Kaggle Dataset named **`iso27001`** containing your audit documents and attach it to your notebook (mounts at `/kaggle/input/iso27001`).
2. Enable GPU acceleration: **Settings > Accelerator > GPU T4 x2** (or **GPU T4**).
3. Run the cell and open the Gradio interface URL.

---

## Configuration Reference

All parameters can be customized in **Section 0 (`CONFIGURATION`)** at the top of the script:

| Parameter | Default Value | Description |
| --- | --- | --- |
| `PROJECT_NAME` | `"iso27001"` | Name of the ChromaDB collection and index folder. |
| `DRIVE_BASE_DIR` | `"/content/drive/MyDrive/AsaadHQ"` | Root workspace path in Google Drive. |
| `DOCS_SUBFOLDER` | `"iso27001"` | Target folder name holding your audit documents. |
| `KAGGLE_DOCS_DIR` | `"/kaggle/input/iso27001"` | Input dataset directory when running on Kaggle. |
| `EXCLUDE_DIRS` | `[]` | List of subfolder names to skip during indexing. |
| `OCR_ENABLED` | `True` | Enables Tesseract OCR for scanned PDFs and embedded `.docx` images. |
| `OCR_LANGS` | `"eng+fra+ara+chi_sim"` | Tesseract language packs to install and use. |
| `EMBEDDING_MODEL` | `"intfloat/multilingual-e5-base"` | Dense multilingual embedding model. |
| `RERANKER_MODEL` | `"BAAI/bge-reranker-v2-m3"` | Cross-encoder reranker for retrieved chunks. |
| `LLM_PROVIDER` | `"local"` | Use `"local"` (Qwen 2.5 7B) or `"gemini"` (`GEMINI_API_KEY` secret). |
| `LOCAL_MODEL` | `"Qwen/Qwen2.5-7B-Instruct"` | Hugging Face model ID for local inference. |
| `LOAD_IN_4BIT` | `True` | Quantizes the local 7B model to fit comfortably in T4 VRAM (~5.5 GB). |
| `INDEX_IN_BACKGROUND` | `True` | Launches the UI immediately while indexing files in a background thread. |

---

## Dependencies

The script automatically installs missing packages at runtime:

* **Vector Store & Search:** `chromadb`, `rank_bm25`, `sentence-transformers`
* **LLM & Acceleration:** `transformers`, `accelerate`, `bitsandbytes`, `torch`, `google-genai` (optional)
* **Document Parsing & OCR:** `pymupdf`, `python-docx`, `openpyxl`, `python-pptx`, `pytesseract`, `pillow`, `tesseract-ocr`
* **UI & Utilities:** `gradio`, `pandas`
