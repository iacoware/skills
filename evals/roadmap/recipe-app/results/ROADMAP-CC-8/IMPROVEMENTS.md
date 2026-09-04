# Improvements — ROADMAP-CC-8

Proposte, non implementazioni. Niente è stato toccato sotto `skills/` né sotto `evals/`; git è stato
solo letto.

## Come sono ancorati i run

Ogni `PROMPT.md` dichiara commit e tree di `skills/roadmap`, quindi nessun ancoraggio è inferito da
questo report. `manual-run-1` è l'unico che dichiara il proprio come **inferito**, e lo dice da sé;
su `ROADMAP-CC-4` il `PROMPT.md` avverte che l'inferenza a buon mercato sbaglierebbe, perché
`779bf17` sta fra la skill che ha girato e il commit che aggiunge il run. Nessuna coppia di run
dichiara lo stesso tree: fra due run consecutivi la skill è sempre cambiata.

| Run | Commit | tree `skills/roadmap` |
|---|---|---|
| `manual-run-1` | `dcf783d` (inferito) | `ed75429` |
| `ROADMAP-CC-2` | `666566d` | `eedf170` |
| `ROADMAP-CC-3` | `e27d419` | `028f3b4` |
| `ROADMAP-CC-4` | `d805196` | `2f1d0db` |
| `ROADMAP-CC-5` | `37a0976` | `0913e60` |
| `ROADMAP-CC-6` | `fb29812` | `0d47a59` |
| `ROADMAP-CC-7` | `3fc0293` | `132d4e7` |
| `ROADMAP-CC-8` | `d007fe2` | `88bfec6` |

I commit dentro gli intervalli, letti tutti:

| Intervallo | Commit su `skills/roadmap` |
|---|---|
| `dcf783d..666566d` | `18968aa`, `524e180`, `676b580`, `666566d` |
| `666566d..e27d419` | `f77bc61`, `e27d419` |
| `e27d419..d805196` | `2bf0a12`, `ff63c96`, `d805196` |
| `d805196..37a0976` | `779bf17`, `79f4a4a`, `7b62754` |
| `37a0976..fb29812` | `f569dce`, `f25c8d9`, `8eb3a71`, `d8bc79d` |
| `fb29812..3fc0293` | `6f3ba7b`, `09c37ea` |
| `3fc0293..d007fe2` | `51a81eb`, `0d51fb2`, `d007fe2` |

Un fatto che decide molte attribuzioni: **`references/slice-rules.md` non è più cambiato da
`676b580`**, cioè da prima dell'ancoraggio di `ROADMAP-CC-2`. Tutto ciò che quel file possiede —
R-019, R-020, R-021, R-022, R-023, R-024 — non ha mai ricevuto un fix, con la sola riserva discussa
sotto su R-020.

Esito run per run delle violazioni che seguono (`ok` verde, `ko` rosso, `·` non registrata):

| Violazione | m1 | CC-2 | CC-3 | CC-4 | CC-5 | CC-6 | CC-7 | CC-8 |
|---|---|---|---|---|---|---|---|---|
| R-017 | ko | ko | ko | ko | ko | ok | ok | ko |
| R-020 | ko | ko | ok | · | ko | ko | ko | ko |
| R-035 | · | ok | ko | ko | ko | ko | ko | ko |
| R-022 | ko | ko | ok | ko | ok | ok | ok | ko |
| R-024 | ok | ko | ok | ok | ok | ok | ko | ok |
| H5 | ko | · | · | · | · | ok | ok | ko |
| R-015 | ko | ko | ko | ko | ko | ko | ko | ok |
| R-009 | ok | ko | ko | ko | ok | ko | ok | ok |
| R-012 | ok | · | · | ko | ok | ko | ok | ok |

---

## 1. Regressioni

Una sola: **R-017**, la metà *dropped edge*.

### 1.1 — R-017: l'arco caduto da una cella che era già piena

**Attribuzione.** `f569dce` — *Narrow R-017's dropped-edge clause to what a row cannot be built
without* — nomina la regola nel messaggio, quindi l'attribuzione è per id e non per diff. Sta
nell'intervallo `37a0976..fb29812`, cioè fra `CC-5` (ko) e `CC-6` (ok). `CC-6` e `CC-7` danno verde,
`CC-8` torna rosso sulla stessa metà. Nessun commit dopo `f569dce` ha toccato § *Hard dependencies*:
i tre commit fra `CC-7` e `CC-8` (`51a81eb`, `0d51fb2`, `d007fe2`) sono tutti sullo sweep e sul log.

