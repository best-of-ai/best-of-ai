---
title: CreateOS Sandbox
name: CreateOS Sandbox
subtitle: Sandboxes de micro-VM Firecracker que dão a cada agente de IA o seu próprio computador
slug: createos-sandbox
description: O CreateOS Sandbox executa cada carga de trabalho de agente em uma micro-VM Firecracker com kernel próprio e rede privada. Uma sandbox pode ser pausada para parar a cobrança de vCPU mantendo o estado, e não há taxa de saída de dados.
website: https://createos.sh/products/sandbox
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

Cada sandbox é uma micro-VM, então o agente tem seu próprio kernel em vez de dividi-lo com outras cargas de trabalho. Você cria uma sandbox pelo código, escolhe um tamanho como 4 vCPU e 4 GiB, envia arquivos, executa comandos e lê a saída. Uma lista de saídas permitidas pode limitar uma sandbox a poucos hosts, e as sandboxes podem ser conectadas por uma rede privada.

Sandboxes ociosas podem pausar depois de um tempo definido, com disco e memória preservados, e a cobrança é por segundo. No benchmark aberto do ComputeSDK de 23 de outubro de 2026, o CreateOS registrou uma mediana de tempo até ficar interativo de 0,47 segundo com 100 sandboxes iniciadas ao mesmo tempo, contra 0,68 segundo da Cloudflare. A empresa diz que sua própria CI, um plugin do Claude Code e o Langflow rodam nele.

Contas novas recebem 500 créditos gratuitos. A computação sai a cerca de 0,036 dólar por hora de vCPU e 0,012 por hora de GiB de RAM. O CreateOS se posiciona como substituto de E2B, Daytona e Modal quando os agentes precisam de isolamento e de tempo ocioso barato.
