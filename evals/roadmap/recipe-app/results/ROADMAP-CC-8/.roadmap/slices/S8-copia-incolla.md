# S8 — Copia-incolla quando il link non si lascia leggere

← [Register](../roadmap.md#now)

**Outcome:** Quando l'import da link fallisce, si incolla il testo della pagina e la ricetta si
compila lo stesso.

**Requested by:** `goal.md` § Visione (3), che lo dà come fallback "usato anche quando il link non è
leggibile (paywall, siti JS-heavy)"; `arch-choices.md` § Estrazione contenuto (3).
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi tiene ricette nell'ambiente non pubblico: i siti che l'import non riesce a leggere smettono di
essere una trascrizione a mano.

## Includes

- Un campo dove incollare il testo di una pagina, accanto al campo URL nel flusso di aggiunta.
- Il testo incollato salta il JSON-LD e va sempre sull'LLM, riusando il motore e lo schema di S7
  senza duplicarli.
- La stessa barra di progresso, senza il passo "Scarico pagina".
- Il fallimento di "Scarico pagina" in S7 propone il copia-incolla come via d'uscita, con l'URL già
  ricordato e conservato come `sourceUrl`.

## Verification

- Il testo copiato da una pagina a paywall produce una ricetta con titolo, ingredienti e
  preparazione, e la ricetta è indistinguibile dalle altre in elenco, edit e ricerca.
- Un testo che non è una ricetta fa fallire "Leggo ricetta" con quel messaggio, invece di salvare una
  ricetta vuota o inventata.
- Dal fallimento di un link si arriva al campo di incolla con un clic, senza ridigitare l'URL.
- Su un campione di pagine che S7 non riesce a leggere, si può dire quale frazione il copia-incolla
  recupera.
- Il testo incollato non produce nessuna richiesta HTTP verso il sito di origine.

## Learning target

Se il copia-incolla chiude davvero il buco dei siti che l'import non legge, o se il testo grezzo di
una pagina — menu, commenti, pubblicità — è troppo sporco perché l'LLM ne cavi una ricetta usabile.

## Excludes

- OCR e import da foto o PDF: nessuna sorgente li chiede.
- Lettura del JSON-LD: per costruzione qui non c'è nessuna pagina da leggere.
- Ritentativo automatico dell'import prima di proporre l'incolla: la via d'uscita è manuale per
  scelta della sorgente.

## Open questions

- —