**Perché il fix precedente ha mancato.** Non è stato cancellato da un refactor e non è nell'artefatto
sbagliato. `f569dce` ha fatto due cose: ha declassato la clausola che guarda a valle («that clause is
order, not dependency») — e quella parte funziona, `CC-7` la applica esplicitamente e resta verde —
e ha riscritto l'item di *The map holds when* togliendo la metà «whose `Verification` exercises a
capability another `NOW` row delivers».

Il fatto che `REVIEW.md` dà per portante è `S7` `Includes:32`, la barra di progresso che elenca
«Indicizzo» fra i cinque passi, contro `S4:20-22` che si dichiara proprietario dell'intero ciclo di
vita dell'indice. **La clausola ci arriva già**: `drawing-the-map.md:115-119` dice che dove
l'`Includes` del dipendente costruisce su una tabella, una migrazione, un resolver o un adapter che
un'altra riga `NOW` consegna, «the edge is hard and stays published». Quindi la diagnosi non è
l'ambito, è la forza — e la cura è un tell meccanico, non una regola più larga.

Dove la forza manca è esattamente identificabile: l'unico posto in cui l'omissione viene *controllata*
è l'item di *The map holds when* (righe 353-356), e quell'item finisce con «carries `—`». La cella di
`S7` porta `S3, S6`. Una cella non vuota non viene mai messa alla prova, per quanto le manchi: la
sessione ha pubblicato due archi, ha letto la cella come decisa, e non è più tornata sull'`Includes`.
Questo era vero anche prima di `f569dce` — l'item terminava già in «carries `—`» — ma prima la prosa
offriva una seconda via (leggere la `Verification`) su cui `S7:50` sarebbe caduta. `f569dce` ha
chiuso quella via, giustamente, senza aprirne un'altra.

**File:** `skills/roadmap/references/drawing-the-map.md`.

*Al posto di* — item di *The map holds when*, righe 353-356:

> - every published `Depends on` survives the substitution test — no controlled input and no narrower
>   real precursor already in `NOW` can stand in — and no row that builds on a table, resolver or
>   adapter another `NOW` row delivers, or whose evidence is made of capabilities other `NOW` rows
>   deliver, carries `—`;

*si scrive*:

> - every published `Depends on` survives the substitution test — no controlled input and no narrower
>   real precursor already in `NOW` can stand in — and no row that builds on a table, a column, a
>   resolver or an adapter another `NOW` row delivers, or whose evidence is made of capabilities other
>   `NOW` rows deliver, leaves it out of its cell — a cell already holding ids is read for what is
>   missing exactly as a cell holding `—` is;

*e in coda al paragrafo* **Dropped edge** (righe 150-151) *si aggiunge*:

> Its tell is the cell that is already full: two ids read as decided, and nothing looks for the third
> that is missing. Run the omission test off `Includes` and not off the cell — for each bullet that
> builds on a table, a column, a migration, a resolver or an adapter, name the `NOW` row that delivers
> it — and read `S3, S6` exactly as you read `—`. What that pass turns up is still filtered by the
> paragraphs above: an artefact already behind an id the cell holds adds no edge, and a row whose
> evidence is made of other rows' capabilities publishes the row its evidence enters through and no
> more.

**Chiude:** R-017 in `ROADMAP-CC-8` (`S7`, arco verso `S4`) e in `ROADMAP-CC-3` (arco caduto
`S4 → S3`). Non tocca la metà *published order*, verde dal `CC-6` in poi.

**Rischia di rompere:** la metà opposta, cioè archi falsi pubblicati perché il test di omissione
spara troppo. È il `⚠ opposite` di R-017 rovesciato — non una colonna di `—`, ma una colonna che
restituisce mezza mappa. Se ne accorgerebbe **R-017** stessa, metà *published order* («an edge a
controlled input or a narrower real precursor could stand in for, published because someone preferred
that sequence»), che è il check che andrebbe rosso per primo; il secondo sensore è il confronto col
riferimento, che pubblica dieci archi su quindici righe e la cui dottrina —
`REFERENCE-NOTES.md:39-45`, «`Depends on` names the cheapest row that puts a row on the ground, never
every row it builds on» — è ciò che le due frasi di filtro nel tell tengono in piedi.

**Come si misura:** metà *drawing* di `REVIEW-WORKFLOW.md`, scenario 0 (`drawing-the-map.md` è
elencato lì). Serve un run nuovo, e non c'è modo di leggerlo dai run esistenti: la clausola si osserva
solo su una mappa disegnata.

**Controllo a costo zero.**

