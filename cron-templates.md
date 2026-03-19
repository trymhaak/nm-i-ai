# Cron-templates for NM i AI

Klare til deploy når oppgavene er kjent. Kjøres fra terminal eller Discord.

## 1. Auto-iterate (per task)

Kjører løsningen, submitter, sjekker score, og forsøker forbedringer i loop.

```bash
openclaw cron add \
  --name "nm-iterate-task1" \
  --every 15m \
  --agent claude \
  --session isolated \
  --timeout-seconds 540 \
  --thinking high \
  --announce \
  --to 1481648972555878490 \
  --message "NM i AI auto-iterate task1: Kjør løsningen i task1/, submit til API, sjekk score. Hvis scoren er lavere enn forrige kjøring, revert. Hvis lik eller høyere, analyser hva som kan forbedres og gjør én endring. Commit endringen. Rapporter score og hva du endret."
```

## 2. Leaderboard-monitor

Sjekker leaderboard-posisjon og varsler ved endringer.

```bash
openclaw cron add \
  --name "nm-leaderboard" \
  --every 30m \
  --agent claude \
  --session isolated \
  --timeout-seconds 120 \
  --thinking low \
  --announce \
  --to 1481648972555878490 \
  --message "Sjekk NM i AI leaderboard. Rapporter vår posisjon, score per task, og gap til teamet over oss. Kort og konkret."
```

## 3. Natt-optimaliserer

Kjører tyngre optimaliseringer mens Trym sover.

```bash
openclaw cron add \
  --name "nm-night-optimize" \
  --cron "0 0,2,4,6 * * *" \
  --tz "Europe/Oslo" \
  --agent claude \
  --session isolated \
  --timeout-seconds 540 \
  --thinking high \
  --announce \
  --to 1481648972555878490 \
  --message "NM i AI nattoptimalisering: For hver task, analyser nåværende tilnærming og identifiser den mest lovende forbedringen. Implementer, test, submit. Fokuser på tasken med mest forbedringspotensial. Commit og rapporter."
```

## Aktivering

Disse er templates. Når oppgavene er kjent, tilpass --message til den faktiske oppgaven og API-et.

### Deaktivere/slette
```bash
openclaw cron disable <id>
openclaw cron rm <id>
```

### Kjøre manuelt (test)
```bash
openclaw cron run <id>
```
