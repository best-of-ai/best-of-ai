---
title: SGLang
name: SGLang
subtitle: Framework de serviço de código aberto e rápido para modelos de linguagem, com cache de prefixos e saída estruturada
slug: sglang
description: O SGLang é um framework de serviço e uma interface de programação de código aberto para modelos de linguagem e multimodais. Seu RadixAttention reaproveita prefixos em cache entre requisições, lida bem com saída estruturada e escala por muitas GPUs.
website: https://github.com/sgl-project/sglang
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
price: Free
featured: false
rank: 6
alternatives:
- bentoml
- nvidia-nim
- ray
- baseten
- together-ai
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
- multimodal
- model_based
- fast
- community_driven
i18n_source: '872ecd544424'
---

O SGLang nasceu na LMSYS e na UC Berkeley como um ambiente de execução rápido e também uma linguagem para escrever programas que chamam modelos várias vezes. O ambiente de execução é a parte que a maioria usa. Seu RadixAttention guarda em uma árvore o cache dos prefixos de prompt compartilhados, então requisições que começam com o mesmo prompt de sistema, os mesmos exemplos ou o mesmo histórico de conversa pulam trabalho já feito. Isso ajuda muito em chats, laços de agentes e pipelines de recuperação, onde os prompts se repetem.

Também tem suporte embutido a decodificação restrita, de modo que a saída pode ser forçada a seguir um esquema JSON ou uma gramática sem grande lentidão, além de processamento em lote contínuo, decodificação especulativa, quantização e paralelismo por muitas GPUs. Para modelos de mistura de especialistas muito grandes, aceita paralelismo de especialistas e separar as etapas de prefill e decode em máquinas diferentes. Expõe um servidor compatível com a OpenAI, então a maior parte do código de cliente funciona sem mudanças.

O SGLang é gratuito e de código aberto e é usado em produção por vários laboratórios de IA e provedores de nuvem, muitas vezes como alternativa ao vLLM. Qual é mais rápido depende do modelo e da carga, então as equipes costumam medir os dois. Serve para engenheiros que rodam a própria inferência e precisam extrair o máximo de vazão ou uma saída estruturada confiável.
