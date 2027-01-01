---
title: NVIDIA GH200 Grace Hopper Superchip
name: NVIDIA GH200 Grace Hopper Superchip
slug: nvidia-gh200
subtitle: NVIDIAs erster Grace-Hopper-Chip, eine Grace-CPU und eine GPU der H100-Klasse, verbunden über NVLink-C2C
description: NVIDIAs erster Grace-Hopper-Chip, eine Grace-CPU und eine GPU der H100-Klasse, verbunden über NVLink-C2C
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

Der GH200 bringt eine Arm-Grace-CPU mit 72 Kernen und eine Hopper-GPU in einem Modul zusammen, verbunden über NVLink-C2C mit 900 GB/s, sodass beide einen gemeinsamen Speicherraum nutzen. Die ursprüngliche Version hat 96 GB HBM3 an der GPU und bis zu 480 GB LPDDR5X auf der CPU-Seite, eine spätere HBM3e-Version erhöht den GPU-Speicher auf 144 GB, insgesamt also etwa 576 bis 624 GB schneller Speicher. Dieser große Pool erlaubt es einem Knoten, Modelle und Key-Value-Caches zu betreiben, die auf einer einzelnen H100 nicht Platz hätten. Er wird in Supercomputern, in GH200-NVL32- und NVL2-Systemen und in Cloud-Instanzen mehrerer Anbieter eingesetzt.
