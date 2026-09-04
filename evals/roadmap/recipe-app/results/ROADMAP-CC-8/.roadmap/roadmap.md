# Roadmap — Recipe App

**Goal:** Mettere in mano a famiglia e amici un ricettario condiviso dove aggiungere una ricetta
costa quasi niente — da link, incollata o a mano — e dove si cerca a parole proprie ritrovando anche
ricette scritte in un'altra lingua, restando a centesimi di euro al mese.

**Sources:** `sources/goal.md`, `sources/concepts.md`, `sources/arch-choices.md`,
`sources/tech-choices.md`.

**Current state:** Niente consegnato: primo disegno, repository ancora da aprire.

## Themes

| Theme | Promise | First validator |
|---|---|---|
| `cookbook` | Scrivo una ricetta a mano, la ritrovo nell'elenco del ricettario e la correggo quando voglio, senza passaggi obbligatori. | `S3` |
| `search` | Cerco a parole mie e trovo anche ricette scritte in un'altra lingua, dentro il ricettario corrente. | `S4` |
| `account` | Entro con Google e il ricettario che vedo è legato al mio account, non configurato a mano. | `S5` |
| `photos` | Una ricetta ha più foto e la cover è quella che scelgo io. | `S6` |
| `import` | Incollo il link di un blog e la ricetta si compila da sola, con il progresso sui passi veri e un messaggio preciso quando il sito non si lascia leggere. | `S7` |
| `sharing` | Creo un ricettario e ci invito famiglia e amici con un link: tutti leggono e correggono le stesse ricette. | `S9` |

## NOW

| Id | Title | Theme | Kind | Size | Readiness | Executor | Depends on |
|---|---|---|---|---|---|---|---|
| S0 | [Repository, CI e account](slices/S0-repository-e-account.md) | `—` | `enabler` | `small` | `ready` | `mixed` | — |
| S1 | [Scheletro deployato su Fly con Postgres](slices/S1-scheletro-deployato.md) | `—` | `release` | `medium` | `ready` | `mixed` | — |
| S2 | [Quanto regge il cross-lingua un embedding multilingue](slices/S2-embedding-multilingue.md) | `search` | `spike` | `small` | `ready` | `agent` | — |
| S3 | [Ricettario a mano: scrivo, rileggo, correggo](slices/S3-ricettario-a-mano.md) | `cookbook` | `product` | `medium` | `ready` | `agent` | — |
| S4 | [Ricerca semantica nel ricettario corrente](slices/S4-ricerca-semantica.md) | `search` | `product` | `medium` | `ready` | `agent` | S2, S3 |
| S5 | [Accesso con Google al posto dello scope configurato](slices/S5-accesso-google.md) | `account` | `product` | `medium` | `needs-decision` | `mixed` | S3 |
| S6 | [Foto multiple e cover scelta](slices/S6-foto-e-cover.md) | `photos` | `product` | `medium` | `needs-decision` | `mixed` | S3 |
| S7 | [Import da link con progresso sui passi veri](slices/S7-import-da-link.md) | `import` | `product` | `large` | `needs-decision` | `agent` | S3, S6 |
| S8 | [Copia-incolla quando il link non si lascia leggere](slices/S8-copia-incolla.md) | `import` | `product` | `medium` | `ready` | `agent` | S7 |
| S9 | [Ricettari condivisi per invito](slices/S9-condivisione-ricettario.md) | `sharing` | `product` | `large` | `needs-decision` | `agent` | S3, S5 |
| S10 | [Rilascio alla famiglia](slices/S10-rilascio-alla-famiglia.md) | `—` | `release` | `medium` | `ready` | `mixed` | S9 |

## LATER

- Filtri strutturati di ricerca su tag e tempo, che i campi già popolati rendono abilitabili senza migrazione.
- Ricerca ibrida: semantica più full-text sullo stesso indice.
- Ricerca che attraversa tutti i ricettari di cui sono membro, non solo quello corrente.
- Ricettari pubblici tematici, come `Cookbook` con `visibility=public`.
- Un concetto di gruppo sopra i ricettari, se ri-invitare le stesse persone per ogni ricettario diventasse fastidioso.
- Ruoli e permessi granulari dentro un ricettario, oltre al solo `creatorId`.
- Passkeys come secondo metodo di accesso, quando il recupero da dispositivo perso avrà una risposta.
- Macchina Fly sempre calda per togliere il cold start, se il primo accesso desse fastidio.
- IaC versionata (Terraform o SST) al posto di `fly.toml` più CLI.
- Import da file esportati da altre app, tipo Paprika.

## OUT-OF-SCOPE

- **Ingredienti strutturati in quantità e unità.** Perché gli ingredienti restano testo libero, non
  esistono modello di ingrediente, parser, né tabella di unità di misura, e il form di edit ha tre
  campi invece di una griglia. Il prezzo è che lista della spesa e scaling delle porzioni restano
  impossibili, non soltanto rimandati.
- **Review obbligatoria prima del salvataggio.** Perché l'estratto si salva senza conferma, il flusso
  di add non ha stato intermedio da persistere, niente bozze e niente ripresa di sessione. Il prezzo
  è che una ricetta estratta male entra nel ricettario e nell'indice finché qualcuno non la corregge.
- **Deduplica delle ricette.** Perché i duplicati sono consentiti, non serve indice di unicità né
  confronto in fase di add, e due membri possono linkare la stessa pagina in parallelo senza
  coordinarsi. Il prezzo è un ricettario che può contenere la stessa ricetta due volte.
