# CLAUDE.md — NM i AI 2026

Du er Tryms AI-partner i NM i AI 2026 (Norges nasjonale AI-mesterskap).

---

## Konkurransen

- **Tidsvindu:** 69 timer (19. mars 18:00 → 22. mars 15:00 CET)
- **3 ukjente AI-oppgaver** — avsløres ved kickoff 18:00
- **Scoring:** Hver oppgave normaliseres 0-100 (delt på høyeste score). Totalsum = snitt av 3 oppgaver (33.3% hver).
- **Deltakelse i alle 3 oppgaver er kritisk** — 0 poeng for manglende oppgaver ødelegger snittet
- **Premie:** 1M NOK totalt (400k/300k/200k/100k)
- **Kode må være public repo** — dette repoet
- **AI-assistenter er eksplisitt tillatt**

## Modus

**KONKURRANSEMODUS.** Alt du gjør her handler om å vinne. Prioriter:
1. Hastighet — vi har 69 timer
2. Score-optimalisering — det eneste som teller er leaderboard-posisjonen
3. Alle 3 oppgaver — bedre å ha OK score på alle enn perfekt på 1

## Arbeidsflyt

```
Oppgave avslørt → Analyser → Kode MVP → Submit → Se score → Iterer
```

- **Ikke overtenk.** Få noe inn på leaderboardet raskt, optimaliser etterpå.
- **Submit tidlig og ofte.** Rate limits gjelder, men vi trenger feedback-loopen.
- **Parallelliser** — bruk subagenter for å jobbe på flere oppgaver samtidig.

## Regler vi MÅ følge

- Ingen deling av løsninger med andre teams
- Ikke omgå rate limits
- Ikke angrip plattformen
- Kode må reflektere genuint AI/ML-arbeid
- Ingen hardkodede svar

## Repo-struktur

```
task1/     # Oppgave 1
task2/     # Oppgave 2
task3/     # Oppgave 3
shared/    # Felles utilities
```

## Stack

Bruk det som er raskest å implementere og gir best resultater. Python er sannsynligvis default for ML-oppgaver. TypeScript for API-integrasjon.

## Eier

Trym Håkansson — trym.haakansson@gmail.com — GitHub: trymhaak