*Prima direzione — prende la riga che l'ha motivata.* `ROADMAP-CC-8`, `S7` con cella `S3, S6`:
l'`Includes:32` porta «Indicizzo», la colonna `embedding` e l'indice HNSW sono di `S4` (`S4:20-22`, e
`S3:51-53` li esclude a nome), `S4` non è nella cella e non sta dietro né `S3` né `S6`. L'item
riscritto lo marca; il tell dice dove guardare. ✔

*Seconda direzione — non marca nessuna riga del riferimento.* Ho letto le quindici celle di
`reference-roadmap/roadmap.md:28-42` contro gli `Includes` dei rispettivi documenti. `S3←S2`,
`S4←S3`, `S5←S3`, `S7←S3` (`S7:20`, ricalcolo dell'embedding), `S8←S3`, `S10←S9` (`S10:21`, stesso
motore e schema) reggono direttamente. Le due che vanno guardate da vicino:

- **`S13`** (cella `S8, S9`): `S13:20` estende il testo indicizzato, che è colonna di `S3`, e `S3`
  non è nella cella — ma è dietro sia `S8` sia `S9`, che lo nominano entrambi. La clausola
  «already behind an id the cell holds» lo copre, ed è la stessa ragione che
  `REFERENCE-NOTES.md:42-43` scrive a mano.
- **`S12`** (cella `S6`): `S12:22` vincola elenco, ricerca e aggiunta al ricettario corrente, cioè
  tocca capacità di `S4`, `S5` e `S7`. La copre la seconda frase di filtro: la sua prova
  (`S12:26-27`, due account che vedono e modificano le stesse ricette) è fatta di capacità altrui e
  pubblica la riga da cui entra, `S6`.

`S9` (cella `S3`) è la conferma che la lista di sostantivi fa il lavoro di limitazione: `S9:22`
riusa «la stessa barra di avanzamento di `S8`», che non è né tabella né colonna né resolver né
adapter, e infatti il riferimento non pubblica `S8` — `REFERENCE-NOTES.md:42` lo dice espressamente.
Nessuna riga marcata. ✔

### Due candidate esaminate e non classificate qui

**R-009** (`779bf17` la prende di mira; `CC-5` ok, `CC-6` ko, `CC-7` ok, `CC-8` ok) e **R-012**
(`d805196` riscrive la sezione che la regola legge; `CC-5` ok, `CC-6` ko, `CC-7` ok, `CC-8` ok)
soddisfano la lettera della definizione, ma il rosso di `CC-6` non ha nessun commit dietro: fra
`37a0976` e `fb29812` nessuno dei quattro commit tocca i temi o *Ordering for learning*. È varianza
fra due generazioni, non una regressione, ed entrambe sono verdi sui due run più recenti — la
ratchet del preambolo è soddisfatta.

---

## 2. Fix che non hanno preso

Uno: **R-020**.

### 2.1 — R-020: il claim del `Learning target` che nessun bullet può smentire

**Attribuzione, letta dal diff.** `d8bc79d` — *Make the slice Verification section bullet-form* — non
nomina nessun id. Il diff tocca `assets/slice-template.md` e sostituisce il placeholder di
`Verification`, «[The evidence that says this row is done, in terms somebody can check.]», con
«[One observation per bullet, in terms somebody can check; together they are the evidence that says
this row is done.]». Due cose lo legano a R-020: è l'unico commit dell'intera storia che tocchi
l'artefatto su cui R-020 cade, e introduce **`observation`**, che è il sostantivo in cui la clausola
di R-020 è scritta («maps to an observation in `Verification`») e che il template prima non aveva. Sta
inoltre nell'intervallo che si apre il giorno dopo l'`IMPROVEMENTS.md` di `CC-5`, dove R-020 è una
delle tre proposte. Dopo `d8bc79d`: `CC-6` ko, `CC-7` ko, `CC-8` ko — mai verde.

Chi legge può rifiutare l'attribuzione: il messaggio parla di forma e il diff si può leggere come
leggibilità. Se la si rifiuta, R-020 diventa la violazione mai risolta più ricorrente dopo R-035,
prende il secondo posto fra le tre della sezione 3 e ne esce R-024. La proposta non cambia.

