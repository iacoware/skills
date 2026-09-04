# S5 — Accesso con Google al posto dello scope configurato

← [Register](../roadmap.md#now)

**Outcome:** Si entra con Google e il ricettario che si vede viene dall'account, non da una riga di
configurazione.

**Requested by:** `goal.md` § Auth — decisione presa: Google OAuth, `tech-choices.md` § Auth.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi usa l'app sull'ambiente non pubblico: da qui esiste un utente reale, e quello che scrive è suo e
non del ricettario che qualcuno aveva configurato.

## Includes

- Auth.js v5 con il solo provider Google, sessioni e tabelle utente su Postgres, senza password e
  senza email.
- Client OAuth di Google Cloud configurato con i redirect dell'ambiente non pubblico.
- Il resolver dello scope installato da S3 smette di leggere il `cookbookId` configurato e lo risolve
  dall'utente autenticato: la sostituzione avviene in quel punto e in nessun altro.
- Il primo ricettario dell'utente al primo accesso, nella forma che la domanda aperta qui sotto
  stabilisce.
- Rotte di elenco, dettaglio, aggiunta ed edit dietro sessione, e logout.

## Verification

- Un utente non autenticato non raggiunge nessuna rotta di ricetta, nemmeno conoscendo l'id.
- Due account Google diversi vedono ricettari diversi, e nessuna ricetta dell'uno compare all'altro
  né in elenco né in ricerca.
- Le righe S3 e S4 non sono state riscritte: il diff tocca il resolver, le rotte e il layout di
  sessione, e non le query di ricetta.
- Una sessione aperta sopravvive a uno scale-to-zero della macchina Fly e al deploy successivo.
- Un accesso rifiutato da Google lascia un messaggio comprensibile e non una pagina di errore del
  framework.

## Learning target

Se il seam dello scope disegnato in S3 regge la sostituzione con l'identità reale in un punto solo, o
se l'autorizzazione si sparpaglia nelle rotte appena arriva una sessione vera.

## Excludes

- Inviti, membership, ricettari multipli e il selettore del ricettario corrente → S9.
- Passkeys come secondo metodo → LATER.
- Qualunque cosa richieda l'invio di una email, recupero account compreso → OUT-OF-SCOPE: lo fa
  Google.
- Credenziali OAuth e redirect di produzione → S10.

## Open questions

- Cosa vede un utente che accede per la prima volta: un ricettario personale creato in automatico,
  oppure una schermata vuota che aspetta la creazione o un invito? Nessuna sorgente lo dice, e la
  risposta decide se è questa riga a creare un `Cookbook` o se S9 diventa obbligatoria per poter
  usare l'app.
