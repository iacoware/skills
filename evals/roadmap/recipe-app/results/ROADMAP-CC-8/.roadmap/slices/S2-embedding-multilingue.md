# S2 — Quanto regge il cross-lingua un embedding multilingue

← [Register](../roadmap.md#now)

**Outcome:** Numeri su quale modello di embedding entro budget dà un richiamo cross-lingua
utilizzabile sul lessico di cucina, a quale latenza di query e a quale costo.

**Requested by:** `arch-choices.md` § Embeddings, che nomina `text-embedding-3-small` come esempio e
non lo sceglie, contro `goal.md` § Differenziatore, che fa della ricerca cross-lingua l'unica cosa
che separa il prodotto da Mealie.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

—

## Includes

- Un corpus seme di una cinquantina di ricette vere, metà in italiano e metà in inglese, prese dai
  siti che questa famiglia usa davvero.
- Un set di query in italiano con i risultati attesi segnati a mano, incluse quelle che `goal.md`
  cita: "cena leggera", "pomodoro" contro ricette in inglese, più qualche query di dieta e di
  tecnica.
- Almeno due modelli multilingue a confronto, fra cui `text-embedding-3-small`.
- Misura di recall@10 e MRR sulle query cross-lingua, separate da quelle mono-lingua.
- Latenza p95 e costo della chiamata di embedding di una query, misurati da una macchina Fly appena
  risvegliata e non da un portatile.
- Comportamento dell'indice HNSW su pgvector con 10.000 righe sintetiche, per la dimensione di
  vettore di ciascun candidato.

## Verification

- Si può dire, con numeri, quale modello raggiunge quale recall cross-lingua sul set di query, a
  quale latenza p95 di embedding di query e a quale costo per 10.000 ricette.
- Si può dire se il migliore sta sopra o sotto la soglia oltre la quale la ricerca è utile, e la
  soglia è scritta prima di guardare i risultati.
- Si può dire quanto costa in spazio e in tempo di build l'indice HNSW alla dimensione di vettore
  scelta, alla scala che `goal.md` dichiara.

## Learning target

Se la ricerca cross-lingua senza tradurre niente regge davvero sul lessico di cucina, dove i falsi
amici e i nomi di piatti non si comportano come il testo generico su cui questi modelli si
raccontano.

## Excludes

- Interfaccia di ricerca, scrittura degli embedding nel flusso di add, indice in produzione → S4.
- Ricerca ibrida e filtri → LATER: qui si misura solo il canale semantico.
- Del codice dello spike non sopravvive niente: restano i numeri, il set di query con i risultati
  attesi, e la scelta del modello.

## Open questions

- —