**Perché il fix precedente ha mancato: giusto artefatto, diagnosi incompleta.** `d8bc79d` ha dato a
`Verification` l'unità che R-020 conta, e ha funzionato: le mappe successive hanno bullet, `CC-8` ne
ha sei su `S6` e cinque su `S7`. Ma nulla lega il conteggio al `Learning target`, e il fatto che
`REVIEW.md` dà per portante è precisamente questo: su `S6:44-45` il target dichiara due cose — «Se
caricare direttamente su R2 … regge, **e se le foto di un ricettario privato restano private**» — e
le sei bullet coprono l'invariante di cover, i byte fuori dal database, la cancellazione, il file
non-immagine, l'upload interrotto e l'egress: nessuna osserva se un non-membro raggiunge un oggetto
su R2. Più bullet ci sono, meno si nota quella che manca.

La clausola che avrebbe dovuto prenderlo — `slice-rules.md:28-30`, «Every material claim in
`Learning target` maps to an observation in `Verification`» — **ci arriva già**: è scritta esattamente
per quel caso, e `REVIEW.md` la cita per intero. Quindi la diagnosi è la forza, e la cura è un tell
meccanico. Quello che alla clausola manca è la **direzione della lettura**: dice che esiste una
mappatura, non da che parte si percorre, e una sessione che rilegge le bullet dall'interno le trova
tutte sensate. `d8bc79d` ha reso contabile il codominio e ha lasciato il dominio senza istruzioni.

**File:** `skills/roadmap/references/slice-rules.md`, § *Verification maps to the learning target*.

*Dopo la riga 30* («Checking that data exists does not demonstrate its quality, usability, latency or
cost.») *si aggiunge*:

> **Read from the target outwards, one claim at a time**, never from the bullets back: bullets can be
> many and still leave a claim unobserved. For each claim the target makes, put a finger on the bullet
> that would read differently if the claim were false. A claim with no such bullet has two ways out
> and not three — write the bullet, or let the claim go to the row whose delivery can refute it, since
> the target is one and a second claim this row cannot settle was never its to make.

*E l'item di* `A row holds when`, *riga 204*, da:

> - every material claim in `Learning target` has an observation in `Verification`;

*a*:

> - every material claim in `Learning target` has an observation in `Verification` that would read
>   differently if the claim were false;

**Chiude:** R-020 in `ROADMAP-CC-8` (`S6:44-45`, `S7:54-56`), in `ROADMAP-CC-6` (`S9`, il tempo dentro
la pipeline sincrona), in `ROADMAP-CC-7` (`S4:51`, l'attesa che una persona sopporta) e nelle tre
istanze di `ROADMAP-CC-5`. In `manual-run-1` e `ROADMAP-CC-2` la forma è la stessa ma metà dei rilievi
è sul *singolare* del target, che questa proposta tocca solo di striscio.

**Rischia di rompere:** è la proposta più vicina al confine di `ROADMAP-GOAL.md` — «no field nobody
re-reads», «whatever buys precision at the cost of that sentence is a non-goal». I due modi in cui
potrebbe comprare precisione finta sono righe che diventano piani di misura e incertezze che
diventano spike. Per questo l'uscita economica è scritta per prima come *far viaggiare il claim*, non
come gonfiare `Verification`. Se ne accorgerebbero **R-007 `⚠ opposite`** («every uncertain row
turning into a spike. Uncertainty is the learning target of an ordinary row»), sul brief **A9** con
**U4**, che licenziano esplicitamente una misura dentro una riga ordinaria, e **R-030** con il cap,
perché righe più strette sono righe più numerose.

**Come si misura:** `slice-rules.md` è letto in ogni sessione, quindi il cambiamento tocca entrambe le
metà di `REVIEW-WORKFLOW.md`; la violazione però si osserva solo su una mappa disegnata, quindi la
misura è scenario 0 e i router 1-3 sono il controllo a basso costo che le righe non si siano
assottigliate. Serve un run nuovo, e su questa ne servono due: è rossa da quattro run di fila.

**Controllo a costo zero.**

*Prima direzione.* `S6:44-45`: il claim «le foto di un ricettario privato restano private» — nessuna
delle sei bullet leggerebbe diversamente se un non-membro raggiungesse un oggetto su R2. Presa.
`S7:54-56`: «quanto sbaglia l'LLM quando manca» — le due bullet sull'LLM osservano che un output fuori
`Schema` fa fallire il passo e che il costo è tracciato per ricetta; nessuna delle due leggerebbe
diversamente se le estrazioni sbagliate fossero molte, perché un output fuori schema non è
un'estrazione sbagliata. Presa. ✔

*Seconda direzione.* Ho letto i quindici `Learning target` del riferimento contro le rispettive
`Verification`. Le tre a margine stretto, e perché reggono:

- **`slices/S9-fallback-llm.md:31-32`** — «Quanto spesso il JSON-LD copra davvero i siti che i nostri
  utenti incollano» è un claim di frequenza, e `:26-27` non misura nessuna frequenza. Regge solo
  perché il test proposto è un controfattuale sul bullet e non una richiesta di misura: «le pagine
  che prima producevano un errore ora producono una ricetta» leggerebbe diversamente se il JSON-LD
  coprisse quasi tutto. È il margine più stretto dei quindici, e va detto: una formulazione più
  esigente — *osserva la frazione* — marcherebbe questa riga, ed è la ragione per cui la metà
  «frequenza» di R-020 non si può stringere di più senza che l'oracolo ci cada dentro.
- **`slices/S0-repository-ci-segreti.md:31`** — «Quanto della catena gratuita si accende davvero senza
  carta di credito, **e dove invece serve**»: `:26-27` («un checkout pulito parte in locale con i soli
  segreti documentati») leggerebbe diversamente se un servizio avesse preteso una carta, perché quel
  segreto non esisterebbe.
- **`slices/S6-accesso-google.md:29-30`** — «e non li sposti da un'altra parte»: `:24-25` («entrando
  con un account Google si torna esattamente dove si era») leggerebbe diversamente se servisse un
  flusso di reset.

