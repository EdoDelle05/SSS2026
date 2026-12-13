# Docker FE - SomeBank

Stack Docker per l'app SomeBankingApp: frontend Angular, backend FastAPI, nginx come reverse proxy. Senza autenticazione.

## Requisiti

- Docker con Docker Compose

## Struttura

```
Docker_FE/
  backend/   Dockerfile (clona il repo, installa le dipendenze, avvia uvicorn)
  frontend/  Dockerfile (clona il repo, build Angular, serve con nginx)
  nginx/     Dockerfile + nginx.conf (reverse proxy)
  jenkins/   Jenkinsfile
  docker-compose.yml
```

I Dockerfile clonano il repo https://github.com/mmenapace/SomeBankingApp.git (branch di default).

## Build delle immagini

Il compose usa immagini già costruite, quindi vanno create prima dell'avvio:

```bash
docker build -t banking-backend:v1 backend
docker build -t banking-frontend:v1 frontend
docker build -t banking-proxy:v1 nginx
```

La build del frontend è lenta (npm install e build Angular).

## Avvio

```bash
docker compose up -d
```

Stato e log:

```bash
docker compose ps
docker compose logs -f
```

## Stop

```bash
docker compose down
```

## Indirizzi

| Servizio | URL |
|---|---|
| App | http://localhost:8080 |
| Documentazione API | http://localhost:8080/api/docs |

Tutto passa dal proxy sulla porta 8080: `/api/` viene inoltrato al backend (il prefisso `/api` viene rimosso), il resto va al frontend.

## Jenkins

Il `jenkins/Jenkinsfile` ha tre stage: verifica del Jenkinsfile (`pwd`, `ls -la`), build dell'immagine backend (`somebankingapp-backend:latest`) e build dell'immagine frontend (`somebankingapp-frontend:latest`). Le build partono dalle cartelle `DockerCompose/backend` e `DockerCompose/frontend` del repository su cui gira la pipeline.
