# S3 — Ricettario a mano: scrivo, rileggo, correggo

← [Register](../roadmap.md#now)

**Outcome:** Si scrive una ricetta a mano, la si ritrova nell'elenco del ricettario corrente, la si
riapre e la si corregge, senza nessun passo obbligatorio prima del salvataggio.

**Requested by:** `goal.md` § Home e § Aggiunta ricetta, `concepts.md` § Recipe.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi costruisce l'app e i familiari che la provano sull'ambiente Fly non pubblico: possono già tenerci
ricette vere senza aspettare che l'import esista. Utenti reali non ce ne sono ancora — l'identità
arriva in S5.

## Includes

- Tabelle `Cookbook` e `Recipe` per migrazione, con `tags` e `prepTime` opzionali fin da subito, che
  restano vuoti finché l'estrazione non li deriva.
- Un solo resolver dello scope corrente, che qui legge un `cookbookId` da configurazione: è il seam
  che S5 sostituisce con l'utente autenticato e S9 con la membership.
- Un unico form per creazione ed edit — titolo, ingredienti, preparazione come testo libero, nessun
  parsing di quantità e unità — con i campi vuoti quando è una creazione.
- Elenco delle ricette del ricettario corrente e pagina di dettaglio.
- Il salvataggio manuale non entra nel motore di estrazione: nessuna lettura di JSON-LD e nessuna
  chiamata LLM, perché un form compilato dall'utente non ha niente da estrarre.

## Verification

- Una ricetta scritta a mano compare nell'elenco e si riapre con il testo identico, ritorni a capo
  compresi.
- Si salva anche lasciando ingredienti e preparazione vuoti, e la ricetta resta apribile e
  correggibile: non c'è nessuna validazione che blocchi il salvataggio.
- Una correzione si rilegge subito, e fra il salva e l'elenco non c'è nessuna schermata di conferma.
- Nessuna query legge o scrive `Recipe` senza passare dal resolver: lo si verifica togliendo lo scope
  dal resolver e vedendo fallire i test, non ispezionando il codice.
- Il salvataggio manuale non produce nessuna riga di log di un client HTTP verso l'esterno.

## Learning target

Se il modello a normalizzazione minima di `concepts.md` — tre campi di testo libero, nessun modello
di ingrediente — regge una ricetta vera dall'inserimento alla rilettura, o se già alla prima
correzione manca qualcosa che il testo libero non sa tenere.

## Excludes

- Foto → S6: qui la ricetta è solo testo.
- Ricerca ed embedding → S4, che possiede l'indice derivato per intero.
- Import da link e copia-incolla, e con essi la derivazione di `tags` e `prepTime` → S7: qui le
  colonne esistono e restano vuote.
- Login, ricettari multipli e inviti → S5 e S9: qui il ricettario è uno e configurato.
- Creazione e cancellazione di ricettari → S9.

## Open questions

- —
