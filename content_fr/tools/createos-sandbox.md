---
title: CreateOS Sandbox
name: CreateOS Sandbox
subtitle: Bacs à sable micro-VM Firecracker qui donnent à chaque agent IA son propre ordinateur
slug: createos-sandbox
description: CreateOS Sandbox exécute chaque charge de travail d'agent dans une micro-VM Firecracker avec son propre noyau et un réseau privé. Un bac à sable peut être mis en pause pour arrêter la facturation vCPU tout en gardant son état, et il n'y a pas de frais de sortie de données.
website: https://createos.sh/products/sandbox
logo_url: ''
category: devtools
category_name: Outils de développement
price: Freemium
featured: false
rank: 5
alternatives:
- e2b-ai
- daytona
- modal-ai
- cloudflare-workers-ai
- replit
date: '2026-12-05'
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
i18n_source: '5ddbc3b100ed'
---

Chaque bac à sable est une micro-VM, l'agent dispose donc de son propre noyau au lieu de le partager avec d'autres charges de travail. Tu crées un bac à sable depuis le code, tu choisis une taille comme 4 vCPU et 4 Gio, tu envoies des fichiers, tu lances des commandes et tu lis la sortie. Une liste blanche de sorties peut limiter un bac à sable à quelques hôtes, et les bacs à sable peuvent être reliés par un réseau privé.

Les bacs à sable inactifs peuvent se mettre en pause après un délai, disque et mémoire conservés, et la facturation se fait à la seconde. Sur le benchmark ouvert de ComputeSDK du 23 octobre 2026, CreateOS a relevé un temps médian avant interactivité de 0,47 seconde avec 100 bacs à sable lancés en même temps, contre 0,68 seconde pour Cloudflare. L'entreprise indique que sa propre CI, un plugin Claude Code et Langflow tournent dessus.

Les nouveaux comptes reçoivent 500 crédits gratuits. Le calcul est affiché à environ 0,036 dollar par heure de vCPU et 0,012 par heure de Gio de RAM. CreateOS se positionne comme un remplaçant de E2B, Daytona et Modal quand les agents ont besoin d'isolation et d'un temps d'inactivité bon marché.
