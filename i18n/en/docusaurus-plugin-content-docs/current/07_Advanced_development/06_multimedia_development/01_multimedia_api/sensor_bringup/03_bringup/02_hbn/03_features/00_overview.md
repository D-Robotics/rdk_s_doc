---
sidebar_position: 0
title: "Feature Topics Overview"
description: "Index of feature-level topics after camera module bring-up, currently covering multi-camera and synchronization with Lidar"
---

# Feature Topics Overview

## Scope

This chapter collects configuration and debugging topics for specific functional scenarios built on camera module bring-up. For the module bring-up process, see [HBN Camera Debugging Overview](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview). Each document is independent; read them as needed for your project.

## Document Composition

- [EMB DATA Reception and Parsing](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/emb_data): Hardware support, connection, and parsing solutions for EMB DATA (MIPI CSI-2 Embedded Data, 0x12) and embedded EMB in images, including usage of the `hb_cam_get_data` / `hb_cam_parse_embed_data` interfaces.
- [Multi-Camera and Lidar Synchronization](/Advanced_development/solutions/technical_solutions/time_synchronization/scenarios): Camera trigger and exposure synchronization mechanism based on the LPWM module, and a typical solution for synchronizing with Lidar via ETH PPS. Covers software abstraction, hardware paths, synchronization solutions, quick examples, and FAQs.
