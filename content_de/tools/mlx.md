---
title: MLX
name: MLX
subtitle: Apples quelloffenes Array-Framework für schnelles maschinelles Lernen auf Apple Silicon mit Unified Memory
slug: mlx
description: MLX ist ein quelloffenes Array-Framework des Machine-Learning-Forschungsteams von Apple, entworfen für Apple Silicon. Es nutzt Unified Memory, sodass Arrays für CPU und GPU an einem Ort liegen, bietet NumPy- und PyTorch-ähnliche APIs und trägt ein großes Ökosystem lokaler Modelle auf dem Mac.
website: https://github.com/ml-explore/mlx
company: apple
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 7
alternatives:
- ollama
- lm-studio
- jan-ai
- openvino
- gpt4all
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
- collaboration
- machine_learning
- model_based
- community_driven
i18n_source: 'cd39304d9232'
---

MLX ist Apples Antwort auf die Frage, wie sich Modelle auf den eigenen Chips gut ausführen und trainieren lassen. Arrays in MLX liegen im Unified Memory, sodass CPU und GPU mit denselben Daten arbeiten, ohne sie hin- und herzukopieren, was zum Aufbau von Apple Silicon passt. Die Berechnung ist lazy, und das Framework kann Funktionen kompilieren; es bietet vertraute Python- und Swift-Schnittstellen sowie C++- und C-APIs, mit einer an NumPy angelehnten API und einem übergeordneten Paket, das an PyTorch erinnert.

Für Sprachmodelle ist mlx-lm das Kernstück, ein Paket, das Modelle von Hugging Face herunterlädt, quantisiert, ausführt und feinabstimmt, mit LoRA-Unterstützung. Weitere Pakete decken Bilderzeugung, Sprache und Vision-Sprach-Modelle ab, und viele Apps und Werkzeuge auf dem Mac nutzen MLX als Motor. Die Community veröffentlicht MLX-Versionen der meisten beliebten offenen Modelle kurz nach deren Erscheinen, in mehreren Quantisierungsstufen.

MLX ist kostenlos und quelloffen unter der MIT-Lizenz. Es ist die natürliche Wahl für Entwickler und Forschende, die auf einem Mac arbeiten und die beste lokale Geschwindigkeit wollen, und es kann Modelle ausführen, die weit größer sind als das, was die meisten Consumer-Grafikkarten fassen, vorausgesetzt der Mac hat genug Speicher. Für Training im großen Maßstab auf NVIDIA-GPUs ist es nicht gedacht, auch wenn neuere Arbeit CUDA-Unterstützung ergänzt hat.
