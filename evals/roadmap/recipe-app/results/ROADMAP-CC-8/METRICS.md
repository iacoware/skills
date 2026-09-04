# Metrics — ROADMAP-CC-8

Generato da `make run-metrics RUN=<dir>` leggendo `TRANSCRIPT.jsonl`. Nessun numero scritto a
mano: rigenerabile finché il transcript resta.

**Transcript:** 95 righe · **Modello:** `claude-opus-5` · **Sessione:** 2026-09-04T15:53:31.417Z → 2026-09-04T16:06:51.418Z

L'unità è la **richiesta al provider**, non la riga di transcript: una richiesta arriva come una
entry per blocco di contenuto — thinking, testo, chiamata di tool — e ognuna ripete lo stesso
`usage`. Il raggruppamento è per `requestId`.

## Tempo

| | |
|---|---|
| Dal primo prompt all'ultimo evento | 13m 20s |
| Di cui attesa dell'utente | 0s |
| **Tempo attivo** | **13m 20s** |
| Richiesta più lenta | 6m 09s |
| Media per richiesta | 53s |

## Dove va il tempo

Il tempo di ogni richiesta è ripartito fra il pensiero e il lavoro che ha prodotto, in proporzione
ai token emessi; la fase di una richiesta è la cosa più forte che ha fatto, e `Parola all'autore` è
il turno che non ha chiamato nessun tool. Le righe sommano al tempo attivo. Le richieste di un
sub-agent corrono accanto alla sessione e non entrano nelle fasi: quel che costano al driver è
l'attesa del tool, che sta nell'ultima riga.

| Fase | Tempo | Quota |
|---|---|---|
| Thinking | 8m 12s | 62% |
| Scrittura dei documenti | 4m 20s | 33% |
| Lettura | 26s | 3% |
| Validazione | 3s | 0% |
| Parola all'autore | 14s | 2% |
| Altro | 2s | 0% |
| Tool, sub-agent e I/O | 3s | 0% |

Token di output al secondo, sul main: **73**.

## Token

| Voce | Totale |
|---|---|
| input non-cache | 30 |
| cache creation | 103.259 |
| cache read | 986.392 |
| output | 58.699 |
| ↳ di cui thinking | 35.313 |

Thinking sull'output: **60%**. Cache read per richiesta: **65.759**.

## Turni

| | |
|---|---|
| Prompt dell'utente | 1 |
| Richieste al provider | 15 |

## Tool

| Tool | Chiamate |
|---|---|
| `Bash` | 18 |
| `Skill (roadmap)` | 1 |
