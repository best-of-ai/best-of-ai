---
title: CreateOS Sandbox
name: CreateOS Sandbox
subtitle: すべてのAIエージェントに専用のコンピューターを与える、Firecracker micro-VMのサンドボックス
slug: createos-sandbox
description: CreateOS Sandboxは、エージェントの各ワークロードを、専用カーネルとプライベートネットワークを持つFirecrackerのmicro-VMで動かします。サンドボックスは状態を保ったまま一時停止してvCPUの課金を止められ、外向き通信の料金もかかりません。
website: https://createos.sh/products/sandbox
logo_url: ''
category: devtools
category_name: 開発者向け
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

各サンドボックスはmicro-VMなので、エージェントは他のワークロードと共有せず、専用のカーネルを持ちます。コードからサンドボックスを作り、4 vCPUと4 GiBのようなサイズを選び、ファイルをアップロードし、コマンドを実行して出力を読みます。外向き通信の許可リストで、サンドボックスをいくつかのホストだけに制限でき、プライベートネットワークでサンドボックス同士をつなげます。

使われていないサンドボックスは、設定した時間のあとにディスクとメモリを保ったまま一時停止でき、課金は秒単位です。2026年10月23日のComputeSDKのオープンなベンチマークで、100個のサンドボックスを同時に起動した場合のインタラクティブになるまでの時間の中央値は、CreateOSが0.47秒、Cloudflareが0.68秒でした。同社は、自社のCI、Claude Codeのプラグイン、Langflowがこの上で動いているとしています。

新しいアカウントには500クレジットが付きます。計算は、vCPU時間あたり約0.036ドル、RAM 1 GiB時間あたり約0.012ドルです。CreateOSは、エージェントに分離と安いアイドル時間が必要な場合の、E2B、Daytona、Modalの置き換えを狙っています。
