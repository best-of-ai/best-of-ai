---
title: Nemotron Nano 2
name: Nemotron Nano 2
slug: nemotron-nano-2
subtitle: NVIDIAs kleines offenes Reasoning-Modell auf Basis eines Mamba-Transformer-Hybrids für schnellere lange Ausgaben
description: NVIDIAs kleines offenes Reasoning-Modell auf Basis eines Mamba-Transformer-Hybrids für schnellere lange Ausgaben
company: nvidia
model_type: Reasoning
logo_url: ''
product_url: https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/
price: Free
rank: 5
release_date: '2025-08-18'
param_count: 9B and 12B
context_window_tokens: 128000
modality:
- text
open_weight: true
license: NVIDIA Open Model License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- mamba
- efficient
extra_model_types:
- Language
i18n_source: 'df596656561b'
---

Nemotron Nano 2 ist eine Familie kleiner Reasoning-Modelle von NVIDIA, mit einem Chat-Modell mit 9 Milliarden Parametern, das aus einer Basis mit 12 Milliarden destilliert wurde. Es ersetzt die meisten Self-Attention-Schichten durch Mamba-2-Schichten, was die Generierung schnell hält, wenn das Modell lange Gedankenketten schreibt: NVIDIA nennt bis zum Sechsfachen des Durchsatzes von Qwen3-8B bei Reasoning-Lasten, bei gleicher oder höherer Genauigkeit. Es verarbeitet 128K Tokens Kontext auf einer einzelnen GPU, lässt das Denkbudget zur Laufzeit begrenzen und wird mit einem großen Teil seiner Pretraining-Daten unter der NVIDIA Open Model License geliefert.
