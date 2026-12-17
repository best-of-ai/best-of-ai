---
title: 'skill-distill'
name: 'skill-distill'
slug: 'sybil-solutions-skill-distill'
subtitle: 'Destilliert eine gute Claude-Code- oder Codex-Sitzung zu einem Skill, den ein Open-Weight-Modell zur Reproduktion befolgen kann.'
description: 'Du rufst skill-distill am Ende einer guten Sitzung auf und nennst einen Schüler, also ein Agenten-Harness plus ein Modell. Der Lehrer liest die Sitzung, schreibt einen Skill, startet den Schüler in tmux auf einer frischen Kopie des Ausgangszustands, vergleicht das Ergebnis mit der Referenz und korrigiert den Skill an der Stelle, an der der Schüler zuerst danebenlag. Das wiederholt sich mit drei Versuchen pro Version, bis der Schüler gleichzieht. Die letzte Entscheidung triffst du.'
author: 'sybil-solutions'
skill_type: 'Workflow & Productivity'
source_url: 'https://github.com/sybil-solutions/skill-distill'
compatible_with: ['Claude Code', 'Codex']
install: 'Run git clone https://github.com/sybil-solutions/skill-distill and add it as a skill. For web results, also pip install playwright pillow and playwright install chromium.'
price: 'Free'
open_source: true
license: 'MIT'
stars: 1524
stars_this_week: 410
stars_updated: '2026-12-17'
rank: 4
date: '2026-11-21'
tags: [skill-authoring, distillation, open-weight-models]
i18n_source: 'f1aedca5cfd7'
---
