---
sidebar_position: 3
title: "sample_v4l2_meta_ts User Guide"
description: "Metadata sample: reads the metadata node paired with a capture node and prints frame id, camera id and timestamps"
---

# sample_v4l2_meta_ts User Guide

## Overview

Reads the metadata node paired with the capture node (`vs-videoN-meta`) and prints, per frame, the frame id, camera id and frame-start timestamp of the global time domain from the HBTS record, side by side with the software timestamp of the video frame. Metadata flows only while the video node streams, so the sample runs the capture too.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video6 --frames 90
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `--frames` | Frame count, default 90 |
