---
title: 'skill-distill'
name: 'skill-distill'
slug: 'sybil-solutions-skill-distill'
subtitle: 'Distills a good Claude Code or Codex session into a skill that an open-weight model can follow to reproduce it.'
description: 'You call skill-distill at the end of a good session and name a student, an agent harness plus a model. The teacher reads the session, writes a skill, runs the student in tmux on a fresh copy of the starting state, compares the result with the reference and fixes the skill where the student first went wrong. It repeats with three trials per version until the student matches, and you make the final call.'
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
---
