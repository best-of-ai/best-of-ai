---
title: Context7
name: Context7
subtitle: Service et serveur MCP qui alimente les assistants de code avec une documentation de bibliothèques à jour et propre à chaque version
slug: context7
description: Context7 est un service d'Upstash, aussi disponible comme serveur MCP, qui injecte la documentation et les exemples de code à jour d'une bibliothèque dans le prompt de votre assistant de code à IA. Il vise à empêcher les modèles d'utiliser des API obsolètes ou inventées.
website: https://context7.com
logo_url: ''
category: devtools
category_name: Outils de développement
price: Freemium
featured: false
rank: 6
alternatives:
- firecrawl
- tavily
- jina-ai
- mintlify
- pieces-for-developers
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
- model_based
i18n_source: '9b3949f87919'
---

Les assistants de code sont entraînés sur des données qui ont une date limite, et suggèrent donc souvent des fonctions renommées, supprimées ou qui n'ont jamais existé. Context7 y répond en tenant un index de la documentation de milliers de bibliothèques et de frameworks et en injectant dans le prompt les extraits pertinents et à jour lorsque l'on pose une question. On ajoute une phrase comme use context7 à sa demande, ou l'on configure son assistant pour l'appeler automatiquement.

Il fonctionne comme serveur MCP et se branche donc à Cursor, Claude Code, VS Code, Windsurf et de nombreux autres clients avec une courte entrée de configuration. Le serveur propose des outils pour résoudre le nom d'une bibliothèque en identifiant puis récupérer la documentation d'un sujet, et l'on peut figer une version précise pour que les réponses correspondent à celle de son projet. L'index est construit à partir de documentations et de dépôts publics, et l'on peut soumettre ou mettre à jour des bibliothèques.

Context7 a un niveau gratuit avec des limites de débit, une clé d'API les relève, et des forfaits payants existent pour un usage plus intensif ou en équipe. C'est un ajout léger pour qui s'est déjà fait piéger par des API hallucinées. Il ne remplace pas la lecture de la documentation pour le code critique, et la couverture varie selon les bibliothèques.
