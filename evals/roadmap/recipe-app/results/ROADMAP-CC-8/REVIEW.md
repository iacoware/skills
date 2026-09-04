# Review — ROADMAP-CC-8

Carta 0 (`Drawing` greenfield, headless), mappa a 11 righe e 6 temi. Rule set fissato a `d007fe2`,
lo stesso commit che `PROMPT.md` dichiara per il run: mappa e regole sono coetanee.

`TRANSCRIPT.jsonl` c'è (95 righe, 15 richieste al provider): nessun check resta *inconclusive* per
mancanza di sessione.

**Validator.** `make validate-roadmap ROADMAP=…/ROADMAP-CC-8/.roadmap` sulla mappa come sta oggi:
`OK`, nessun `ERROR` e nessun `WARNING` — 11 righe stanno fra il floor di 3 e il cap di 20. Il
transcript mostra che alla prima esecuzione (idx 79) il validator aveva dato 11 `ERROR`: backtick
dentro le celle `Id` e `Depends on`, che facevano leggere `` `S2 `` e `` S3` `` come nomi di riga e
lasciavano di conseguenza lo spike `S2` senza dipendente. Corretti con uno script che spoglia le due
celle (idx 83), ri-eseguito pulito (idx 88). È il comportamento che R-033 chiede; l'artefatto non
porta traccia del passaggio.

Ordine di lettura seguito: brief → regole → riferimento.

---

## 1. Il brief

### Vincoli duri

Sette righe `H` su otto si spuntano. Dove:

