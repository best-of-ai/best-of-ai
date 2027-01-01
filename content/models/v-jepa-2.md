---
title: 'V-JEPA 2'
name: 'V-JEPA 2'
slug: 'v-jepa-2'
subtitle: 'Meta''s 1.2B world model that learns from video and plans robot actions without task-specific training'
description: 'Meta''s 1.2B world model that learns from video and plans robot actions without task-specific training'
company: 'meta-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://ai.meta.com/vjepa/'
price: 'Free'
rank: 5
release_date: '2025-06-11'
param_count: '1.2B'
modality: [video, image]
open_weight: true
license: 'MIT'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', GitHub]
date: '2026-12-31'
tags: [world-model, video, robotics, self-supervised, open-weight]
---

V-JEPA 2 is Meta's world model for video, released in June 2025. It has about 1.2 billion parameters and was trained on more than a million hours of internet video to predict what happens next in a scene in an abstract feature space rather than pixel by pixel. Meta then added a small action-conditioned version, V-JEPA 2-AC, trained on under 62 hours of robot data, which lets a robot arm pick and place unfamiliar objects in new labs with no further training. The code and weights are public, and Meta pitches it as a step toward agents that understand and plan in the physical world.
