---
name: lazydev-log-session
description: "Crea una nota Markdown con il riassunto della sessione dell'agente: titolo, date, riassunto cronologico, prompt per recovery, statistiche token"
version: "1.0.0"
author: lazydev
license: MIT
tags:
  - session
  - log
  - markdown
  - productivity
  - documentation
agents:
  - claude-code
  - opencode
allowed-tools:
  - Read
  - Bash
  - Write
---

<objective>
Generare un file Markdown (.md) con il riassunto strutturato della sessione di lavoro corrente dell'agente AI, recuperano automaticamente le informazioni dal contesto.
</objective>

<execution_context>
Il file Markdown viene salvato nella directory `session-log` nella directory specificata (default: directory di lavoro corrente).
Supporta path opzionale dopo il trigger: `/lazydev-log-session ~/Documents/notes`
</execution_context>

<process>
Eseguire i seguenti passi in modo automatico (senza chiedere input all'utente):

0. **Determinare la directory di output**:
   - Se l'utente ha fornito un argomento dopo il trigger (es: `~/Documents/notes`), usare quello
   - Altrimenti usare la directory di lavoro corrente
   - Espandere `~` e variabili d'ambiente nel path

1. **Raccogliere informazioni dal contesto**:
   - Leggere CLAUDE.md nella directory di lavoro (se esiste) per capire il progetto
   - Verificare se c'è un file .git/ per ottenere info sul repo
   - Usare `git log --oneline -10` nella directory di lavoro per vedere i commit recenti
   - Analizzare i messaggi della sessione per identificare le azioni principali
   - Determinare l'agent (Claude Code, OpenCode, ecc.) dal contesto disponibile

2. **Determinare data/ora di avvio**:
   - Se disponibile, leggere da variabili d'ambiente o file di stato
   - Altrimenti, usare l'ora corrente come punto di partenza e indicare che è una stima

3. **Generare il riassunto**:
   - Analizzare le azioni svolte durante la sessione (file letti, modificati, comandi eseguiti)
   - Sintetizzare in ordine cronologico (dalle prime azioni alle ultime)
   - Identificare i file principali modificati

4. **Creare il prompt di recovery**:
   - Scrivere in terza persona
   - Indicare lo stato corrente del lavoro
   - Suggerire i prossimi passi logici

5. **Stimare i token**:
   - Se non disponibili dal sistema, fornire una stima generica basata sulla durata della sessione

6. **Creare la cartella e generare il nome del file**:
   - Creare la cartella `session-log` nella directory di output (se non esiste)
   - Generare lo slug dal titolo: lowercase, rimuovere caratteri non alfanumerici, sostituire spazi con `-` (max 50 char)
   - Generare la data in formato YYMMDDHHmm (es: 2505081230)
   - Nome file: `{DATA}-{SLUG}.md`
   - Esempio: `2505081230-creare-custom-skill.md`

7. **Scrivere il file**: Creare il file Markdown nella cartella `session-log/`

Template del contenuto:

```markdown
---
title: "{titolo generato automaticamente}"
date: "{data corrente}"
agent: "{agente rilevato}"
---

# Sessione di Lavoro - {data}

## Info Sessione

- **Inizio**: {ora stimata/iniziale}
- **Fine**: {ora corrente}
- **Agente**: {nome agente}

## Progetto

{dal CLAUDE.md o nome directory}

## Riassunto Attività

{elenco cronologico delle azioni principali:
- File esaminati/creati/modificati
- Comandi eseguiti
- Decisioni prese
- Problemi incontrati e risolti}

## Stato Lavoro

{descrizione dello stato attuale: completato, in pausa, da continuare}

## Prompt Recovery

Ritrova il lavoro eseguendo:
- Leggi questo file per il contesto
- Controlla i file modificati: {lista file principali}
- {istruzioni specifiche per proseguire}

## Note Token

{Token stimati o "Non disponibili - eseguire con sistema di monitoraggio token per dati precisi"}

---

*Log generato automaticamente*
```

8. **Output finale**: Mostrare il percorso del file creato all'utente.
