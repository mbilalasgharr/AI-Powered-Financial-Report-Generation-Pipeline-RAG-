# AI-Powered Financial Report Generation Pipeline (RAG)

An automated Retrieval-Augmented Generation (RAG) pipeline built in n8n. This workflow monitors a Google Sheet tracking financial earnings files, downloads company reports from Google Drive, ingests and vectorizes them into Pinecone, and utilizes an advanced OpenAI AI Agent to generate deep financial reports saved directly as Google Docs.

##  Workflow Architecture

The automation is split into two synchronized phases:

### 1. Data Ingestion & Vectorization
* **Trigger:** Fetches list of tracking files from a **Google Sheet** node (`List Of Files To Load`).
* **Looping & Download:** Iterates through each record via a **Loop Over Items** node to download raw PDF files from **Google Drive**.
* **Text Extraction:** Bypasses background binary limitations by stripping text out natively via an **Extract from File** node.
* **Chunking & Embedding:** Utilizes a **Recursive Character Text Splitter** to chunk the content, converts data into high-density vectors via **Embeddings Google Gemini**, and upserts them cleanly into a **Pinecone Vector Store**.

### 2. Retrieval-Augmented Generation (AI Agent)
* **Execution:** Once ingestion completes, the loop fires the **AI Agent** branch.
* **Context Retrieval:** The agent uses a **Vector Store Tool** to query the Pinecone index dynamically, fetching specific contextual data matching the exact company name pulled via active expressions (`{{ $('List Of Files To Load').first().json.Company }}`).
* **Model Layer:** Handled by an advanced **OpenAI Chat Model**.
* **Report Delivery:** The agent actively invokes the **Create a document in Google Docs** tool to output a clean, formatted Markdown report in your workspace automatically.

---

##  Prerequisites & Setup

### 1. External Credentials Needed
To deploy this workflow, you must link your own accounts inside your n8n credentials manager:
* **OpenAI API Key** (For the core Chat Agent)
* **Google Cloud Console Credentials** (With `Google Drive API` and `Google Docs API` enabled)
* **Google Gemini API Key** (For generating data embeddings)
* **Pinecone API Key** (Vector Database host)

### 2. Pinecone Index Requirement
Ensure your target Pinecone index matches the embedding model dimensionality layer:
* **Metric:** `Cosine`
* **Dimensions:** `3072` (If utilizing newer standard Gemini embedding models)

---

## Installation

1. Download the `workflow.json` file from this repository.
2. Open your local or self-hosted **n8n instance**.
3. Click on **Workflow Settings (⚙️)** in the top right corner or the main menu and select **Import from File**.
4. Upload the `workflow.json` file to instantly map the layout canvas.
5. Re-authenticate your credential slots, configure your source Google Sheet ID, and run the pipeline!