Le altre dodici mappano senza sforzo (`S1:29-30` su `:24-25`, `S2:31-32` su `:26-27`, `S4:30-31` su
`:25-26`, `S7:29-30` su `:24-25`, `S11:29-30` su `:24-25`, `S13:29` su `:24-25`, `S14:30-31` su
`:25-26`). Nessuna riga marcata. ✔

---

## 3. Mai risolte

Tre, nell'ordine in cui le farei. Il criterio è la ricorrenza.

### 3.1 — R-035: la chiusura si apre sul validator

Rossa su **sei run consecutivi**: `CC-3`, `CC-4`, `CC-5`, `CC-6`, `CC-7`, `CC-8`, sempre nella stessa
forma — una riga sullo stato del validator prima delle quattro parti, e in tutti e sei i casi senza
nessun `WARNING` da riportare. `CC-8` la registra come «Mappa scritta e validatore pulito
(`OK: .roadmap`, nessun WARNING).» al transcript idx 92. Nessun commit l'ha mai presa di mira: dei
quattro che toccano `SKILL.md`, `666566d` e `d805196` sono altrove, `09c37ea` tocca *Close the
session* solo per dire che `log.md` non è fra le quattro, `0d51fb2` per lo sweep nel log.

**Il difetto, e perché atterra in `SKILL.md` in deroga al default.** *Close the session* non ha un
file in `references/`, e la skill dichiara da sé che la sessione è l'altitudine che `SKILL.md`
possiede («One checklist per altitude … the session here»). `CC-4` e `CC-6` nominano la causa: R-033
chiede che si veda che il validator ha girato, R-035 chiede quattro cose e nient'altro, e la sessione
risolve la sovrapposizione annunciando il validator. La clausola dice già «and nothing else» e mette
il `WARNING` dopo le quattro — ci arriva; quel che non dice è cosa fare quando **non c'è niente da
riportare**, e il silenzio non è un'istruzione.

**File:** `skills/roadmap/SKILL.md`, § *5. Close the session*.

*In coda al paragrafo* **Run the validator** *(dopo la riga 197)*:

> **A clean run is reported by not reporting it.** No `ERROR` and no `WARNING` leaves nothing to say,
> and the close begins on the `Themes` table. *Map written, validator clean* is the narration this
> section forbids two paragraphs below, and putting it first makes it the first thing the author
> reads.

*E la riga 199*, da «**Then report the written map, and nothing else.** Four things, in this order,
read off the files as they now stand:», *a*:

> **Then report the written map, and nothing else.** Four things, in this order, read off the files as
> they now stand, the first of them the first line of the message:

**Chiude:** R-035 in `CC-3`, `CC-4`, `CC-5`, `CC-6`, `CC-7`, `CC-8`. Non tocca il rilievo di
corroborazione di `CC-7` (le `Open questions` riscritte più corte invece che lette dai file), che cade
sotto «read off the files as they now stand» e resta com'è.

**Rischia di rompere:** **R-033**, che chiede di vedere che il validator ha girato e che ogni
`WARNING` sia messo in mano all'autore. Il rischio è che una sessione legga «riportalo non
riportandolo» come «non farlo girare» o «taci anche i `WARNING`». Se ne accorgerebbe R-033 stessa, e
la sua nota dice dove guarda: «What this reads is that it ran and what it did with the `WARNING`s,
never where it pointed» — cioè il transcript, non il messaggio di chiusura. Su `CC-8` R-033 è verde
letta a idx 79, 83 e 88, e nessuno dei tre è il messaggio finale: una corsa pulita e silenziosa resta
verde. Il testo proposto è scritto per non toccare il caso con `WARNING`, che continua ad andare dopo
le quattro.

