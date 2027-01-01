---
title: V-JEPA 2
name: V-JEPA 2
slug: v-jepa-2
subtitle: Le modèle du monde de 1,2 Md de paramètres de Meta, qui apprend à partir de vidéos et planifie les actions d'un robot sans entraînement propre à chaque tâche
description: Le modèle du monde de 1,2 Md de paramètres de Meta, qui apprend à partir de vidéos et planifie les actions d'un robot sans entraînement propre à chaque tâche
company: meta-ai
model_type: Multimodal
logo_url: ''
product_url: https://ai.meta.com/vjepa/
price: Free
rank: 5
release_date: '2025-06-11'
param_count: 1.2B
modality:
- video
- image
open_weight: true
license: MIT
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- world-model
- video
- robotics
- self-supervised
- open-weight
i18n_source: '251532223a4f'
---

V-JEPA 2 est le modèle du monde pour la vidéo de Meta, publié en juin 2025. Il compte environ 1,2 milliard de paramètres et a été entraîné sur plus d'un million d'heures de vidéos d'Internet pour prédire ce qui se passe ensuite dans une scène dans un espace abstrait de caractéristiques, plutôt que pixel par pixel. Meta y a ajouté une petite version conditionnée par les actions, V-JEPA 2-AC, entraînée sur moins de 62 heures de données de robots, qui permet à un bras robotisé de saisir et de déposer des objets inconnus dans de nouveaux laboratoires sans entraînement supplémentaire. Le code et les poids sont publics, et Meta le présente comme un pas vers des agents qui comprennent et planifient dans le monde physique.
