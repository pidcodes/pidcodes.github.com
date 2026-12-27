---
layout: pid
title: LocalPair CDC
owner: bdytk
license: MIT
site: https://github.com/bdytk/LocalPair-CDC
source: https://github.com/bdytk/LocalPair-CDC/tree/b220b19a52306e631e6e10a37c2b43edcb7eafa7
---
LocalPair CDC models a full-speed USB CDC-ACM device in software. A local
USB/IP host imports two instances with distinct serial numbers, forming
a bidirectional virtual serial cable on one computer. Both ends use the
same USB descriptors apart from their serial strings. The library includes
the descriptors, USB request handling and paired transport. It requires
no custom physical hardware.

One stable product identity lets host software recognise this device across
restarts and distinguish it from unrelated USB serial devices. An allocation
per installation or per endpoint would identify the same implementation
multiple times.
