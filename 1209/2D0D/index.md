---
layout: pid
title: PodBox network
owner: podbox
license: GPL-2.0-or-later
site: https://github.com/anthonyfletcher/podbox
source: https://github.com/anthonyfletcher/podbox
---
The USB network adapter that PodBox firmware presents when a player is
plugged in with USB Mode set to Network: a CDC-NCM function, bound by the
computer's own driver, through which the player serves its web app and API.
Every player running PodBox presents it, so the project needs one ID for it
rather than one per owner; it cannot use the player's own vendor ID, which
macOS will not bind a network adapter to.
