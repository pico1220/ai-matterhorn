---
schema_version: base.resource.v1
id: workflow-git
type: competence
title: Workflow git et revue de code
description: Conventions de commit, de nommage de branches, priorités de revue de code et gate de validation avant merge vers main.
use_when: Quand il s'agit de rédiger un message de commit, nommer une branche, faire une revue de code, ou avant tout merge vers main.
scope: personal
status: active
sensitivity: internal
created: 2026-08-06
user-invocable: false
allowed-tools: Read
---

<!-- Ne modifiez pas les lignes entre les --- ci-dessus. Elles aident l'assistant à comprendre ce fichier. -->

# Workflow git et revue de code

Conventions à respecter pour tout travail impliquant des commits, des branches, une revue de code ou un merge.

## Règles et conventions

- **Messages de commit**: format `type(scope): description` (ex. `fix(auth): corrige l'expiration du token`).
- **Nommage des branches**: préfixe `feature/` pour une nouvelle fonctionnalité, `fix/` pour une correction.
- **Priorité de revue de code**: sécurité > correction > tests > lisibilité — dans cet ordre. Un problème de sécurité prime sur un bug fonctionnel, qui prime sur un manque de tests, qui prime sur un souci de style.
- **Merge vers `main`**: jamais sans validation explicite de l'utilisateur. Proposer, ne jamais merger d'office.

## Bonnes pratiques

- Vérifier que le `scope` du commit reflète le module ou la zone touchée, pas le nom du ticket.
- Lors d'une revue, signaler les problèmes dans l'ordre de priorité ci-dessus plutôt que dans l'ordre où ils sont rencontrés dans le diff.

<!--
NOTES POUR L'AUTEUR DE LA COMPÉTENCE:
- Une compétence fournit du contexte, pas des instructions
- Elle est chargée à la demande quand la conversation en a besoin
-->
