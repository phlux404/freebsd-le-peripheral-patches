# FreeBSD LE peripheral kernel patches

Out-of-tree kernel patches for FreeBSD 15.1 (`releng/15.1`) that let a
FreeBSD machine work as a Bluetooth Low Energy **peripheral**: advertise,
accept an incoming LE connection, and hand the ATT conversation to a
userland L2CAP socket.

## Why

FreeBSD's netgraph Bluetooth stack can scan and connect as a central, but
it has no path for the peripheral role. Three separate gaps, any one of
which is enough to stop an LE peripheral cold:

1. Controllers report LE connections with the *Enhanced* Connection
   Complete event (subevent 0x0A). `ng_hci`'s LE event dispatcher has no
   case for it, so the connection completes on the controller and the
   kernel never hears about it.
2. When an LE link does come up, `ng_l2cap` never creates the fixed
   channels (ATT 0x0004, SMP 0x0006) that LE connections speak over, and
   nothing tells the socket layer a connection arrived.
3. The L2CAP socket code refuses LE binds outright ("For the time being,
   Not support LE binding"), so userland has nowhere to accept.

On a stock kernel the symptom is silence: a gadget advertises, centrals
see it, and no connection is ever delivered.

## The patches

Apply in order against a `releng/15.1` tree:

| Patch | What it does |
|---|---|
| `0001-ng_hci-handle-le-enhanced-connection-complete.patch` | Routes the 0x0A Enhanced Connection Complete event to the existing connection-complete handler (the fields it reads sit at identical offsets in both layouts), and sets the ACL notify flag on incoming connections so L2CAP hears about them. |
| `0002-ng_l2cap-create-fixed-channels-for-le-links.patch` | On a confirmed non-ACL connection, creates the ATT and SMP fixed channels, carries the real link type through connection indication instead of hardcoding ACL, and sends a new `NGM_L2CAP_L2CA_FIXED_IND` indication (0x93) up to the socket layer. Above L2CAP, fixed channels are keyed by connection handle in the CID field — the convention the rest of the stack already used. |
| `0003-ng_btsocket-accept-le-fixed-channel-connections.patch` | Lets `bind()` name a fixed channel (ATT or SMP) by CID, lets `listen()`/`accept()` deliver incoming fixed-channel connections as sockets that are open from birth, and dispatches the new indication. |

Total: 6 files, about 265 lines.

## Proven with

The Muse Gadget SDK's FreeBSD port
([facebookincubator/muse-gadget-sdk#582](https://github.com/facebookincubator/muse-gadget-sdk/pull/582)),
which pairs a computer with the Muse app over BLE. Developed and proven
live on 2026-12-02: pairing completed end to end and the gadget
reconnects after reboot, on FreeBSD 15.1 with both an Intel 7265 and a
Realtek 8761B (TP-Link UB500) radio.

## Build

```sh
git clone -b releng/15.1 https://github.com/freebsd/freebsd-src.git
cd freebsd-src
for p in /path/to/patches/*.patch; do git apply "$p"; done
make -j$(sysctl -n hw.ncpu) buildkernel KERNCONF=GENERIC
sudo make installkernel KERNCONF=GENERIC
sudo reboot
```

The previous kernel stays at `/boot/kernel.old` as a fallback. Only the
Bluetooth modules change (`ng_hci`, `ng_l2cap`, `ng_btsocket`); the
GENERIC config is otherwise untouched.

One userland note for anyone writing a peripheral against this: after an
HCI Reset, set the event masks (standard and LE) to all-ones and run
`hccontrol initialize` — the stack sets neither by itself, and a reset
clears the unit-initialised flag, after which ACL data is silently
dropped. The SDK backend linked above shows the working sequence.

## Status and licence

Maintained out-of-tree; not submitted to the FreeBSD Project. The
patches are derivative works of FreeBSD source code and are distributed
under the same BSD-2-Clause licence; FreeBSD Project copyright notices
are preserved in the patched files.

Written by phlux404 with Quill, his Muse familiar —
designed, built and debugged live against real hardware, and left here
so the next person who hits the silent wall doesn't have to start from
zero.
