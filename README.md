# RAG-Python-Agentic-AI

A small example repository demonstrating Retrieval-Augmented Generation (RAG) using LangChain-style agents, document indexing, and OpenAI embeddings. This project shows how to create a local Chroma vector store from text files and query it using an agentic approach.

**Features**
- Simple scripts to ingest documents, build a Chroma DB, compare embeddings, and run query agents.
- Uses OpenAI embeddings (API key required) and local text files under `data/`.

**Prerequisites**
- Python 3.8 or newer
- An OpenAI API key with access to the embeddings models
- Windows, macOS or Linux (examples below use Windows shells where noted)

**Quick setup**
1. Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate    # Windows (cmd/powershell)
# source .venv/bin/activate  # macOS / Linux
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Set your OpenAI API key in the environment:

Windows (PowerShell):

```powershell
$env:OPENAI_API_KEY = "sk-..."
```

Windows (cmd):

```cmd
set OPENAI_API_KEY=sk-...
```

macOS / Linux:

```bash
export OPENAI_API_KEY="sk-..."
```

**Data layout**
- Documents live in `data/` (example: `data/books/alice_in_wonderland.md`). Add more text files or folders; `create_database.py` will ingest files found in the configured data folder.

**Common tasks / Usage**

- Build the Chroma vector database (ingest and embed documents):

```bash
python create_database.py
```

If the script supports a data path argument, you can pass a directory, e.g.:

```bash
python create_database.py --data-dir data/books
```

- Query the database directly (single question example):

```bash
python query_data.py "How many chapters are in Alice in Wonderland?"
```

- Run the agent(s) / conversational loop:

```bash
python agents.py
```

- Run the LangChain-style agent example:

```bash
python langchain_agent.py
```

- Compare embeddings or run utility scripts:

```bash
python compare_embeddings.py
```

**Notes & configuration**
- The project expects `OPENAI_API_KEY` to be set. If not set, the scripts will fail when calling the OpenAI API.
- See `requirements.txt` and `setup.py` for dependency details and packaging.
- You can add more documents by placing `.md` or `.txt` files under `data/` and re-running `create_database.py` to rebuild the index.

**Troubleshooting**
- OpenAI authentication errors: verify your `OPENAI_API_KEY` and network access.
- Missing packages: re-run `pip install -r requirements.txt` inside the activated virtualenv.

**Development & Contributing**
- Feel free to open issues or submit PRs. Keep changes small and focused.

**License**
- This repository does not include a license file by default. Add a `LICENSE` if you plan to publish with a specific license.

---

If you'd like, I can also:

- Add CLI argument parsing to the scripts for clearer usage examples.
- Add a small example script that runs a short end-to-end demo.

README updated in this repo. See [README.md](README.md) for the file you can open locally.

