# EduRAG

## Účel
Dvojjazyčný (čeština/angličtina) RAG systém pro výuku na 1. stupni ZŠ (ročníky 1–3).
Go sbírá a čistí data (Wikipedia dump, Usenet), Python dělá embeddingy a obsluhuje dotazy; vše lokálně přes Ollama.

## Build a test
```bash
make setup            # Python závislosti + model do Ollamy
make test-go          # Go unit testy
make test-python      # pytest (python/tests)
make test-all         # obojí
make pipeline         # download-wiki → process → embed → serve
make serve            # RAG server na :8080 (make test = smoke dotaz, server musí běžet)
docker-compose up     # Ollama + RAG server
```
Všechny cíle (stahování, filtr, překlad, embedding): `docs/prikazy.md`.

## Mapa
- `cmd/downloader/` — stahování Wikipedie (do `wiki_<lang>.db`) a Usenetu; `cmd/wiki-filter/` — SQL filtr → `rag_edu.db`; `cmd/processor/` — export do JSONL.
- `internal/` — `wiki/` (stream bzip2 XML), `nntp/`, `storage/` (SQLite: `db.go`, `wiki_db.go`), `pipeline/` (čištění, chunking).
- `python/` — `embedder/embed.py`, `rag/server.py` (FastAPI), `translator/translate.py`, `tests/`.
- `.devcontainer/` — devcontainer + proxy `lunaroute`; `Prompts/` — plány oprav.

## Invarianty
- Go dělá data (I/O, streaming), Python veškerou ML inferenci; mezi vrstvami proudí JSONL.
- Lokálně první: žádná externí API, LLM jen přes Ollamu.
- Jeden embedding model `intfloat/multilingual-e5-large` pro češtinu i angličtinu (E5 prefixy řeší `embed.py`).
- Deduplikace dvakrát: SHA256 v SQLite a znovu při vkládání do ChromaDB.
- Wikipedia je dvoufázová: nejdřív celý dump do `wiki_<lang>.db`, téma se pak filtruje SQL; filtr nikdy nepatří do parseru.
- SQLite běží v DELETE journal módu s `SetMaxOpenConns(1)` (WAL/shm mutex deadlock na macOS u wiki DB).
- Chunking 1500 znaků, překryv 150.

## Kam dál
- `docs/architektura.md` — datový tok, vrstvy, API, schéma dokumentu, designová rozhodnutí.
- `docs/prikazy.md` — všechny make cíle.
- `README.md`, `Prompts/` (parser Wikipedie, devcontainer).
