# S4 — Ricerca semantica nel ricettario corrente

← [Register](../roadmap.md#now)

**Outcome:** Si cerca a parole proprie dalla home e si trovano le ricette del ricettario corrente
anche quando sono scritte in un'altra lingua.

**Requested by:** `goal.md` § Ricerca e § Differenziatore, `concepts.md` § Ricerca.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi costruisce l'app e i familiari che la provano sull'ambiente non pubblico: possono ritrovare una
ricetta senza ricordarne il titolo, che è la ragione per cui questo prodotto esiste.

## Includes

- Colonna `embedding` su `Recipe` e indice HNSW, per migrazione, con il modello scelto da S2.
- Generazione dell'embedding alla creazione e rigenerazione a ogni edit, da `nome + ingredienti +
  preparazione` più `tags + prepTime` quando presenti: l'intero ciclo di vita dell'indice derivato
  sta qui.
- Campo di ricerca in home, sui risultati del solo ricettario corrente risolto dal resolver di S3.
- La query si trasforma in embedding a runtime a ogni ricerca, e la similarità è calcolata in una
  sola query Postgres.
- Una rigenerazione fallita non fa fallire il salvataggio: la ricetta resta leggibile e ricercabile
  con l'embedding precedente.

## Verification

- Una ricetta inserita a mano in inglese esce cercando "pomodoro" in italiano, e una query di
  intenzione come "cena leggera" riporta ricette che nessun titolo conteneva.
- Il richiamo misurato sulle ricette vere del ricettario è confrontabile con quello che S2 ha
  misurato sul corpus seme, e lo scarto è dichiarato.
- Una ricetta di un altro `cookbookId` non compare mai, nemmeno quando la sua similarità è più alta.
- Il p95 della ricerca è misurato due volte, a macchina calda e sulla prima richiesta dopo lo
  scale-to-zero, ed è la latenza dell'embedding di query dentro quel tempo a essere separata dal
  resto.
- Il costo per ricetta indicizzata e per query è letto dal consumo reale e confrontato con l'ordine
  di grandezza di `arch-choices.md`.
- Una edit cambia coerentemente il risultato della ricerca; se la chiamata di embedding fallisce, la
  edit si salva lo stesso e la ricetta è ancora ricercabile con il vecchio vettore.

## Learning target

Se il richiamo che S2 ha misurato su un corpus seme regge sulle ricette vere di un ricettario, con
la latenza dell'embedding di query dentro un tempo di risposta accettabile anche al risveglio.

## Excludes

- Filtri su tag e tempo, e ricerca ibrida con il full-text → LATER: i campi si popolano da S7 in poi
  perché quei filtri non richiedano migrazione.
- Ricerca che attraversa più ricettari → LATER.
- Derivazione di `tags` e `prepTime` → S7: qui vengono indicizzati solo se presenti.

## Open questions

- —