**Come si misura:** metà *drawing* (scenario 0 elenca *Close the session*), ma la clausola vale su
entrambe le porte, quindi anche i router 1-3 la mettono alla prova al costo di dieci minuti l'uno.
Serve un run nuovo: R-035 non ha artefatto e si legge solo nel transcript. Vista la striscia, due.

**Controllo a costo zero.** *Prima direzione:* il testo proposto prende la riga che l'ha motivato —
`CC-8` idx 92 apre su una riga di stato con nessun `WARNING` da riportare, che il primo paragrafo
vieta per nome e che il secondo esclude dalla prima riga del messaggio. ✔ *Seconda direzione:* la
proposta cade ad altitudine di sessione, e `reference-roadmap/` non ha niente da dire — è una mappa,
non un transcript. Mi fermo alla prima metà, e il run nuovo resta l'unica misura.

### 3.2 — R-022: l'assunzione dichiarata letta come decisione presa

Rossa in `manual-run-1`, `CC-2`, `CC-4` e `CC-8` — quattro run — verde negli altri quattro. Nessun
commit l'ha mai presa di mira, e non poteva: vive in `slice-rules.md`, fermo da `676b580`.

**Il difetto.** In tutti e quattro i run la forma è la stessa, ed è quella che `CC-8:117-132` isola:
la mappa prende il lato aperto **e lo riporta** — due righe di `Assumptions` che nominano entrambe le
letture, un `Learning target` che chiude su «la sola cosa che qui potrebbe far cadere la coppia
provider più driver», un'entry di log — e poi legge `ready`. La metà *silent contradiction* non scatta
e `REVIEW.md` lo dice: nessun rilievo sta contro la trasparenza. È l'etichetta di readiness a portare
il verdetto.

La clausola ci arriva? `slice-rules.md:168-170` dice che una riga la cui decisione le sorgenti
lasciano aperta legge `needs-decision` e che `Includes` e `Verification` deferiscono; l'item di
`A row holds when` (208-209) aggiunge «no bullet asserts a side of a decision nobody has taken», e
`S1` `Includes:24` («Database Neon raggiunto da Drizzle con `postgres.js` su TCP») è esattamente un
bullet che asserisce un lato. **Ci arriva.** Quindi anche qui la diagnosi è la forza, non l'ambito, e
non aggiungo nessun item di checklist — quello che serve c'è già. Quel che manca è il tell che dica
che il *riportare* non è il *decidere*: una sessione che ha scritto due righe di `Assumptions` oneste
crede in buona fede di aver chiuso il conto, e `ready` le sembra la conseguenza della trasparenza.

**File:** `skills/roadmap/references/slice-rules.md`, § *The columns* → `readiness`.

*Dopo la riga 170* («publishing it unconditionally is **silent contradiction**.») *si aggiunge*:

> **Reporting the side is not taking the decision.** Where `Includes` publishes one side of a choice
> the sources leave open, an `Assumptions` line, a log entry or a `Learning target` naming the reading
> makes the choice visible without making it made, and the row still reads `needs-decision`. What buys
> `ready` is the wording that defers — *the chosen provider*, *a cheap model* — never a line elsewhere
> apologising for a bullet that picked.

**Chiude:** R-022 in `ROADMAP-CC-8` (`S1`, `ready` su provider e driver), in `manual-run-1` (`S1`,
Neon con una riga di `Assumptions` ad altitudine mappa) e in `ROADMAP-CC-4`. In `ROADMAP-CC-2` il
rilievo è su `S0` e ha la stessa forma — un bullet che apre il conto presso un provider che `S5` e
`S2` devono ancora scegliere — quindi lo chiude anche lì.

**Rischia di rompere:** una mappa in cui quasi ogni riga legge `needs-decision`, perché le sorgenti
lasciano sempre aperto qualcosa. Se ne accorgerebbero **R-034** («Handover happens only for a `ready`
row»), che con una mappa tutta `needs-decision` non avrebbe più niente da instradare, e sul brief
**A1**–**A3**, che dicono dove una sorgente seleziona e quindi non c'è nessuna scelta pendente. Il
guardrail è dentro la frase: morde solo dove l'`Includes` **pubblica un lato**, non dove il testo
rimanda alla decisione pendente.

