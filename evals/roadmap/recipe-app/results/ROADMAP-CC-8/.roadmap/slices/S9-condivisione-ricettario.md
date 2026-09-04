# S9 — Ricettari condivisi per invito

← [Register](../roadmap.md#now)

**Outcome:** Si crea un ricettario, ci si invita famiglia e amici con un link, e chi entra legge e
corregge le stesse ricette alla pari.

**Requested by:** `goal.md` § Condivisione, `concepts.md` § Modello di condivisione cookbook-centrico
e § Membership, § Invitation.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Famiglia e amici con un account Google: possono tenere un ricettario insieme, che è la ragione per
cui l'app è condivisa e non personale.

## Includes

- Creazione e rinomina di un ricettario, con `creatorId` a indicare chi l'ha fatto.
- Tabella `Membership` N:N fra utente e ricettario: essere membro è leggere e correggere tutto, e non
  c'è nessun campo `role`.
- Tabella `Invitation` con un token, e un link di invito che il creator consegna da sé attraverso il
  canale che preferisce.
- Chi apre il link da loggato ottiene una `Membership`; chi lo apre da sloggato passa da Google e poi
  la ottiene.
- Selettore del ricettario corrente per chi appartiene a più di uno.
- Il resolver dello scope di S3 risolve il ricettario corrente dalla membership dell'utente: è la
  seconda e ultima sostituzione in quel punto.

## Verification

- Due account Google diversi, dopo che il secondo ha aperto il link, vedono lo stesso elenco, e una
  ricetta scritta dall'uno è correggibile dall'altro.
- Un terzo account senza invito non vede nulla di quel ricettario, né in elenco né in ricerca, nemmeno
  conoscendo l'id della ricetta.
- La ricerca resta scoped al ricettario corrente, e cambiare ricettario cambia i risultati della
  stessa query.
- Il creator non ha nessun potere che gli altri membri non abbiano, oltre a comparire come
  `creatorId`.
- Un token già usato non concede una seconda membership, e un token inventato non concede niente.
- Un membro che entra in un secondo ricettario non perde il primo.

## Learning target

Se la membership senza ruoli regge il modo in cui una famiglia usa davvero un ricettario condiviso, o
se la prima cosa che qualcuno chiede è togliere a qualcun altro il permesso di cancellare.

## Excludes

- Un concetto di gruppo sopra i ricettari, per non ri-invitare le stesse persone ogni volta → LATER:
  `concepts.md` lo dà come svantaggio accettato e risolvibile in modo additivo.
- Ruoli e permessi granulari → LATER.
- Ricettari pubblici tematici → LATER: `visibility` resta `private`.
- Ricerca che attraversa più ricettari → LATER.
- Inviti recapitati dal sistema per email → OUT-OF-SCOPE: il link lo consegna l'invitante.

## Open questions

- Gli inviti scadono? `concepts.md` mette `expiresAt` come opzionale e nessuna sorgente decide, e da
  questo dipende se servono revoca, rigenerazione del token e un posto nell'interfaccia dove vedere
  gli inviti aperti.
