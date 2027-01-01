---
title: Axolotl
name: Axolotl
subtitle: Konfigurationsgesteuertes Open-Source-Werkzeug zum Feinabstimmen von Sprachmodellen mit vielen Methoden und GPUs
slug: axolotl
description: Axolotl ist ein quelloffenes Framework, das Sprachmodelle anhand einer einzigen YAML-Konfigurationsdatei feinabstimmt. Es unterstützt vollständiges Fine-Tuning, LoRA und QLoRA, Präferenzoptimierung und Reinforcement Learning und skaliert von einer GPU auf viele.
website: https://axolotl.ai
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 6
alternatives:
- together-ai
- amazon-sagemaker
- vertex-ai
- replicate
- weights-biases
date: '2026-12-31'
tags:
- developer_tools
- code_generation
- infrastructure
- deployment
- development
- devops
- ci_cd
- cloud
- api
- open_source
- machine_learning
- nlp
- training
- model_based
- community_driven
i18n_source: '905007d444a8'
---

Axolotl beruht auf einer einfachen Idee: Man beschreibt einen Trainingslauf in einer YAML-Datei, und das Werkzeug erledigt den Rest. Die Datei nennt das Basismodell, die Datensätze und ihre Formate, die Methode und die Hyperparameter, und Axolotl übernimmt Tokenisierung, Packen der Samples, Start des Jobs und Speichern des Ergebnisses. Dadurch lassen sich Läufe leicht reproduzieren, teilen und anpassen, was es bei Leuten beliebt macht, die regelmäßig Modelle abstimmen.

Es unterstützt eine breite Palette von Methoden, darunter vollständiges Fine-Tuning, LoRA und QLoRA, Präferenzoptimierung wie DPO und Reinforcement Learning für Reasoning-Modelle. Es baut auf dem Hugging-Face-Stack auf und ergänzt Multi-GPU- und Multi-Node-Training mit Werkzeugen wie DeepSpeed und FSDP, lange Kontextlängen, Quantisierung und viele offene Modellfamilien. Community-Rezepte sind ein guter Ausgangspunkt für beliebte Modelle.

Axolotl ist kostenlos und quelloffen. Es verlangt mehr Einrichtungswissen als ein notebookbasiertes Werkzeug wie Unsloth und bietet dafür feinere Kontrolle über das Training. Es passt zu ML-Ingenieuren und kleinen Teams, die offene Modelle auf gemieteten GPUs oder eigenen Servern feinabstimmen und eine wiederholbare Konfiguration statt Ad-hoc-Skripten wollen.
