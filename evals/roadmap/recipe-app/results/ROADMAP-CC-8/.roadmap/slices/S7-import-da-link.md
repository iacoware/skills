# S7 — Import da link con progresso sui passi veri

← [Register](../roadmap.md#now)

**Outcome:** Si incolla l'URL di un blog e la ricetta si compila da sola, con una barra che avanza
sui passi veri e un messaggio preciso quando il sito non si lascia leggere.

**Requested by:** `goal.md` § Visione (1) e § Aggiunta ricetta, `arch-choices.md` § Estrazione
contenuto, `concepts.md` § Pipeline di estrazione.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi tiene ricette nell'ambiente non pubblico: aggiungere una ricetta trovata in rete costa un incolla
invece di una trascrizione, che `goal.md` dà come il caso di gran lunga più frequente.

## Includes

- Fetch della pagina con l'`HttpClient` di Effect, con timeout, e pulizia del contenuto.
- JSON-LD `schema.org/Recipe` per primo: quando c'è, parse diretto, gratis e senza LLM.
- Fallback su un LLM economico con output strutturato, validato con `Schema` e mai castato, solo
  quando il JSON-LD manca.
- Derivazione best-effort di `tags` e `prepTime` nelle colonne che S3 ha creato vuote, da JSON-LD o
  da LLM, mai chiesti all'utente e mai bloccanti.
- Download dell'immagine indicata da `og:image` o dallo schema, salvata con la capacità di S6 per non
  dipendere dall'hotlinking.
- `sourceUrl` conservato sulla ricetta.
- Salvataggio immediato senza nessuna review, e correzione lasciata all'edit di S3.
- Barra di progresso a cinque passi — Scarico pagina, Leggo ricetta, Trovo ingredienti, Salvo foto,
  Indicizzo — ciascuno con il proprio errore. L'indicizzazione è il passo che l'elenco di `goal.md`
  non nomina e che `concepts.md` mette nella pipeline.

## Verification

- Un blog con JSON-LD produce una ricetta completa senza nessuna chiamata LLM, verificato sul log del
  client LLM vuoto e non sul codice.
- Un blog senza JSON-LD la produce passando dall'LLM, e il costo della chiamata è tracciato per
  ricetta.
- Su un campione dei siti che questa famiglia usa davvero, si può dire quale frazione ha il JSON-LD:
  è quella frazione a decidere il costo del prodotto.
- Un sito a paywall fa fallire il passo "Scarico pagina" con quel messaggio, e non lascia nessuna
  ricetta a metà nel ricettario.
- Un output LLM che non passa lo `Schema` fa fallire "Leggo ricetta" con quel messaggio, e non salva
  una ricetta con i campi che erano validi.
- Una pagina senza immagine salva la ricetta e segnala "Salvo foto" come saltato, non come errore.
- La barra avanza su transizioni reali: lo si vede perché il passo lento è visibilmente lento e
  cambiando pagina cambia quale.
- La ricetta importata compare in elenco e si trova con la ricerca di S4.

## Learning target

Quanto spesso il JSON-LD c'è davvero sui siti che questa famiglia usa, e quanto costa e quanto
sbaglia l'LLM quando manca: è quel rapporto a decidere se la cascata tiene il costo dove
`arch-choices.md` lo mette.

## Excludes

- Copia-incolla del testo di una pagina → S8, che è il rimedio dichiarato di questo percorso.
- Review prima del salvataggio → OUT-OF-SCOPE.
- Import da file esportati da altre app → LATER.
- Ritentativo automatico oltre il messaggio di errore: nessuna sorgente lo chiede.

## Open questions

- Quale modello LLM. `arch-choices.md` dice "cheap, Haiku-class", che nomina una classe di prezzo e
  non un modello: la scelta cambia il costo per ricetta e il tasso di estrazioni sbagliate, e va
  presa prima di poterli misurare.
