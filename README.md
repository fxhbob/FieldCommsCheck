# FieldCommsCheck

**A field-diagnostics tool for HVAC and building-automation communication networks, built by a working technician with a team of AI coding agents.**

> **Source code is not public at this time.** This repository holds the project description and screenshots only. The application itself lives in a private repository.

I'm an HVAC/gas technician in Montreal. On job sites I constantly need to answer one question quickly: *is the controls network talking, and if not, why?* FieldCommsCheck is the Windows tool I built to answer that, and I use it in my daily work.

It's written in Python with a Tk interface and ships as a single Windows `.exe`. The interface is available in English, French (Canada) and Simplified Chinese.

---

## What it does

| Protocol / mode | What the tool does |
|---|---|
| **Modbus RTU (serial, RS-485)** | Poll slaves, read registers from a point list or by address, diagnose timeouts, CRC errors and exception replies in plain language |
| **Modbus TCP** | Same workflow over the network, including unit-ID handling and data-type / byte-order decoding (int16, float32 ABCD/CDAB/BADC…) |
| **Modbus RTU passive listen** | Listen on an RS-485 bus **without transmitting** and decode the existing master/slave traffic |
| **BACnet/IP** | Device discovery (Who-Is / I-Am), direct connection to a known IP when broadcasts can't pass (VPN, routed networks), ReadProperty on objects and point tables |
| **BACnet MS/TP passive listen** | Listen on an MS/TP trunk **without transmitting**: identify active MAC addresses, check that the token is circulating, estimate Max_Master, count CRC errors, decode I-Am device instances |
| **Bus sniffer / capture** | Raw frame capture with hex/ASCII view, annotations, save and replay |
| **Subnet discovery (listen only)** | Infer which IP subnets are present on a site from passively heard traffic and the ARP cache, without sending anything |

The main screen follows the order a technician actually works in: **1. Check comms → 2. Find devices → 3. Read values → 4. Write command.** A "traffic light" diagnosis turns raw statistics into a plain-language conclusion and a suggested next step (e.g. *"Communication unstable – 10.4 % error rate. Likely causes: cable/switch quality, device too busy, possible IP conflict. Next step: poll more slowly…"*).

At the end of a visit it exports a single HTML session report for the building owner or controls contractor.

---

## Safety by design

These are live buildings. Controllers run boilers, air handlers and chillers. Doing no harm comes first:

- **Read-only by default.** The app starts in *Read-only safe mode*. The *Write command* step is locked until the technician explicitly unlocks it.
- **Writes need unlocking and a second confirmation.** The write dialog first reads the current value, shows the target clearly (e.g. *"Write P8 = 45.0"*), shows the full BACnet priority array, and asks again before anything is sent. **Enter never writes**: it only closes the dialog. Releasing a priority (writing NULL) is a separate, explicit action.
- **Listen-only modes never transmit.** The passive RS-485, MS/TP and subnet-discovery modes are receive-only by construction. Their write controls are disabled, not just hidden.
- **Active probes are opt-in.** A broadcast Who-Is warns that it may disturb running equipment and stays off until confirmed. Where possible the tool offers a directed (unicast) alternative instead.
- **Rate-limited unicast scans.** Scanning a subnet for BACnet devices uses unicast Who-Is / ReadProperty only (no broadcasts), with a hard packets-per-second limit. The scan is confirmed before it starts, needs a second confirmation for ranges larger than a /24, is restricted to the chosen network adapter, and stops immediately on *Stop*. This was verified with packet captures: zero broadcasts, and the configured rate was respected on the wire.
- **MS/TP master mode is clearly marked.** Joining the token ring as a master *does* transmit, so it sits in its own window with an orange warning, is meant for test networks, and has a one-click red stop button.

---

## How it's built: a multi-agent workflow

I'm not a full-time software engineer. FieldCommsCheck is developed with a small team of AI agents, with me as the domain expert and final reviewer:

1. **Spec**: I describe what I need on site, often with photos and screenshots from real jobs. A coordinating agent turns that into a written spec and splits it into small steps, one pull request each.
2. **Implementation**: a coding agent works on a feature branch, one branch at a time, writing both the code and automated tests (protocol decoding, safety rules, UI theme rules, GUI harness tests).
3. **CI**: every pull request is built and tested on GitHub Actions, including Windows builds of the `.exe`.
4. **Real-equipment check**: I run the PR build on my own Windows machines and, when needed, on real controllers or with packet captures (e.g. `pktmon`) before anything is merged.
5. **Merge on human approval only**: nothing merges without my explicit OK, and a PR has to pass on the latest `main` before merging.

Ground rules the agents follow: field tests are read-only unless I say otherwise, active probes and broadcasts need my approval, no force-pushes or history rewrites, and secrets never leave the machine.

---

## Screenshots

**Main window: Modbus TCP diagnosis with point list** (demo device on localhost)
![Main window](screenshots/01-main-modbus-tcp-diagnosis.png)

**BACnet MS/TP passive listen: token, MAC and CRC analysis, no transmit** (demo data)
![MS/TP passive listen](screenshots/02-mstp-passive-listen.png)

**Broadcast Who-Is is opt-in, with a warning and a unicast alternative**
![Who-Is confirmation](screenshots/03-whois-broadcast-confirmation.png)

**Write dialog: current value read first, priority array shown, explicit "Write P8 = 45.0" button** (French UI)
![Write dialog](screenshots/04-bacnet-write-dialog-priority-array.png)

All screenshots use demo or simulated devices. No customer sites are shown.

---

## What's next

- Smarter protocol decoding and automatic fault explanations straight from captured traffic
- More field-ready reporting for owners and controls contractors
- Bringing modern AI tooling to the building-automation trades, where it's still rare

## License

The contents of this repository (this README and the screenshots) are released under the [MIT License](LICENSE). The application source code is not included.
