---
title: NVIDIA GH200 Grace Hopper Superchip
name: NVIDIA GH200 Grace Hopper Superchip
slug: nvidia-gh200
subtitle: NVLink-C2Cで結ばれたGrace CPUとH100クラスのGPUを持つ、NVIDIA初のGrace Hopperチップ
description: NVLink-C2Cで結ばれたGrace CPUとH100クラスのGPUを持つ、NVIDIA初のGrace Hopperチップ
manufacturer: nvidia
hardware_type: Datacenter
architecture: Hopper
release_date: '2023-05-29'
process_node: 4nm
vram_gb: 96
memory_type: HBM3
memory_bandwidth_gbps: 4000
tdp_watts: 1000
interface: NVLink-C2C
product_url: https://www.nvidia.com/en-us/data-center/grace-hopper-superchip/
logo_url: ''
rank: 7
date: '2026-12-31'
tags:
- datacenter-accelerator
- hopper
- grace
- unified-memory
- hbm3
i18n_source: '3fa15331bde1'
---

GH200は、72コアのArm Grace CPUとHopper GPUを1つのモジュールに載せ、毎秒900GBのNVLink-C2Cでつないで、両者が1つのメモリ空間を共有する製品です。初期版は、GPU側に96GBのHBM3、CPU側に最大480GBのLPDDR5Xを持ち、のちにHBM3e版でGPUメモリが144GBに増えて、高速メモリは合計でおよそ576〜624GBになります。この大きなメモリのおかげで、H100単体には載らないモデルやKVキャッシュも1ノードで動かせます。スーパーコンピューター、GH200 NVL32やNVL2のシステム、複数事業者のクラウドインスタンスで使われています。
