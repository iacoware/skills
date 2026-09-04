# S0 — Repository, CI e account

← [Register](../roadmap.md#now)

**Outcome:** Un repository TypeScript con CI verde su ogni push, e tutti gli account e i segreti che
il resto della mappa spende già aperti e leggibili.

**Requested by:** Prerequisito repository, da `tech-choices.md` § Linguaggio e framework e
`arch-choices.md` § Riepilogo costi.
**Spec:** —
**Tickets:** —
**ADRs:** —

## Audience

Chi costruisce l'app: da qui in avanti un errore di tipo o un test rotto si vede prima del review, e
nessuna riga successiva si ferma ad aspettare una console.

## Includes

- Repository con Next.js in App Router, TypeScript, Vitest, Prettier e Drizzle installati e
  configurati, senza codice di dominio.
- CI che su ogni push gira build, lint, typecheck e test.
- Apertura degli account che le righe successive spendono: Neon, Cloudflare R2, Google Cloud per il
  client OAuth, il provider di embedding, il provider LLM, Fly.
- I relativi segreti depositati dove CI e `fly secrets` li leggono, senza mai finire nel repository.

## Verification

- Un push con un errore di tipo o un test rosso fa fallire la CI; un push pulito la fa passare.
- Ogni segreto della lista è presente e leggibile sia dalla CI sia dalla CLI di Fly, verificato
  stampandone la presenza e non il valore.
- Nessun workflow di CI esegue un deploy o crea infrastruttura.
- `git log` non contiene nessuna chiave: il controllo dei segreti in chiaro è parte della CI.

## Learning target

Quali di questi account richiedono lavoro umano in una console, e quanto attrito costano, prima che
una riga di prodotto ci inciampi dentro a metà lavoro.

## Excludes

- Deploy, `fly.toml`, provisioning e migrazioni → S1: qui si aprono gli account, non si accende
  niente.
- Bucket R2 con le sue policy → S6, che è la riga che ci scrive dentro: qui c'è solo l'account.
- Client OAuth configurato con i redirect veri → S5 e S10: qui c'è solo il progetto Google Cloud.

## Open questions

- —