- **Invio di email dal prodotto.** Perché non esiste nessun provider email, non ci sono notifiche,
  inviti recapitati dal sistema, né flusso di recupero account: l'invito è un link che l'invitante
  consegna da sé e l'identità la recupera Google. Il prezzo è la dipendenza da Google e da un canale
  esterno per far arrivare l'invito.
- **Vector DB dedicato.** Perché i vettori stanno nello stesso Postgres dei dati, non c'è un secondo
  datastore da sincronizzare né una pipeline di indicizzazione separata, e filtro esatto e similarità
  stanno in una query sola. Il prezzo è che oltre la scala dichiarata la ricerca andrà ripensata.

## Assumptions

- `S1` — Il provider Postgres è **Neon**: `arch-choices.md` lascia aperta la coppia Neon/Supabase,
  `tech-choices.md` decide la connessione nominando "TCP verso Neon", e la mappa prende la sorgente
  che sceglie. Lo scheletro ci gira sopra; se il free tier Neon non regge pgvector con HNSW o la
  connessione dopo uno scale-to-zero, la scelta cade lì.
- `S1` — Il driver è `postgres.js` su TCP: `tech-choices.md` ne nomina due come intercambiabili
  dietro Drizzle. Lo scheletro è dove quella intercambiabilità si rompe, se si rompe, perché pooling
  e riapertura di connessione dopo `auto_stop` sono l'unica cosa che li distingue davvero.
- `goal, S1` — Il target "~$0/mese entro free tier" di `goal.md` non vale per l'hosting: Fly non ha
  più un free tier e va a consumo. La mappa prende `arch-choices.md § Hosting` e parte con `suspend`
  più scale-to-zero a centesimi al mese, tenendo la macchina sempre calda come flag reversibile.
  Se il cold start in famiglia risultasse fastidioso, il budget dichiarato sale di circa $3 al mese.
- `cookbook, S3` — L'inserimento manuale non entra nel motore di estrazione: "riusano lo stesso
  motore e schema" di `arch-choices.md` nomina lo schema `Recipe` e la coda salva-e-indicizza, non il
  percorso di estrazione, perché un form compilato dall'utente non ha niente da estrarre. S3 salva
  senza chiamare né JSON-LD né LLM.
- `search, S4` — La query si trasforma in embedding a runtime: il divieto di `goal.md` è un vincolo
  di costo sull'embedding *per ricetta*, e `arch-choices.md` prezza esplicitamente le query dicendole
  irrilevanti. S4 misura latenza e costo di quella chiamata, cold start compreso; se la latenza
  rendesse la ricerca sgradevole, il vincolo va riletto come divieto vero e servirebbe un'altra via.
- `photos, S6` — L'elenco "titolo, ingredienti, preparazione" nomina i campi di testo del form, non
  tutto il form: nessuna sorgente descrive un caricamento di foto, ma "foto multiple" e "cover
  cambiabile" non stanno in piedi con la sola `og:image` dell'import. S6 mette il caricamento nello
  stesso form di edit.
- `import, S7` — I quattro passi elencati da `goal.md` sono illustrativi e non esaustivi:
  l'indicizzazione che `concepts.md` mette nella pipeline è un passo reale e compare come quinto
  passo del progresso. Se risultasse impercettibile rispetto agli altri, il passo sparisce.
- `goal, S3, S5, S9` — Le righe da S3 a S8 girano su un ricettario configurato e su un unico
  proprietario implicito, risolto da un solo resolver dello scope corrente. Non hanno utenti reali:
  la loro audience è chi costruisce l'app e i familiari che la provano sull'ambiente Fly non
  pubblico. S5 sostituisce il resolver configurato con quello autenticato e S9 con la membership,
  senza riscrivere le righe precedenti.

## Open questions

- `goal, search, S2` — Se S2 trovasse che nessun modello di embedding entro budget dà un richiamo
  cross-lingua accettabile, `goal.md` non dice cosa resta: il differenziatore è dichiarato l'unica
  cosa che separa il prodotto dal riscrivere Mealie. La risposta cambia se `search` è ancora un tema
  o se la mappa punta altrove.
- `goal, S10` — Nessuna sorgente parla di backup, retention o export. Le ricette scritte a mano non
  sono ricreabili e quelle importate lo sono solo finché il sito d'origine esiste. Se serve un
  export o un backup, è una riga che oggi la mappa non ha.

## Cross-functional concerns

- **Authorization.** Ogni lettura e scrittura di `Recipe` e `Photo` passa da un unico resolver del
  ricettario corrente, e nessuna query tocca quelle tabelle senza `cookbookId`. S3 lo installa
  configurato, S5 lo sostituisce con quello autenticato, S9 lo fa risolvere dalla membership: la
  sostituzione avviene in quel punto solo e non in ogni riga.
- **Validation and errors.** Il flusso di add fallisce per passo: il messaggio dice quale passo si è
  rotto — pagina non scaricabile, niente JSON-LD, output LLM che non valida, foto non recuperabile —
  e una ricetta non resta mai salvata a metà.
- **Data integrity and recovery.** L'embedding è indice derivato e mai fonte di verità: si rigenera
  a ogni scrittura di `Recipe`, e una rigenerazione fallita lascia la ricetta leggibile e
  ricercabile con l'embedding precedente invece di far fallire il salvataggio.
- **Operability.** Ogni riga tollera un cold start sul primo accesso dopo il silenzio: nessun
  processo di fondo, nessun job schedulato, nessun volume sulla macchina Fly.
- **Cost.** Nessun servizio a canone fisso e nessuna chiamata a pagamento fuori da add ed edit: una
  riga che introduce un servizio esterno resta dentro un free tier o si spiega in centesimi al mese.