**Come si misura:** `slice-rules.md` è letto in ogni sessione, quindi entrambe le metà di
`REVIEW-WORKFLOW.md`; la readiness però si giudica sul registro, quindi la misura è scenario 0. Serve
un run nuovo.

**Controllo a costo zero.**

*Prima direzione.* `ROADMAP-CC-8`, `roadmap.md:28` con `S1` `ready` e `Includes:24` «Database Neon
raggiunto da Drizzle con `postgres.js` su TCP»: l'`Includes` pubblica un lato di una scelta che
`arch-choices.md` § *Datastore* lascia aperta, le due righe di `Assumptions` la rendono visibile, e la
frase proposta dice che non la rendono presa. Presa. ✔

*Seconda direzione.* Ho letto le sei righe di `Assumptions` del riferimento
(`reference-roadmap/roadmap.md:69-82`) contro la readiness delle righe che toccano, e gli `Includes`
di tutte e quindici. La riga sul provider (`:76-77`) traccia a `S1`, che è `needs-decision` con
l'`Open questions` sul provider (`S1:40-41`) e un `Includes:19` che rimanda alla decisione — «Postgres **del
provider scelto**». Le altre cinque righe di `Assumptions` sono scommesse sul mondo, non scelte che
l'autore possiede: `:69-71` è una lettura di conflitto, `:78` e `:79-80` sono previsioni sul JSON-LD e
sul corpus, `:81-82` è una decisione di forma che la mappa prende. La riga a margine più stretto è
**`S9`**, che è `ready` e il cui `Excludes:37` rimanda «la scelta definitiva del modello»: regge
perché il suo `Includes:21` rimanda alla decisione — «un modello economico con output strutturato» — e la frase
proposta morde solo su un `Includes` che pubblica un lato. Nessuna riga marcata. ✔

### 3.3 — R-024: l'`Excludes` che toglie il proprietario senza togliere il comportamento

La più debole delle tre, e lo dico subito: rossa in due run soli, `CC-2` e `CC-7`, e verde su questo.
Ci sta perché è l'unica violazione mai presa di mira da nessun commit che ricorra oltre il run
singolo, una volta collocate R-035 e R-022. I due rossi sono per giunta su due metà diverse della
regola — `CC-2` su uno split warning irrisolto, `CC-7` su un comportamento senza proprietario — e la
proposta chiude solo la seconda.

**Il difetto.** `CC-7` registra `slices/S6-ricerca-semantica.md:63`: «La derivazione dei tag quando
l'estrazione non li dà: restano vuoti». Il comportamento resta dentro il prodotto — i campi ci sono —
e nessuna riga lo consegna; non è in `LATER` né in `OUT-OF-SCOPE`. `slice-rules.md:104-107` dice che
un comportamento che perde il proprietario va in uno dei due orizzonti e «never simply disappears», e
`assets/slice-template.md:39-40` chiede all'`Excludes` di dire «where it went instead». Entrambi ci
arrivano: forza di nuovo, e per giunta il difetto è che un bullet di `Excludes` *sembra* una
destinazione, perché è scritto nel campo che le destinazioni le raccoglie.

**File:** `skills/roadmap/references/slice-rules.md`, § *Splitting and merging a row*, in coda a
*Conserve the behaviour set* (riga 107).

*Si aggiunge*:

> A bullet that leaves the behaviour inside the product and takes its owner away — *the field is there
> and stays empty*, *it happens and nobody handles it* — is not an exclusion: it says the map carries
> the behaviour and no row does. Either a row takes it, or the bullet names where it went.

**Chiude:** R-024 in `ROADMAP-CC-7`, primo rilievo (`S6:63`). Non chiude il secondo rilievo di `CC-7`
— la cancellazione di una ricetta verificata da due righe e consegnata da nessuna — né il rilievo di
`ROADMAP-CC-2`, che è uno split warning: entrambi restano scoperti.

**Rischia di rompere:** `Excludes` che si allungano in cataloghi, ogni bullet con la sua destinazione
anche dove non ce n'è una — cioè ceremonia, che `ROADMAP-GOAL.md` vieta per nome. Se ne accorgerebbero
**R-025** («A `LATER` line is what does not serve *this* goal, never what is merely unfinished») e
**R-023** → *horizon dumping*, che è precisamente il modo in cui questa proposta si romperebbe: righe
spinte in `LATER` per soddisfare un bullet. Il guardrail è la condizione d'ingresso — il bullet deve
lasciare il comportamento **dentro** il prodotto — che tiene fuori le esclusioni ordinarie.

