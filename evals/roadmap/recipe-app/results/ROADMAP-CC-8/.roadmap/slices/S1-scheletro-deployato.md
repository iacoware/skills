# S1 — Scheletro deployato su Fly con Postgres

← [Register](../roadmap.md#now)

**Outcome:** Un'app deployata su Fly che raggiunge Neon con il driver vero, applica una migrazione e
si riaccende da scale-to-zero, senza una sola entità di dominio.

**Requested by:** Prerequisito scheletro, da `arch-choices.md` § Hosting e § Datastore e
`tech-choices.md` § Persistenza.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi costruisce l'app, sull'ambiente Fly non pubblico: da qui una riga che fallisce fallisce per il
proprio dominio, non perché la connessione al database o il runner delle migrazioni non funzionano.

## Includes

- Dockerfile e `fly.toml` con `auto_stop` e `suspend`, e nessuna macchina tenuta accesa: è la lettura
  di costo che la mappa prende, e il flag della macchina sempre calda resta lì da girare.
- Deploy dalla CI verso l'app Fly di prova.
- Database Neon raggiunto da Drizzle con `postgres.js` su TCP, senza driver serverless.
- Una migrazione non di dominio — una tabella di heartbeat con un timestamp — applicata dal runner al
  deploy, e l'estensione `vector` abilitata nella stessa migrazione.
- Un endpoint `/health` che scrive una riga di heartbeat, la rilegge e fa una sola distanza
  vettoriale su un vettore costante, per toccare pgvector senza dominio.

## Verification

- La prima richiesta a `/health` dopo un periodo di silenzio risponde entro il tempo che
  `arch-choices.md` dà per `suspend`, e la seconda è immediata: il numero misurato si confronta con
  quel testo.
- La riga scritta si rilegge nella stessa richiesta, e la distanza vettoriale ritorna un valore:
  driver, connessione e pgvector sono tutti e tre attraversati.
- Un secondo deploy non riapplica la migrazione già applicata.
- Il consumo Fly di un mese di prova è nell'ordine dei centesimi, letto dalla fattura e non stimato.
- Un riavvio della macchina non perde nulla: nessun volume, nessuno stato sul filesystem.

## Learning target

Se Neon con `postgres.js` su TCP, pgvector e le migrazioni reggono lo scale-to-zero di Fly, o se il
risveglio e la riapertura delle connessioni costano più di quanto `arch-choices.md` prevede — che è
la sola cosa che qui potrebbe far cadere la coppia provider più driver.

## Excludes

- Entità di dominio, autenticazione e tenancy → S3 e S5: uno scheletro che le contiene non dice più
  quale decisione rivedere quando si rompe.
- Bucket R2 e client LLM/embedding → S6, S7 e S4, che sono le uniche righe che li usano.
- Ambiente di produzione, dominio e inviti veri → S10.

## Open questions

- —
