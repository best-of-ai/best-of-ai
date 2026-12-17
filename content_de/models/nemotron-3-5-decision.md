---
title: 'Nemotron 3.5 Decision'
name: 'Nemotron 3.5 Decision'
slug: 'nemotron-3-5-decision'
subtitle: 'NVIDIAs erstes Entscheidungsmodell, ein offenes 8B-Modell, das statt Text Wahrscheinlichkeiten für eine Auswahl an Optionen liefert'
description: 'NVIDIAs erstes Entscheidungsmodell, ein offenes 8B-Modell, das statt Text Wahrscheinlichkeiten für eine Auswahl an Optionen liefert'
company: 'nvidia'
model_type: 'Language'
logo_url: ''
product_url: 'https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/'
price: 'Free'
rank: 5
release_date: '2026-12-15'
param_count: '8B'
context_window_tokens: 128000
modality: [text]
open_weight: true
license: 'OpenMDW-1.1'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [decision-model, open-weights, agents, small-model]
i18n_source: '572bb5de4cd2'
---

Nemotron 3.5 Decision ist NVIDIAs offenes, anpassbares Entscheidungsmodell und erschien am 15. Dezember 2026. Es hat rund 8,5 Milliarden Parameter, basiert auf Ministral 3 und nimmt bis zu 128K Tokens Eingabe an. Es liest einen Zustand, eine Frage und eine Liste von Optionen auf einmal und gibt für jede Option eine Wahrscheinlichkeit zurück, ohne Text zu erzeugen. NVIDIA sieht es für klar abgegrenzte Entscheidungen von Agenten vor, etwa Tool-Routing, Sicherheitsprüfungen und Triage, und nennt es das schnellste Modell zwischen 5 und 10 Milliarden Parametern auf Hugging Face. Die Gewichte stehen unter der Lizenz OpenMDW-1.1 und lassen sich mit eigenen Daten feinabstimmen.