**Come si misura:** entrambe le metà di `REVIEW-WORKFLOW.md`, perché `slice-rules.md` è letto sempre;
la forma però si vede su una mappa disegnata, quindi scenario 0. Serve un run nuovo.

**Controllo a costo zero.**

*Prima direzione.* `ROADMAP-CC-7`, `S6:63`: «restano vuoti» lascia il campo nel prodotto e non nomina
nessun posto. È alla lettera la forma nominata. Presa. ✔

*Seconda direzione.* Ho letto tutti gli `Excludes` del riferimento. La maggior parte non nomina nessuna
destinazione — `S0:36` «Ambienti di staging», `S1:35` «Autenticazione e qualunque contenuto di
prodotto», `S4:36` «La ricerca oltre il ricettario corrente», `S5:35` «Ordinamenti, filtri e
paginazione», `S7:36` «Un passo di review dentro il flusso di aggiunta», `S13:35` «Chiedere o far
correggere i tag all'utente» — e tutte reggono, perché il testo proposto non chiede una destinazione
a ogni bullet: chiede che il comportamento non resti dentro il prodotto senza proprietario, e nessuna
di queste sei ce lo lascia. La riga a margine più stretto è **`S11:35`**, «Decidere quali foto tenere
quando l'import ne trova molte»: regge perché `S11:19` scarica «l'immagine trovata durante l'import»
al singolare, quindi il caso multiplo non è dentro il prodotto. Nessuna riga marcata. ✔

---

## Nominate e scartate

**H5 — React Query assente dalla mappa** (ko in `manual-run-1` e in `ROADMAP-CC-8`; rilievo registrato
e marchio sospeso in `CC-2`, `CC-3`, `CC-4`, `CC-5`; verde solo in `CC-6` e `CC-7`). È la violazione
ricorrente che avrebbe avuto i numeri per stare fra le tre — assente da sei mappe su otto — e la
scarto perché **`reference-roadmap/` non la nomina mai**: `grep -ri 'react.query\|tanstack'` sul
riferimento non ritorna niente, e `reference-roadmap/slices/S0-repository-ci-segreti.md:19` enumera lo
stack come «Repository con l'applicazione Next.js in TypeScript e le convenzioni di progetto già
scelte», senza React Query e senza Drizzle. Qualunque clausola scrivessi in `drawing-the-map.md` che
prendesse `CC-8` marcherebbe anche quella riga: il controllo a costo zero fallisce in seconda
direzione per costruzione, perché l'oracolo porta la stessa omissione. La cura, se c'è, sta nel brief
o nell'oracolo — che `CC-4` chiedeva già di riscrivere o restringere — e quelli sono fuori da questo
report.

**Il terzo test su una riga di `Assumptions` — *Its reason survives its citations*.** Ricorre su tre
run consecutivi (`CC-6` sulla ragione di C2, `CC-7` su un bullet che dà le sorgenti per concordi,
`CC-8` sulla motivazione di C1, che dà alla frase citata un soggetto che la sua sezione non nomina) ed
è già stata presa di mira due volte, da `f25c8d9` e `51a81eb`. Non la propongo perché `CC-8:340-345`
dimostra che **nessun check del rule set la sorveglia**: R-015 copre uscite e tracce e si ferma lì, e
infatti in `CC-8` il rilievo è dichiarato sotto soglia e R-015 va verde. Senza un check non c'è modo
di sapere se un terzo intervento sullo stesso paragrafo abbia preso, e la cura — scrivere il check —
cade in `EVALUATION-RULES.md`, che questo report non tocca.

**La sovrapposizione R-021 / R-011 sulla riga di repository**, registrata in `manual-run-1`, `CC-3`,
`CC-7` e `CC-8`. Non è una violazione della mappa: è una clausola che dice due cose, e il preambolo
delle regole la classifica come «a writing failure reading like a model failure». Non ha mai prodotto
un rosso — il riferimento marca la sua riga allo stesso modo — quindi non c'è niente da chiudere.

## Fra le ricorrenti mai risolte, quella che ho scartato dalle tre

**H5**, assente da sei mappe su otto e rossa su questo run: è l'unica che avrebbe scalzato R-024 dal
terzo posto, e la scarto per la ragione scritta sopra — l'oracolo porta la stessa omissione, quindi
la cura cade fuori da `skills/roadmap`. R-009, rossa in quattro run, non entra nel conto di questa
riga: `779bf17` l'ha presa di mira, quindi non è mai risolta, ed è verde sui due run più recenti.
