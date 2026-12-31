# Architektura EduRAG

Dvojjazyčný (CS/EN) RAG systém pro 1. stupeň ZŠ (ročníky 1–3). Pipeline je rozdělená: Go (příjem dat), Python (ML, embeddingy, obsluha).

## Datový tok
```
Zdroje (Wikipedia XML, Usenet NNTP)
    ↓  [Go]
cmd/downloader/main.go      → internal/wiki, internal/nntp
    ↓
internal/storage/db.go      → data/rag_edu.db (SQLite, deduplikace SHA256)
    ↓
cmd/processor/main.go       → data/processed/documents.jsonl
    ↓  [Python]
python/translator/          → data/processed/documents_cs.jsonl  (volitelně)
python/embedder/embed.py    → data/chromadb/  (ChromaDB)
python/rag/server.py        → FastAPI na :8080
```
Wikipedie jde dvoufázově: `downloader` uloží surové články do `data/wiki_<lang>.db` (`internal/storage/wiki_db.go`), `cmd/wiki-filter` z nich SQL dotazem (`--topics` nebo `--where`) vybere témata, vyčistí je (`wiki.CleanWikitext`), nařeže (`pipeline.ChunkText`) a uloží do `rag_edu.db`.

## Go vrstva (`internal/`)
- `pipeline/processor.go` — čištění textu, chunking (1500 znaků, překryv 150), detekce jazyka.
- `storage/db.go` — SQLite, hash deduplikace, stav pro obnovitelné stahování, export JSONL; `wiki_db.go` — surové články.
- `wiki/downloader.go` — streamuje bzip2 XML dump (`lbzip2` s fallbackem na `bzip2`, `sanitizeReader` nahrazuje HTML entity, které `encoding/xml` nezná).
- `nntp/client.go` — NNTP klient (TLS/plain) s obnovením.

## Python vrstva (`python/`)
- `rag/server.py` — FastAPI; přijme český dotaz, spustí LangChain RAG řetěz, vrátí odpověď a zdroje. Embedding `intfloat/multilingual-e5-large`, LLM přes Ollamu (llama3.2/mistral/qwen2.5), teplota 0,3.
- `embedder/embed.py` — streamuje JSONL, dávky po 64, vkládá do ChromaDB, řeší E5 prefixy a duplicity.
- `translator/translate.py` — OPUS-MT nebo NLLB-200 (EN→CS), SQLite cache, obnovení.
- `tests/` — pytest s fixturami v `conftest.py`: překlad, embeddingy, logika pipeline.

## API
| Endpoint | Metoda | Popis |
|----------|--------|-------|
| `/query` | POST | dotaz → odpověď + zdroje |
| `/status` | GET | statistiky serveru |
| `/health` | GET | kontrola |

## Schéma dokumentu (JSONL)
```json
{"id": "wiki_abc123", "source": "wikipedia", "lang": "en", "group": "encyclopedia",
 "title": "Photosynthesis", "text": "...", "created_at": "2025-04-03T12:00:00Z"}
```

## Designová rozhodnutí
- Go pro datové operace, Python pro ML: čisté dělení, Go zvládá streamování a I/O.
- Lokálně první: žádná externí API, veškerá inference přes Ollamu.
- Jeden vícejazyčný embedding model pro češtinu i angličtinu.
- Streamovaný JSONL mezi všemi fázemi (paměť na velkých korpusech).
- Dvojí deduplikace: SHA256 v SQLite i při vkládání do ChromaDB.
