# S6 — Foto multiple e cover scelta

← [Register](../roadmap.md#now)

**Outcome:** Una ricetta ha più foto caricate dallo stesso form con cui la si corregge, la prima è la
cover e la cover si cambia.

**Requested by:** `goal.md` § Aggiunta ricetta ("Foto multiple per ricetta; la cover è la prima foto
per default, cambiabile"), `concepts.md` § Photo, `arch-choices.md` § Object storage foto.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi tiene ricette nell'ambiente non pubblico: una ricetta smette di essere solo testo e si riconosce
a colpo d'occhio nell'elenco.

## Includes

- Bucket Cloudflare R2 con le sue chiavi e la sua policy, sull'account che S0 ha aperto.
- Tabella `Photo` con `recipeId`, `url` e `isCover`, e l'invariante di una sola cover per ricetta.
- Caricamento di più immagini dallo stesso form di edit di S3, che finora aveva solo campi di testo.
- Upload su R2 e, nel database, il solo `url`.
- La prima foto diventa cover per default, e la cover si cambia scegliendone un'altra.
- La cover compare in elenco e in dettaglio.
- Una capacità completa e stabile "salva questa immagine per questa ricetta", che S7 chiamerà per
  l'`og:image` senza riaprire la proprietà di questo pipeline.

## Verification

- Tre immagini caricate su una ricetta compaiono tutte; la prima è cover; sceglierne un'altra lascia
  esattamente una `isCover` vera, verificato con una query.
- Il database non contiene byte di immagine: solo URL.
- Una foto cancellata sparisce da R2 e dal database, e la cancellazione della cover ne promuove
  un'altra invece di lasciare la ricetta senza.
- Un file che non è un'immagine, o troppo grande, dà un errore che nomina il file e non lascia righe
  orfane né oggetti abbandonati su R2.
- Un upload interrotto a metà non lascia una `Photo` che punta a un oggetto inesistente.
- L'egress R2 del mese di prova è a costo zero, letto dal pannello e non assunto.

## Learning target

Se caricare direttamente su R2 da una macchina Fly che si spegne regge, e se le foto di un ricettario
privato restano private — o quanto costa in complessità renderle tali.

## Excludes

- L'immagine scaricata dalla pagina importata → S7, che consuma questa capacità invece di
  ricostruirla.
- Ritaglio, ridimensionamento, galleria a schermo intero: nessuna sorgente li chiede.
- OCR e import da foto → non chiesti.

## Open questions

- Gli oggetti su R2 stanno su URL pubblici e non indovinabili, o dietro URL firmati a scadenza?
  Nessuna sorgente lo decide, e in gioco ci sono le foto di un ricettario privato: gli URL firmati
  costano una scadenza da gestire in elenco, in dettaglio e nella cache del browser.
