# S10 — Rilascio alla famiglia

← [Register](../roadmap.md#now)

**Outcome:** L'app sta su un ambiente di produzione con dominio, credenziali e dati veri, e famiglia
e amici la usano davvero.

**Requested by:** Chiusura di `NOW` su utenti finali reali, da `goal.md` § Visione e
`arch-choices.md` § Hosting e § Riepilogo costi.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Famiglia e amici invitati: da qui il ricettario è un prodotto che usano, non una prova su un
ambiente che qualcuno tiene aperto.

## Includes

- App Fly di produzione separata da quella di prova, con `suspend` e scale-to-zero come da
  `arch-choices.md`, e nessuna macchina tenuta accesa.
- Database Neon e bucket R2 di produzione, distinti da quelli di prova.
- Client OAuth Google di produzione con il dominio vero fra i redirect autorizzati.
- Dominio e TLS; migrazioni applicate al deploy.
- Il primo ricettario vero creato dall'autore e i primi inviti consegnati.
- Una lettura del costo reale del primo mese su tutte e quattro le voci: Fly, Neon, R2, chiamate LLM
  ed embedding.

## Verification

- Un familiare, da un dispositivo suo e senza istruzioni, entra con Google, apre l'invito, aggiunge
  una ricetta da link e la ritrova cercandola a parole sue, in una lingua diversa da quella della
  ricetta.
- Il primo accesso dopo una notte di silenzio risponde entro il tempo che `arch-choices.md` dà per
  `suspend`, misurato dal dispositivo del familiare e non da un test.
- Il costo del primo mese sta nell'ordine dei centesimi che `arch-choices.md` prevede, letto dalle
  fatture; se non ci sta, si sa quale voce sfonda.
- Un rollback del deploy riporta l'app alla versione precedente senza perdere nessuna ricetta né
  nessuna foto.
- I dati di prova non sono finiti in produzione: il ricettario di produzione contiene solo quello che
  ci è stato scritto dopo il rilascio.

## Learning target

Se il costo reale dell'app usata da persone vere resta dove il vincolo di budget lo mette, e se il
cold start dello scale-to-zero è davvero il fastidio minore che `arch-choices.md` dichiara o il primo
motivo di lamentela.

## Excludes

- Backup, retention ed export delle ricette: nessuna sorgente ne parla, ed è una domanda aperta a
  livello di mappa, non una cosa che questa riga decide da sé.
- Macchina Fly sempre calda → LATER: è un flag da girare se il risveglio dà fastidio.
- Monitoraggio e alert oltre i log di Fly: nessuna sorgente li chiede.
- IaC versionata → LATER: per il rilascio bastano `fly.toml` e la CLI.

## Open questions

- —
