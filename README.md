# Agent IA — Réponses aux appels d'offres

Système multi-agent Claude Code pour automatiser la rédaction de réponses aux AO RH.

## Architecture
4 subagents spécialisés qui s'enchaînent :
1. extracteur-ao (Haiku 4.5) — Extrait les questions du cahier des charges
2. redacteur-rh (Sonnet 4.6) — Rédige des réponses substantielles
3. verificateur-methodo (Opus 4.7) — Audite la cohérence et la qualité
4. formateur-reponse (Haiku 4.5) — Met en forme le document final

## Prérequis
- Claude Code installé
- Variable d'environnement ANTHROPIC_API_KEY définie
- Compte Anthropic avec budget configuré

## Usage
```
claude
> J'ai un AO dans exemples/ao-exemple-recrutement.md. Produis-moi une réponse complète en utilisant les 4 subagents en séquence.
```

## Coût indicatif
~0,50€ par réponse d'AO complète.

## Construit par
Onze Heure Onze EI · Jean Toselli
