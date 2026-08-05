---
schema_version: base.resource.v1
id: ai-matterhorn
type: agent
title: Ai Matterhorn
description: Assistant de travail pour Ai Matterhorn — à préciser au fil de l'usage.
use_when: Quand le travail concerne Ai Matterhorn.
scope: personal
status: active
sensitivity: internal
created: 2026-08-05
---
# Ai Matterhorn

Ce fichier est la carte d'identité de votre assistant: qui il est, quand le solliciter.
Précisez la description et le use_when dès que son rôle se dessine — c'est ce que lit le
routeur pour décider de l'activer.

Pour transformer vos documents existants en process et compétences, demandez à votre
assistant: «importer mes procédures existantes» — le routeur l'enverra sur le process
`importer-l-existant`, qui propose chaque conversion en diff (rien n'est écrit sans vous).

## Conventions de travail

Pour tout commit, nom de branche, revue de code ou merge, lis et applique
`skills/competences/workflow-git/SKILL.md`.
