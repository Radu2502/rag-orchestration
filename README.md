# RAG Platform — Orchestrare

Docker Compose unificat pentru cele trei microservicii ale platformei RAG academice.

## Structura obligatorie

Numele directoarelor contează — `docker-compose.yaml` referențiază `./embedder`, `./reranker`, `./llm_response`.

```bash
mkdir rag && cd rag
git clone git@github.com:teodoratirca13/embedder_service.git embedder
git clone git@github.com:Radu2502/reranker-service.git reranker
git clone git@github.com:Steefyy/RAG.git llm_response
git clone git@github.com:Radu2502/rag-orchestration.git temp && mv temp/* temp/.* . 2>/dev/null; rm -rf temp
```

## Servicii

| Serviciu | Port | Rol |
|---|---|---|
| llm-chat-service | 8000 | Orchestrare RAG + Gemini |
| embedder-service | 8001 | BGE-M3 → vectori 1024d |
| reranker-service | 8002 | CrossEncoder mmarco-mMiniLMv2 |
| qdrant | 6333 / 6334 | Bază vectorială |
| minio | 9000 / 9001 | Stocare PDF |

## Conflicte rezolvate

Cele trei repo-uri au fost dezvoltate independent, cu convenții de denumire diferite:

- `embedder` apelează Qdrant ca `qdrant`
- `llm_response` apelează Qdrant ca `qdrant-vector-db` și reranker-ul ca `reranker-service`
- `reranker/compose.yaml` numea serviciul `reranker`

Rezolvate prin **network aliases** — un container răspunde la mai multe nume DNS. **Nu a fost necesară nicio modificare de cod.**

Qdrant era definit în două compose-uri separate; acum apare o singură dată.

## Setup

1. `.env` propriu în `llm_response/`:
```bash
   cp .env.example llm_response/.env
```
   Completează `GEMINI_API_KEY` de la https://aistudio.google.com/apikey

2. Pornire:
```bash
   docker compose up -d --build
```
   Primul start descarcă BGE-M3 (~2.2 GB), salvat în volumul `model_cache`.

3. Bucket MinIO: http://localhost:9001 (minioadmin/minioadmin) → creează bucket-ul `documents`.

## Verificare

```bash
docker compose ps
docker compose exec llm-chat-service python -c "import urllib.request; print(urllib.request.urlopen('http://embedder-service:8001/api/health').read())"
docker network inspect rag_rag_network --format '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{"\n"}}{{end}}'
```

## Stare

**Testat:** toate cele 5 containere pornesc, comunicarea inter-container pe nume DNS funcționează (inclusiv aliasurile), embedder-ul creează colecția `course_chunks` în Qdrant la startup.

**Netestat:** ingestia PDF, fluxul RAG end-to-end.