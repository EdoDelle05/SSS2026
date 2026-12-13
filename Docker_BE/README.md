# Docker BE - SomeBank

Stack Docker per l'app SomeBankingApp (branch `develop`): frontend Angular, backend FastAPI, Keycloak per l'autenticazione, nginx come reverse proxy.

## Requisiti

- Docker con Docker Compose 2.23.1 o successivo (`docker compose version`)

## Configurazione

Nel file `.env` ci sono le credenziali dell'admin di Keycloak:

```
KC_BOOTSTRAP_ADMIN_USERNAME=admin
KC_BOOTSTRAP_ADMIN_PASSWORD=<password>
```

## Avvio

```bash
docker compose up -d --build
```

La prima build è lenta (clona il repo e compila Angular).

Stato dei container e log:

```bash
docker compose ps
docker compose logs -f keycloak
```

## Stop

```bash
docker compose down
```

Keycloak non ha un volume: con `down` gli utenti registrati vengono persi e il realm viene reimportato al prossimo avvio.

## Indirizzi

| Servizio | URL |
|---|---|
| App | http://localhost:8080 |
| Console admin Keycloak | http://localhost:8080/admin |
| Keycloak (diretto) | http://localhost:8180 |

Tutto passa dal proxy sulla porta 8080: `/api/` va al backend, `/realms/`, `/resources/`, `/js/`, `/admin/` a Keycloak, il resto al frontend.

## Primo utilizzo

1. Apri http://localhost:8080 e registrati dalla pagina di login.
2. Apri la console admin (utente `admin` e password del `.env`), cambia realm in `banking`.
3. Vai in Users, apri il tuo utente, imposta Email e attiva *Email verified*. Salva.
4. Nell'app fai logout e login.
5. Dalla sezione Administration crea un cliente con la stessa email dell'utente Keycloak. Senza, la dashboard mostra "No banking customer matches your verified email".

Il backend accetta solo token con `email_verified=true` e cerca il cliente nel DB per email.
