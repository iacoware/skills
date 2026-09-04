# Log

Memoria del modello: verdetti sui confini fra temi e voci dello sweep delle sorgenti.
Append-only, un H2 per sessione.

## 2026-09-04 — Drawing

### Confini fra temi

- `cookbook` / `search` — **split.** La ricerca si rimanda intera: un ricettario che si scorre e si
  corregge resta utile senza, e l'evidenza di S3 non ne dipende.
- `search` / `account` — **split.** La ricerca si valida su un ricettario configurato; l'accesso
  Google si annulla senza toccare la prova di richiamo cross-lingua.
- `account` / `photos` — **split.** Le foto si rimandano intere senza invalidare l'accesso, e
  l'accesso si rimanda senza invalidare le foto, che girano sul ricettario configurato.
- `photos` / `import` — **split.** L'import si annulla e le foto caricate a mano restano una
  promessa intera. Argument: la condivisione dello storage R2 fra le due è condivisione di adapter,
  non di promessa, e `drawing-the-map.md` esclude l'implementazione condivisa come ragione di merge.
- `import` / `sharing` — **split.** L'import si valida su un ricettario di una persona sola;
  annullare la condivisione non tocca la sua evidenza.
- `account` / `sharing` — **split.** Un'app a utente singolo con login Google sta in piedi e si
  rilascia senza inviti. Argument: confine non adiacente in tabella ma la chiamata era reale —
  l'alternativa era un unico tema `identity` che avrebbe compresso due aree schedulabili separate.
- `import` / `paste-fallback` — **merge.** `goal.md` dà il copia-incolla come fallback del link
  ("usato anche quando il link non è leggibile"): stessa interazione, stesso motore, stesso learning
  target, e da solo non produce feedback utile. → profondità dentro `import`, riga S8.
- `cookbook` / `edit` — **merge.** `goal.md § Aggiunta ricetta` dà a inserimento manuale ed edit lo
  stesso form: stessa interazione, stesso invariante (testo libero, nessun parsing), nessuno dei due
  dà feedback utile da solo.

### Sweep delle sorgenti

- `arch-choices.md` § Datastore ("Neon **o** Supabase") / `tech-choices.md` § Persistenza ("TCP
  verso Neon") — **assumption.** Una sorgente lascia aperta la coppia, l'altra decide la connessione
  nominando Neon. → `S1`
- `tech-choices.md` § Persistenza (`postgres.js` / `node-postgres`) — **assumption.** Due driver
  nominati, nessuna sorgente ne sceglie uno. → `S1`
- `goal.md` § Principi guida + § Scelte tecniche ("tutto entro free tier … Fly.io … target ~$0/mese")
  / `arch-choices.md` § Hosting ("Fly **non ha più un free tier vero**", "~$3/mese se sempre-calda")
  — **assumption.** Il goal include Fly nel free tier, l'architettura dice che quel free tier non
  esiste più. → `S1`
- `arch-choices.md` § Embeddings ("es. OpenAI `text-embedding-3-small`", "deve essere multilingue") /
  `goal.md` § Differenziatore — **spike.** Nessuna sorgente seleziona il modello, e la qualità
  cross-lingua è la promessa esistenziale della mappa. → `S2`
- `arch-choices.md` § Estrazione contenuto (2) ("LLM cheap, Haiku-class") — **question.**
  "Haiku-class" nomina una classe di prezzo, non un modello. → `S7`
- `concepts.md` § Pipeline di estrazione ("[Input manuale] → salta l'estrazione", "Due ingressi") /
  `arch-choices.md` § Estrazione contenuto (3) ("Copia-incolla / **manuale**: … riusano lo stesso
  motore e schema") — **assumption.** Una sorgente fa uscire il manuale dal motore, l'altra ce lo fa
  rientrare. → `S3`
- `goal.md` § Vincoli e scala ("LLM/embedding usati solo in fase di add, mai a runtime sulle query di
  ricerca") / `concepts.md` § Ricerca (`embedding(query)`) + `arch-choices.md` § Embeddings ("le
  query sono irrilevanti") — **assumption.** Il vincolo vieta a runtime esattamente la chiamata che
  le altre due sorgenti descrivono e prezzano. → `S4`
- `goal.md` § Aggiunta ricetta (progress "sui passi reali": `Scarico pagina → Leggo ricetta → Trovo
  ingredienti → Salvo foto`) / `concepts.md` § Pipeline (embedding come stadio dopo il salvataggio)
  — **assumption.** L'elenco dichiarato esaustivo omette uno stadio che l'altra sorgente mette nella
  pipeline. → `S7`
- `goal.md` § Aggiunta ricetta, bullet adiacenti ("Stesso form …: titolo, ingredienti, preparazione"
  / "Foto multiple per ricetta; la cover è la prima foto per default, cambiabile") — **assumption.**
  L'elenco dei campi del form non ha foto, il bullet successivo promette foto multiple e una cover
  scelta, che l'`og:image` dell'import da sola non può dare. → `S6`
