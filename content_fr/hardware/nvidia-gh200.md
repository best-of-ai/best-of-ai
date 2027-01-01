---
title: NVIDIA GH200 Grace Hopper Superchip
name: NVIDIA GH200 Grace Hopper Superchip
slug: nvidia-gh200
subtitle: Le premier chip Grace Hopper de NVIDIA, un CPU Grace et un GPU de classe H100 reliés par NVLink-C2C
description: Le premier chip Grace Hopper de NVIDIA, un CPU Grace et un GPU de classe H100 reliés par NVLink-C2C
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

Le GH200 réunit dans un module un CPU Arm Grace de 72 cœurs et un GPU Hopper, reliés par NVLink-C2C à 900 Go/s pour qu'ils partagent un seul espace mémoire. La version d'origine compte 96 Go de HBM3 côté GPU et jusqu'à 480 Go de LPDDR5X côté CPU, et une version ultérieure en HBM3e porte la mémoire du GPU à 144 Go, soit environ 576 à 624 Go de mémoire rapide au total. Ce grand ensemble permet à un nœud d'exécuter des modèles et des caches clé-valeur qui ne tiendraient pas sur un H100 seul. Il est utilisé dans des supercalculateurs, dans des systèmes GH200 NVL32 et NVL2 et dans des instances cloud de plusieurs fournisseurs.
