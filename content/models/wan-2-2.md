---
title: 'Wan 2.2'
name: 'Wan 2.2'
slug: 'wan-2-2'
subtitle: 'Alibaba''s open video model and the first video MoE, with a 5B version that runs on one RTX 4090'
description: 'Alibaba''s open video model and the first video MoE, with a 5B version that runs on one RTX 4090'
company: 'alibaba'
model_type: 'Video Generation'
logo_url: ''
product_url: 'https://github.com/Wan-Video/Wan2.2'
price: 'Free'
rank: 7
release_date: '2025-07-28'
param_count: '27B (14B active)'
modality: [text, image, video]
open_weight: true
license: 'Apache 2.0'
api_available: true
access_methods: [API, Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', ModelScope, ComfyUI, 'Alibaba Cloud']
date: '2026-12-31'
tags: [video-generation, open-weight, mixture-of-experts, text-to-video, image-to-video]
---

Wan 2.2 is Alibaba's July 2025 open-source video generation release under Apache 2.0, and the first open video model built on a mixture-of-experts design. It uses two experts, one for the noisy early denoising steps and one for the detailed later steps, so it holds 27 billion parameters in total while only 14 billion are active at a time. The release has text-to-video and image-to-video A14B models plus a 5 billion parameter hybrid model that makes 720p clips on a single RTX 4090. Weights are on Hugging Face and ModelScope, and ComfyUI supports it directly.
