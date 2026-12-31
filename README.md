# IC-705 Bridge

WiFi-attached **Icom IC-705** as a TCI / rigctld transceiver with RX and TX audio for
**WS** — no USB cable. The bridge talks to the radio over its built-in WiFi/LAN, which
keeps USB hash off the receive path.

Part of the [N6NU SDR Bridges](https://bridges.n6nu.org) family.

The WS suite — **WS**, **WS-MAP** and **EME65** — lives at
<https://wsjt-x-improved.sourceforge.io>, which is where most of this work went.

<sub>Also works with WSJT-X, QMAP and MAP65.</sub>

## Download

Current release, v3.1.5:
**[ic705-bridge-3.1.5-setup.exe](https://github.com/n6nu/ic705-bridge/releases/download/v3.1.5/ic705-bridge-3.1.5-setup.exe)**
([release notes and source](https://github.com/n6nu/ic705-bridge/releases/tag/v3.1.5))

This is the first official release of the V3 series. Please don't use releases
older than v2.1.3 any more: those installers were packaged without the
Microsoft Visual C++ runtime, so on a clean Windows machine they start and
close again immediately.

Older releases: the [releases page](https://github.com/n6nu/ic705-bridge/releases).

## Setup

In WSJT-X, choose **TCI** as the radio and enable TCI audio. Both *Fake It* and
*Rig split* modes are supported.

The user guide PDF is at https://bridges.n6nu.org and is bundled in the installer
(Help → User Guide, F1).

73, Andreas, N6NU
