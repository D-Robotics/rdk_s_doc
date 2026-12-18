---
sidebar_position: 2
title: "hrut_boardid"
description: "Usage of the RDK command hrut_boardid"
---

# hrut_boardid

The **hrut_boardid** command is used to get the ID of the current development board (different development boards have different IDs).

:::warning Caution
The board ID affects hardware initialization during boot, so set it with caution.
:::

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Syntax

```text
hrut_boardid
```

## Common Commands

Get the ID of the current development board:

<DocScope products="RDK S100">

```shell
root@ubuntu:~# hrut_boardid
0x6A84
```

Output description:
```text
0x   6A          8             4
     ^^          ^             ^
     ||          |             |
  Chip code   Board power design   Board design version
```

</DocScope>

<DocScope products="RDK S600">

```shell
root@ubuntu:~# hrut_boardid
0x5131310
```

Output description:
```text
0x   5131310
     ^^^^^^^
  S600 carrier board hardware ID (Board Id)
```

</DocScope>
