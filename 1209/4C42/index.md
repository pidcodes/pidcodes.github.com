---
layout: pid
title: Bootloader
owner: Logica
license: Apache-2.0
site: https://github.com/felix-homelab/logica
source: https://github.com/felix-homelab/logica/tree/main/firmware/bootloader
---
Independent open source USB bootloader (WCH CH569, written in Rust) that installs the Logica firmware on the DLA-32 Plus logic analyser made by FNIRSI. It is not FNIRSI's product and is not affiliated with or endorsed by FNIRSI. It enumerates as its own USB device, so that the host can tell a device waiting for firmware from a running analyser.
