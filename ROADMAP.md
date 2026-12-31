# ROADMAP — EduRAG

Dvojjazyčný (CS/EN) RAG pro 1. stupeň ZŠ: Go ingest (Wikipedie, Usenet), Python embeddingy + FastAPI + Ollama.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí
- Poslední commit 2026-07-03

## Zbývá

- [ ] Oprava `TestChunkText_MultipleChunks` (nekonečná smyčka v `ChunkText`, `internal/pipeline/processor.go`) (`Prompts/02-PLAN-wikipedia-final-fix.md`; neověřeno, zda opraveno).
- [ ] README uvádí neexistující `cmd/server` (/ingest) — sladit s kódem (neověřeno, `README.md`).
- [ ] Zkompilovaná binárka `downloader` (12,7 MB) v gitu — odstranit.

## Poznámky

- Žádný zapsaný plán dalšího vývoje; `Prompts/` jsou jen záznamy oprav (Wikipedie parser, devcontainer) a jsou provedené.

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
