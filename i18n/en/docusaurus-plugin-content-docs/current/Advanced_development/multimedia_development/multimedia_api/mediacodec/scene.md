---
sidebar_position: 3
title: "MediaCodec Application Scenarios"
description: "Typical application scenarios and link diagrams for RDK S100/S600 MediaCodec"
---

# MediaCodec Application Scenarios

## Single-channel encoding

The single-channel encoding scenario is shown in the figure below. Scenario0 is a simple scenario that reads a YUV video/image file from eMMC, outputs an H26x bitstream through VPU hardware encoding or a JPEG image through JPU hardware encoding, and finally saves it as a file to eMMC. Scenario1 is a complex scenario that chains upstream and downstream modules, encoding and compressing camera-captured data before saving it or transmitting it over the network or PCIe.

![Single-channel encoding scenario](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/scene-enc-single.png)

## Single-channel decoding

The single-channel decoding scenario is shown in the figure below. Scenario0 is a simple scenario that reads an H26x bitstream/JPEG image file from eMMC, outputs YUV data through VPU or JPU hardware decoding, and finally saves it as a file to eMMC. Scenario1 is a complex scenario that chains upstream and downstream modules, receiving encoded video or image data over the network or PCIe and playing it back through IDE display after VPU or JPU hardware decoding.

![Single-channel decoding scenario](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/scene-dec-single.png)

## Multi-channel encoding

The multi-channel encoding scenario is shown in the figure below. Scenario0 is a simple scenario with file input, and Scenario1 is a complex scenario that chains upstream and downstream modules. Note that in Scenario1, the capability limits of each module in the chain must be considered comprehensively.

![Multi-channel encoding scenario](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/scene-enc-multi.png)

## Multi-channel decoding

The multi-channel decoding scenario is shown in the figure below. Scenario0 is a simple scenario with file input, and Scenario1 is a complex scenario that chains upstream and downstream modules. Note that in Scenario1, the capability limits of each module in the chain must be considered comprehensively.

![Multi-channel decoding scenario](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/scene-dec-multi.png)

## Codec sample

Refer to the [sample_codec User Guide](/Advanced_development/multimedia_development/multimedia_sample/sample_codec).
