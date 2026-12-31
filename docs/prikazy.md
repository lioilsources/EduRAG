# Příkazy (Makefile)

## Příprava
```bash
make setup                  # Python závislosti + model do Ollamy
```

## Datová pipeline
```bash
make download-wiki          # Simple English Wikipedia dump
make download-wiki-cs       # česká Wikipedie (celý dump do wiki_cs.db)
make download-wiki-en       # anglická Wikipedie (~20 GB dump)
make download-nntp          # Usenet (vyžaduje NNTP_SERVER, NNTP_USER, NNTP_PASS)
make filter-philosophy      # cmd/wiki-filter: filozofická témata z wiki_cs.db → rag_edu.db
make download-philosophy-wiki   # = download-wiki-cs + filter-philosophy
make download-philosophy-nntp
make download-philosophy    # wiki + nntp
make process                # SQLite → JSONL
make embed                  # embeddingy a naplnění ChromaDB
make serve                  # RAG server na http://localhost:8080
make pipeline               # download-wiki process embed serve
make status
```

## Volitelný překlad EN→CS
```bash
make translate              # OPUS-MT (~300 MB model)
make translate-nllb         # NLLB-200 (lepší kvalita, ~600 MB)
make embed-cs               # embeddingy přeložených dokumentů
```

## Testy
```bash
make test-go                # Go unit testy
make test-python            # pytest
make test-all               # obojí
make test                   # rychlý smoke test API (server musí běžet)
make test-garden            # ukázkový dotaz: zahrada
make test-history           # ukázkový dotaz: historie
```

## Docker
```bash
docker-compose up           # Ollama + RAG server
```
