# RAG Platform — Orchestrare

Docker Compose unificat pentru cele trei microservicii ale platformei RAG academice.

## Structura obligatorie

Numele directoarelor contează — `docker-compose.yaml` referențiază `./embedder`, `./reranker`, `./llm-response`.

```bash
mkdir rag && cd rag
git clone git@github.com:teodoratirca13/embedder_service.git embedder
git clone git@github.com:Radu2502/reranker-service.git reranker
git clone git@github.com:Steefyy/RAG_llm_response_service_Stefi.git llm-response
git clone git@github.com:Radu2502/rag-orchestration.git temp && mv temp/* temp/.* . 2>/dev/null; rm -rf temp
```

## Servicii

| Serviciu | Port | Rol |
|---|---|---|
| llm-chat-service | 8000 | Orchestrare RAG + Gemini |
| embedder-service | 8001 | BGE-M3 → vectori 1024d |
| reranker-service | 8002 | CrossEncoder mmarco-mMiniLMv2 |
| qdrant | 6333 / 6334 | Bază vectorială |
| jaeger | 16686 / 4318 | UI de tracing (16686) + colector OTLP/HTTP (4318) |

MinIO nu mai e definit aici — se folosește `akadion-minio` din compose-ul de
backend, atins prin rețeaua externă `akadion_shared`.

## Conflicte rezolvate

Cele trei repo-uri au fost dezvoltate independent, cu convenții de denumire diferite:

- `embedder` apelează Qdrant ca `qdrant`
- `llm-response` apelează Qdrant ca `qdrant-vector-db` și reranker-ul ca `reranker-service`
- `reranker/compose.yaml` numea serviciul `reranker`

Rezolvate prin **network aliases** — un container răspunde la mai multe nume DNS. **Nu a fost necesară nicio modificare de cod.**

Qdrant era definit în două compose-uri separate; acum apare o singură dată.

## Setup

1. Două fișiere `.env`, din același șablon:
```bash
   cp .env.example .env
   cp .env.example llm-response/.env
```
   `.env`-ul de la rădăcină e citit de `docker compose` pentru interpolarea
   `${...}` din `docker-compose.yaml` — de acolo își ia embedder-ul cheia
   Gemini pentru descrierea imaginilor. `llm-response/.env` e citit doar de
   serviciul `llm-response`, prin `env_file`.

   Completează `GEMINI_API_KEY` în **amândouă**, cu cheia de la
   https://aistudio.google.com/apikey. Restul variabilelor din compose au
   valori implicite; le suprascrii în `.env`-ul de la rădăcină dacă e nevoie.

2. Rețeaua partajată cu backend-ul (declarată `external` în compose) trebuie să existe:
```bash
   docker network create akadion_shared
```
   Dacă a creat-o deja compose-ul de backend, comanda dă eroare — e în regulă.

3. Pornire:
```bash
   docker compose up -d --build
```
   Primul start descarcă BGE-M3 (~2.2 GB), salvat în volumul `hf_cache`.

4. Bucket MinIO — pe instanța din backend, http://localhost:9001 → bucket-ul
   `course-documents` (numele din `MINIO_BUCKET`, în `docker-compose.yaml`).

5. Tracing: http://localhost:16686 → alege serviciul `llm-response` și vezi
   trace-ul complet, prin `embedder` și `reranker`.

## Verificare

```bash
docker compose ps
docker compose exec llm-chat-service python -c "import urllib.request; print(urllib.request.urlopen('http://embedder-service:8001/api/health').read())"
docker network inspect rag_rag_network --format '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{"\n"}}{{end}}'
```

## Stare

**Testat end-to-end (27.07.2026):**

- Toate cele 5 containere pornesc pe network comun `rag_network`
- Comunicare inter-container pe nume DNS, inclusiv aliasuri
- Ingest real: PDF 179 pagini → 519 chunk-uri → Qdrant
- Query complet: embedder → Qdrant (filtrat pe curs/săptămână) → reranker → Gemini
- Răspuns academic în română, fundamentat pe document, cu `surseFolosite`

## Capcane

- **`USE_QDRANT_MOCK`** trebuie `false` în `llm-response/.env` pentru fluxul real
- **`docker compose restart` NU recitește `.env`** — folosiți `docker compose up -d <serviciu>` după modificări în `.env`
- Containere vechi cu aceleași nume blochează pornirea: `docker container prune` întâi
- PDF-urile scanate nu funcționează — PyMuPDF extrage text, nu face OCR