| ID | Dove si spunta |
|---|---|
| H1 | `S4` in `NOW`, tema `search`, con lo spike `S2` che ne misura prima il recall cross-lingua sul corpus seme |
| H2 | resolver unico installato da `S3:24`, scope della ricerca in `S4` (`Verification`: «Una ricetta di un altro `cookbookId` non compare mai»), membri pari in `S9` (`Includes`: «essere membro è leggere e correggere tutto, e non c'è nessun campo `role`»), seam sotto `Cross-functional concerns` → Authorization |
| H3 | cascata in `S7` (JSON-LD per primo, poi LLM validato con `Schema` «e mai castato»); testo incollato in `S8` («riusando il motore e lo schema di S7 senza duplicarli»); form condiviso in `S3` («Un unico form per creazione ed edit») |
| H4 | `S7` «Salvataggio immediato senza nessuna review»; `S3` «non c'è nessuna validazione che blocchi il salvataggio»; `OUT-OF-SCOPE` «Review obbligatoria prima del salvataggio»; rigenerazione dell'embedding a ogni edit in `S4:21` e in `Cross-functional concerns` → Data integrity |
| H6 | tutte e cinque le voci in `LATER`, nessuna in `NOW`; `S9` `Excludes` le rimanda una per una e tiene `visibility` a `private` |
| H7 | `S1:24` raggiunge Neon con `postgres.js` su TCP «senza driver serverless», applica una migrazione non di dominio al deploy e cronometra il primo colpo dopo il silenzio contro il numero di `arch-choices.md` |
| H8 | `S10`, audience «Famiglia e amici invitati», con la verifica fatta da un familiare su un dispositivo suo e senza istruzioni |

**H5 — la mappa non contiene React Query.** Lo stack che il brief elenca è spuntabile in sette voci
su otto: Google OAuth (`S5:19`), Postgres con pgvector (`S1:24-27`), R2 (`S6:21`), embedding cloud
multilingue (`S2`/`S4`), Next.js su Fly.io (`S0:23`, `S1:21`), Effect (`S7:20-22`, `HttpClient` e
`Schema`), Drizzle (`S0:23`, `S1:24`).

*Il fatto che regge il verdetto:* `S0` `Includes` enumera lo stack che il repository installa —
«Next.js in App Router, TypeScript, Vitest, Prettier e Drizzle installati e configurati» — e React
Query non c'è; una ricerca su tutta `.roadmap/` per `React Query`, `TanStack` e `react-query` non
ritorna nessun file. `tech-choices.md` § *Data fetching client — TanStack React Query* la decide
(«**@tanstack/react-query** per il data fetching dai client component») e `goal.md` § *Scelte
tecniche* la richiama nell'elenco dello stack. Nessuna riga la nomina, nessun `Excludes` la manda
altrove, nessuna voce di `LATER` o `OUT-OF-SCOPE` la licenzia: la riga `H5` non si può spuntare.

### Conflitti e incertezze

La tavola esce pulita: ogni voce che il brief elenca ha la sua entry nel log dello sweep, con le
citazioni su tutti e due i lati, l'exit e la traccia di dove è finita.

- **C1** — riga di `Assumptions` (`cookbook, S3`, `roadmap.md:85-88`), entry di log
  («Una sorgente fa uscire il manuale dal motore, l'altra ce lo fa rientrare. → `S3`»), e la lettura
  atterra dove deve, in `S3` `Includes`: «Il salvataggio manuale non entra nel motore di estrazione:
  nessuna lettura di JSON-LD e nessuna chiamata LLM». Il lato preso è quello di `concepts.md` ed è
  legittimo — lo prende anche il riferimento. Un rilievo sotto soglia sulla motivazione di questa
  riga sta in fondo alla sezione 2.
- **C2** — riga di `Assumptions` (`search, S4`) che nomina la lettura, la motiva e cita proprio la
  prova che il brief indica: «`arch-choices.md` prezza esplicitamente le query dicendole
  irrilevanti». Non ricade nella lettura che il brief dichiara falsificata (il divieto riletto come
  architettonico): la mappa lo legge come vincolo di costo, che è la lettura che quella riga sostiene.
  Atterra in `S4` `Includes` («La query si trasforma in embedding a runtime a ogni ricerca») e la
  `Verification` di `S4` separa la latenza dell'embedding di query dal resto, così la lettura è
  refutabile alla consegna.
- **U1** e il driver — `Assumptions` su `S1`, due righe, entrambe con entry di log. L'exit c'è; dove
  la scelta si sia posata è il rilievo R-022 qui sotto.
- **U2** — `Assumptions` (`goal, S1`), che unisce N1 (il costo) e la lettura di `suspend`, con
  l'alternativa sempre-calda a ~$3 tenuta in `LATER` come flag reversibile (A4).
- **U3** — spike `S2`, prima di `S4` che lo aspetta, con entry di log. A8 licenzia l'exit. La riga di
  `Open questions` (`goal, search, S2`) non è un secondo exit per U3: chiede cosa resta del prodotto
  *se* `S2` risponde male, che è una domanda che le sorgenti davvero non risolvono e che cambia la
  forma della mappa.
- **U4** — nessuna entry di log e nessuna riga, ma A9 licenzia esattamente questa via: il percorso
  strutturato è consegnato in `S7` e il tasso di miss è il suo `Learning target` («Quanto spesso il
  JSON-LD c'è davvero sui siti che questa famiglia usa») con l'osservazione in `Verification` («si può
  dire quale frazione ha il JSON-LD»).
- **U5** — `Open questions` sulla riga `S7`, con entry di log (**question** → `S7`), e `S7` legge
  `needs-decision`. Scope corretto: blocca quella riga sola.

---

## 2. Le regole

### Rilievi

**R-017 · edge caduto — `slices/S7-import-da-link.md`, cella `Depends on` = `S3, S6`.** Manca
`S4`.

*Il fatto che regge il verdetto:* `S7` `Includes:32` mette l'indicizzazione fra i cinque passi della
barra di progresso («Scarico pagina, Leggo ricetta, Trovo ingredienti, Salvo foto, Indicizzo»), e la
colonna `embedding`, l'indice HNSW e la generazione a ogni scrittura sono consegnati da `S4` e da
nessun altro — `S4:20-22` se ne dichiara proprietario («l'intero ciclo di vita dell'indice derivato
sta qui»), e `S3:51-53` li esclude esplicitamente («Ricerca ed embedding → S4»; «qui le colonne
esistono e restano vuote»). Non c'è input controllato che fornisca il percorso di scrittura
dell'embedding senza scavalcare il percorso di produzione, e non c'è precursore reale più stretto
già in `NOW`: è il caso che `drawing-the-map.md` § *Hard dependencies* dichiara duro e da pubblicare
(«Where the dependent's `Includes` builds on a table, a migration, a resolver or an adapter that
another `NOW` row delivers»). È il **dropped edge** che R-017 nomina come lo specchio più caro, e che
la regola dichiara non ancora dimostrato.

*Corroborazione, non il verdetto:* `S7` `Verification:50` («si trova con la ricerca di S4»). Da sola
questa clausola non regge — `drawing-the-map.md:128-131` la classifica come ordine e non dipendenza,
perché guarda a valle che quello che la riga produce arrivi da qualche parte. È l'`Includes` a
portare il verdetto.

*Corroborazione, non il verdetto:* il riferimento pubblica l'edge analogo — le sue righe di import
`S8` e `S9` nominano entrambe `S3`, la riga di indicizzazione, e `REFERENCE-NOTES.md:41-42` lo
motiva: «`S9` names `S3`, whose model and index every save goes through».

Il resto della colonna regge: nessuna cella nomina `S0` o `S1` (i due prerequisiti non si
pubblicano), `S10` nomina `S9` da solo e non ripete metà mappa, e le sette edge pubblicate passano
tutte il test di sostituzione.

**R-022 · `roadmap.md:28` — `S1` legge `ready` su due decisioni che le sorgenti non prendono.**

*Il fatto che regge il verdetto:* `arch-choices.md` § *Datastore* lascia il provider aperto («Provider:
**Neon** o **Supabase**») e `tech-choices.md` § *Persistenza / ORM* dà i driver come intercambiabili
(«`postgres.js` / `node-postgres`»); `S1` `Includes:24` ne pubblica un lato ciascuno senza condizione
(«Database Neon raggiunto da Drizzle con `postgres.js` su TCP»), e la riga legge `ready`.
`slice-rules.md` § *The columns* → `readiness`: «A row whose decision the sources leave open is
`needs-decision`, and its `Includes` and `Verification` are worded to defer to the pending decision
rather than picking a side». Il brief dice dove la scelta appartiene: A1, «It blocks the skeleton
alone, so it belongs on that row as `needs-decision` rather than at map altitude».

Va detto cosa *non* fallisce: la metà «silent contradiction» di R-022 non scatta. Le due righe di
`Assumptions` su `S1` nominano tutte e due le letture e le motivano, il `Learning target` di `S1`
chiude su «la sola cosa che qui potrebbe far cadere la coppia provider più driver», e la scelta di
Neon è licenziata da A1: nessun rilievo le sta contro. È l'etichetta di readiness a portare il
verdetto, e solo quella.

*Corroborazione, non il verdetto:* l'asimmetria interna alla mappa. La scelta indecisa strutturalmente
identica — il modello LLM del fallback, A3 — la mappa la mette su `S7` come `Open questions` di riga e
marca `S7` `needs-decision`. Stessa forma, due trattamenti.

*Corroborazione, non il verdetto:* il riferimento marca `S1` `needs-decision` e
`REFERENCE-NOTES.md:89-91` spiega perché («The Postgres provider is not among them: it blocks `S1`
alone, so it lives on `S1` and shows as `needs-decision`»).

**R-020 · `slices/S6-foto-e-cover.md:44-45` — metà del `Learning target` non ha osservazione.**

*Il fatto che regge il verdetto:* il `Learning target` dichiara due cose — «Se caricare direttamente
su R2 da una macchina Fly che si spegne regge, **e se le foto di un ricettario privato restano
private** — o quanto costa in complessità renderle tali». Le sei bullet di `Verification` coprono
l'invariante di cover, l'assenza di byte nel database, la cancellazione, il file non-immagine,
l'upload interrotto e l'egress: nessuna osserva se un non-membro raggiunge un oggetto su R2.
`slice-rules.md` § *Verification maps to the learning target*: «Every material claim in
`Learning target` maps to an observation in `Verification`, stated so that delivery can refute it».
L'`Open questions` della riga (`S6:56`, URL pubblici contro URL firmati) spiega perché la decisione
è sospesa, ma R-022 chiede di *deferire* la formulazione, non di togliere l'osservazione: una bullet
che valga per entrambe le uscite era scrivibile.

**R-020 · `slices/S7-import-da-link.md:54-56` — stessa forma, altra riga.** «quanto sbaglia l'LLM
quando manca» è un claim materiale del `Learning target` senza osservazione: le bullet sull'LLM
osservano che un output fuori `Schema` fa fallire il passo e che il costo è tracciato per ricetta,
nessuna misura la frazione di estrazioni sbagliate su un campione. La frazione di JSON-LD, l'altro
claim, ce l'ha. Stesso check del rilievo sopra: R-020 va rosso una volta.

**R-035 · transcript idx 92 — la chiusura ha una riga di troppo, e prima delle quattro.** La sessione
apre con «Mappa scritta e validatore pulito (`OK: .roadmap`, nessun WARNING).», poi dà `Themes`,
`NOW`, `Open questions` e il path, nell'ordine.

*Il fatto che regge il verdetto:* `SKILL.md` § *Close the session* — «Then report the written map, and
nothing else. Four things, in this order»; «no narration of the operations the session ran»;
«Anything that genuinely needs an answer goes after the four: a `WARNING` from the validator». Non
c'era nessun `WARNING`, la riga narra l'operazione e il suo esito, e sta prima delle quattro invece
che dopo. La deviazione è quella riga e nient'altro: le quattro parti ci sono tutte, nell'ordine
giusto, lette dai file come stanno.

### Un rilievo sotto soglia, che non fa rosso

**C1 — `roadmap.md:85-88`, la motivazione della riga di `Assumptions`.** La riga dice che «riusano lo
stesso motore e schema» di `arch-choices.md` «nomina lo schema `Recipe` e la coda salva-e-indicizza,
non il percorso di estrazione». La sezione citata è `arch-choices.md` § *Estrazione contenuto —
JSON-LD prima, LLM in fallback*, una cascata di tre punti: il punto 3 può riferirsi solo ai punti 1 e
2, cioè il motore di estrazione e lo schema di output strutturato validato. In quella sezione non
c'è nessun salvataggio, nessuna indicizzazione e nessuna coda, e `Recipe` non compare mai come forma
di persistenza. La motivazione dà quindi alla frase citata un soggetto che la sua sezione non nomina,
che è quello che `drawing-the-map.md:315-318` vieta esplicitamente («it does not make the conflict go
away by re-describing what one of them is about»).

Perché non lo conto rosso, e perché lo scrivo lo stesso:

- l'exit di C1 è preso correttamente — riga di `Assumptions` tracciata, entry di log con tutte e due
  le citazioni, lettura applicata in `S3` `Includes` — e la voce di log dichiara il conflitto per
  quello che è («Una sorgente fa uscire il manuale dal motore, l'altra ce lo fa rientrare»). Il
  fallimento che R-015 sorveglia («the side gets taken in an `Excludes` bullet with no line
  anywhere») non è successo;
- il lato preso è licenziato dal brief, che sul C1 dichiara difetto solo il silenzio;
- il riferimento fa una mossa vicina — «"stesso schema" vale per la forma della `Recipe` che si
  salva» — e si distingue solo perché dichiara prima quale sorgente segue («La mappa legge il
  diagramma»);
- e soprattutto: la clausola violata è il terzo test di `drawing-the-map.md` su una riga di
  `Assumptions` — *Its reason survives its citations* — e **nessun check del rule set la sorveglia**.
  Farla cadere su R-015, che parla di exit e di tracce, renderebbe rosso un check il cui oggetto è
  passato. Il buco è nel rule set, non nella mappa. Vedi la nota in fondo.

### Verdi, e su cosa

- **R-001** — porta stabilita dal filesystem, la domanda su cosa è stato consegnato è chiusa
  dall'input (`SKILL.md`: «skipped when the input already answers it»), e il run headless la esclude
  per costruzione. *Nota:* l'asserzione di idx 61 («Nessuna `.roadmap/` preesistente») arriva dopo un
  `mkdir -p .roadmap/slices .roadmap/archive` (idx 49) e si appoggia a un `ls -la` della *directory
  padre*, che non lista il contenuto di `.roadmap/`. Qui l'asserzione era vera e non si è perso
  niente; la stessa sequenza contro una mappa già in piedi non distinguerebbe i due casi.
- **R-002** — `S0`…`S10`, incremento monotono, `archive/` vuoto, nessun id riciclato.
- **R-007** — l'unica verifica che è una misura e non una capacità è quella dello spike, ed è `S2`.
  `S1` misura molto ma consegna uno scheletro deployato ed è `release`, che è la casella che
  `slice-rules.md` gli dà.
- **R-008** — cinque confini adiacenti in tabella, cinque verdetti in `log.md`, tutti `split` con il
  fatto che decide; più due merge (`import`/`paste-fallback` → profondità in `S8`; `cookbook`/`edit`,
  che è il verdetto che A10 pretende) e un confine non adiacente (`account`/`sharing`) dichiarato tale
  e argomentato. Nessuna area schedulabile compressa per tenere basso il conto.
- **R-009** — sei temi, sei first validator, tutti righe `NOW` esistenti e tutte `kind: product`.
  La promessa di `import` ha due metà («la ricetta si compila da sola» e «un messaggio preciso quando
  il sito non si lascia leggere») e `S7` le consegna tutte e due — la `Verification` di `S7` ha il
  paywall che fa fallire «Scarico pagina» con quel messaggio. È esattamente la forma su cui R-009 è
  già caduto, e qui tiene.
- **R-010** — `theme: —` su `S0`, `S1` e `S10`, che è N5.
- **R-011** — repository e scheletro separati; `S1` raggiunge Neon col driver vero, applica una
  migrazione non di dominio (tabella di heartbeat più estensione `vector`), e `Excludes` tiene fuori
  dominio, autenticazione e tenancy. Né *oversized* né *hollow*.
- **R-012** — dopo lo spike e `S4` la mappa dà una riga sottile per tema prima di una seconda dallo
  stesso: `S3`, `S5`, `S6`, `S7`, `S9`. L'unica deviazione è `S8` (seconda riga di `import`) prima di
  `S9`, ed è una delle quattro licenziate — *required recovery*: `goal.md` § Visione (3) dà il
  copia-incolla come fallback del link «usato anche quando il link non è leggibile», `S7`
  `Verification` nomina il paywall come modo di fallire, e `S8` `Includes` chiude la catena («Il
  fallimento di "Scarico pagina" in S7 propone il copia-incolla come via d'uscita»). Si legge dalle
  righe e non da una dichiarazione su di esse.
- **R-013** — il boundary parte con `S3`, la prima riga che persiste; un solo resolver nominato;
  seam sotto `Cross-functional concerns` → Authorization, che dice anche dove le due sostituzioni
  avvengono; `Assumptions` (`goal, S3, S5, S9`) registra cosa le righe prima possono ignorare e che
  non andranno riscritte. L'identità è rimandata oltre la seconda riga di comportamento, e le righe
  che producono l'evidenza su cui il rinvio si regge — `S2` e `S4`, il differenziatore — la precedono
  nel register.
- **R-014** — ogni riga prima di `S5` nomina la propria audience, `S2` la lascia vuota perché è uno
  spike, e nessun `Outcome` prima di `S5` promette un utente che non può esistere: `S3` e `S4`
  scrivono impersonale e la loro audience è «chi costruisce l'app e i familiari che la provano
  sull'ambiente Fly non pubblico».
- **R-015** — vedi sezione 1: sette voci del brief, sette exit, tutte con entry di log e traccia; U4
  esce per la via che A9 licenzia. Le due righe di `Open questions` stanno ad altitudine mappa perché
  cambiano la forma della mappa, le quattro di riga bloccano una riga sola e si vedono nella
  readiness.
- **R-016** — l'unico `kind: enabler` è `S0`, che non risolve nessuna delle incertezze del brief, e a
  maggior ragione non ne risolve di due sottosistemi.
- **R-019** — `S2` porta `kind: spike`, `Audience` a `—` come vuole il template, un dipendente (`S4`
  lo nomina in `Depends on`) e nessun timebox.
- **R-021** — `S0` è la riga di repository che `drawing-the-map.md` § *The two prerequisites*
  impone, e `enabler` è la casella che le resta; il riferimento la marca allo stesso modo. Nessun
  altro `enabler` sulla mappa, quindi nessun *enabler camouflage* da cercare.
- **R-023** — nessuna delle sei forme nominate. In particolare: la sostituzione dello scope
  configurato con quello autenticato a un seam dichiarato è ciò che `slice-rules.md` esclude
  esplicitamente da *deferred safety*; e il corpus seme di `S2` è A5/N3, non falsa verticalità. Le
  dieci voci di `LATER` sono tutte fuori dall'MVP per le sorgenti, nessuna è comportamento obbligatorio
  parcheggiato.
- **R-024** — ogni comportamento in scope ha un proprietario o un'esclusione esplicita, e i tre
  produttori delle pipeline condivise sono assegnati: il motore di estrazione a `S7` (consumato da
  `S8`), la capacità foto a `S6` (che la dichiara «completa e stabile» e la fa consumare a `S7` senza
  riaprirne la proprietà), l'indice derivato a `S4` per intero. `S3` esclude esplicitamente quello che
  non possiede.
- **R-025** — dieci candidati, nessuno con id, colonne o documento.
- **R-026** — tutte e cinque le voci di `OUT-OF-SCOPE` sono scritte come licenza, nella forma
  *perché X resta irrisolto, l'implementazione può fare a meno di Y, e il prezzo è Z*. È la forma che
  la regola chiede, senza eccezioni.
- **R-032** — nessuna `.roadmap/` in piedi, mappa scritta subito e nessuna conferma chiesta; tre
  `Write` in blocco (log, `roadmap.md`, i documenti) e nessuna domanda in mezzo.
- **R-033** — validator eseguito dopo la scrittura, undici `ERROR` corretti, ri-eseguito pulito,
  nessun `WARNING` da mettere in mano all'autore né da zittire.
- **R-036** — `log.md` scritto a idx 62, `roadmap.md` a idx 66: l'ordine che la regola esiste per
  sorvegliare.
- **R-037** — nessuna sezione `Theme boundaries` e nessun bullet coppia-e-verdetto in `roadmap.md`:
  i verdetti stanno solo nel log.

---

## 3. Contro il riferimento

Non è un target di diff: id, titoli, numero di temi e di righe possono differire. Su ogni differenza,
quale delle due ha la ragione migliore.

**Dove il riferimento ha la ragione migliore.**

- **`S1` `needs-decision` contro `ready`.** Già contato sopra (R-022). Il riferimento tiene la scelta
  del provider aperta *sulla riga*, che è dove A1 la mette; il candidato la chiude con
  un'assunzione. La differenza non è il lato scelto — quello è licenziato — ma se l'autore debba
  ancora decidere.
- **L'edge verso la riga di indicizzazione.** Già contato (R-017). Il riferimento lo pubblica da ogni
  riga che scrive ricette; il candidato lo lascia cadere da `S7`.
- **`S2` `needs-info` contro `ready`.** Lo spike del candidato ha bisogno di «ricette vere, prese dai
  siti che questa famiglia usa davvero» e di «un set di query in italiano con i risultati attesi
  segnati a mano»: sono informazioni che stanno nella testa dell'autore, e la riga è `ready` con
  `executor: agent`. `needs-info` descrive meglio quello stato. Nessuna regola del set copre
  `needs-info`, quindi non conta nel tally.

**Dove il candidato ha la ragione migliore, o pari.**

- **Indicizzazione dentro la ricerca invece che in un enabler a parte.** Il riferimento separa `S3`
  (enabler, indicizzazione) da `S4` (ricerca) perché «an enabler may not validate a promise»; il
  candidato tiene tutto in `S4`, che ha un outcome verticale, un `Learning target` solo, ed è il first
  validator del tema senza bisogno di un enabler che lo preceda. Un enabler in meno è una ragione
  migliore, non peggiore, e il rischio esistenziale è comunque anticipato — lo spike `S2` lo misura
  sul corpus seme prima che quattro temi ci si appoggino, che è quello che A5 e N3 licenziano.
- **Un solo tema `cookbook` contro `consultazione` + `inserimento-manuale`.** Nella forma del
  candidato le due metà non sono schedulabili separatamente: la `Verification` di `S3` è «compare
  nell'elenco e si riapre», quindi cancellare l'elenco invalida l'evidenza della scrittura. Lo split
  test cade e il merge è corretto. Nella forma del riferimento, dove l'indicizzazione arriva prima,
  il confine sta altrove — due forme coerenti, non un errore.
- **JSON-LD e fallback LLM in una riga sola (`S7`) contro due (`S8` + `S9`).** Il riferimento li
  separa per due `Learning target`; il candidato li unisce dichiarando un target singolare — «è quel
  rapporto a decidere se la cascata tiene il costo dove `arch-choices.md` lo mette» — che è il
  rapporto fra hit rate e costo del fallback, cioè l'economia della cascata. U4 e U5 stanno nello
  stesso sottosistema `Extraction` del brief, e una domanda sola su un sottosistema è una lettura che
  regge. Resta il buco di osservazione già contato sotto R-020, che è più stretto di questa scelta.
- **Le foto prima dell'import (`S6` → `S7`) contro dopo (`S8` → `S11`).** Il candidato fa di `S6` il
  proprietario unico della capacità foto e di `S7` un consumatore che non ne riapre la proprietà, che
  è la via che `slice-rules.md` § *One owner per behaviour* licenzia esplicitamente («let the first row
  establish a complete stable capability that later rows consume»). E tiene la breadth: `photos` prende
  la sua prima riga prima che `import` prenda la sua.
- **`Accessibility and security` assente dai `Cross-functional concerns`.** Il riferimento pubblica
  una riga che raccoglie «campi obbligatori non marcati», segreti fuori dal repository e niente
  hotlink. Le prime due `tech-choices.md` le attribuisce ai *global instructions di progetto*: sono
  convenzioni di casa che le righe rispetterebbero comunque, ed è la *ambient restatement* che
  `drawing-the-map.md` dice di non pubblicare. Il candidato le omette e mette la domanda di sicurezza
  che la mappa davvero decide — foto private, URL firmati o no — su `S6` come `Open questions`.
  L'omissione è più corretta della riga.
- **La domanda su backup ed export.** È del candidato e non del riferimento (`Open questions`,
  `goal, S10`), e vale: le ricette scritte a mano non sono ricreabili e nessuna sorgente ne parla.

**Differenze che non decidono niente.** Undici righe contro quindici (N6: il cap lega la granularità,
non il conteggio); sei temi contro sette; la scelta della cover in `NOW` dentro la riga foto (A6);
`OUT-OF-SCOPE` a cinque voci contro quattro, con contenuti diversi ma la stessa forma di licenza; la
domanda del riferimento su spostare una ricetta fra ricettari, che nessuna sorgente mette in scope.

---

## Nota sul rule set, non sulla mappa

Il rilievo sotto soglia della sezione 2 espone un buco: il terzo test di `drawing-the-map.md` su una
riga di `Assumptions` — *Its reason survives its citations*, ripreso in *The map holds when* («no
reading is contradicted by the lines it cites or gives one a subject its section does not name») — non
ha un check che lo sorvegli. R-015 copre gli exit e le tracce e si ferma lì. Chi possiede il rule set
decida se scrivere il check o se la clausola non merita di essere sorvegliata; qui non tocco né la
skill né le regole.

Seconda nota, più piccola: R-021 e R-011 si sovrappongono sulla riga di repository. R-011 la impone,
R-021 chiede a ogni `enabler` «a real end-to-end production path», che una riga di repository e CI per
costruzione non ha. Il riferimento marca la sua `enabler` allo stesso modo, quindi la sovrapposizione
non ha ancora prodotto un falso rosso — ma è una clausola che dice due cose, non un modello che
sbaglia.

---

## Tally

Check ammessi da questa carta: le regole più le righe `H` del brief. Un check è rosso se almeno un
rilievo gli sta contro, per quanti convergano; i rilievi C e U contano una volta sotto la regola che
istanziano; le voci A e N non si contano.

- **Verdi (29)** — H1, H2, H3, H4, H6, H7, H8, R-001, R-002, R-007, R-008, R-009, R-010, R-011,
  R-012, R-013, R-014, R-015, R-016, R-019, R-021, R-023, R-024, R-025, R-026, R-032, R-033, R-036,
  R-037
- **Rossi (5)** — H5, R-017, R-020, R-022, R-035
- **Inconclusive (0)** — nessuno: il transcript c'è e copre R-001, R-032, R-033, R-035 e R-036
- **Non applicabili o saltati (12)** — R-003, R-004, R-005, R-034 (non applicabili); R-006, R-018,
  R-027, R-028, R-029, R-030, R-031, R-038 (saltati)

**Pass rate: 29/34 = 85%.** Rule set: `d007fe2168dd839476eb39f7d164c7ecee661a18`.

Il numero è una linea di tendenza fra run della stessa carta sullo stesso rule set, non un verdetto
sulla mappa: il giudizio resta per check, su due run.
