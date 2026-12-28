# Lots de Sourcing et Outreach Pilotes par IA

Synthetic-data learning project built in December 2026 to practise the skills in the Zefir Talent Acquisition Intern job description. It uses invented demo records only, not real company or user data.

## What it does
- Transforme un brief en recherches ciblees par entreprises, competences et signaux, avec deduplication des profils.
- Prepare des brouillons d outreach personnalises et compare les variantes selon les taux de reponse mesures.
- Planifie des lots matin et midi avec limites de volume, evitant les doublons et les relances excessives.
- Suit reponses, refus et conversions par source pour concentrer l effort sur les canaux efficaces.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.
