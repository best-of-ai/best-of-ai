---
title: 'NVIDIA GH200 Grace Hopper Superchip'
name: 'NVIDIA GH200 Grace Hopper Superchip'
slug: 'nvidia-gh200'
subtitle: 'NVIDIA''s first Grace Hopper chip, a Grace CPU and H100-class GPU joined by NVLink-C2C'
description: 'NVIDIA''s first Grace Hopper chip, a Grace CPU and H100-class GPU joined by NVLink-C2C'
manufacturer: 'nvidia'
hardware_type: 'Datacenter'
architecture: 'Hopper'
release_date: '2023-05-29'
process_node: '4nm'
vram_gb: 96
memory_type: 'HBM3'
memory_bandwidth_gbps: 4000
tdp_watts: 1000
interface: 'NVLink-C2C'
product_url: 'https://www.nvidia.com/en-us/data-center/grace-hopper-superchip/'
logo_url: ''
rank: 7
date: '2026-12-31'
tags: [datacenter-accelerator, hopper, grace, unified-memory, hbm3]
---

The GH200 puts a 72-core Arm Grace CPU and a Hopper GPU in one module, linked by NVLink-C2C at 900 GB/s so the two share a single memory space. The original version has 96 GB of HBM3 beside the GPU and up to 480 GB of LPDDR5X on the CPU side, and a later HBM3e version raises the GPU memory to 144 GB, for roughly 576 to 624 GB of fast memory in total. That large pool lets one node run models and key-value caches that would not fit on an H100 alone. It is used in supercomputers and in GH200 NVL32 and NVL2 systems, and in cloud instances from several providers.
