# Diboraculum Hub

Dashboard web unificata per strumenti AI e sicurezza informatica. Il progetto comprende un'interfaccia React e un server Express/tRPC, con autenticazione e integrazioni configurabili. Il repository contiene il codice sorgente, non una conferma che il servizio pubblico sia attivo.

## Struttura

- `client/`: frontend React/Vite, pagine e file PWA.
- `server/`: backend Express/tRPC, accesso ai dati e integrazioni.
- `shared/`: costanti e tipi condivisi.
- `drizzle/`: schema e migrazioni database.
- [`DEPLOY_PRIVATE.md`](DEPLOY_PRIVATE.md): guida di installazione privata e configurazione.

## Sviluppo locale

La guida di deploy indica Node.js 20 LTS o superiore e pnpm 10. Il campo `packageManager` di `package.json` fissa pnpm 10.4.1.

```sh
corepack enable
corepack prepare pnpm@10.4.1 --activate
pnpm install --frozen-lockfile
pnpm check
pnpm test
pnpm build
```

Per avviare lo sviluppo: `pnpm dev`. Per avviare il server dopo una build: `pnpm start`. Il server tenta di utilizzare la porta 3000, salvo configurazione o porta occupata.

La configurazione segue [la guida privata](DEPLOY_PRIVATE.md). Attenzione: la guida cita un file `.env.example`, che non è presente nella radice di questa revisione. Creare un file `.env` locale senza inserire credenziali nel repository; consultare `server/_core/env.ts` per i nomi delle variabili del server. Per le funzioni che richiedono database e servizi esterni è necessaria una configurazione valida.

## Sicurezza e verifica

Non pubblicare credenziali o dati reali. Prima di esporre il server, verificare autenticazione e autorizzazione effettive lato server, oltre alla protezione delle pagine del frontend. Utilizzare esclusivamente dati e sistemi per cui si dispone di autorizzazione. Le istruzioni e i comandi sopra derivano dai file del progetto; non attestano una build o un deploy riusciti.
