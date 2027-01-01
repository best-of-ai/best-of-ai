---
title: 'DINOv3'
name: 'DINOv3'
slug: 'dinov3'
subtitle: 'Meta''s self-supervised vision backbone, scaled to 7B parameters and 1.7 billion unlabeled images'
description: 'Meta''s self-supervised vision backbone, scaled to 7B parameters and 1.7 billion unlabeled images'
company: 'meta-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://ai.meta.com/dinov3/'
price: 'Free'
rank: 6
release_date: '2025-08-14'
param_count: '7B'
modality: [image]
open_weight: true
license: 'DINOv3 License'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', GitHub]
date: '2026-12-31'
tags: [computer-vision, self-supervised, open-weight, backbone, meta]
---

DINOv3 is Meta's third-generation self-supervised vision model, released on August 14, 2025. A 7 billion parameter teacher was trained on about 1.7 billion images without human labels, then distilled into a family of smaller models, both ViT and ConvNeXt, so you can pick a size for your hardware. Its features work well for dense tasks such as segmentation, depth estimation and object detection even when the backbone is frozen, and Meta shows it matching or beating specialized systems in several areas. It is released under a custom DINOv3 license that allows commercial use.
