# USB Wi-Fi Adapter Lab

Personal cybersecurity lab project: learning wireless penetration testing (monitor mode, packet capture, WPA2 handshake analysis) on my own home network, using a USB Wi-Fi adapter in a Kali Linux VM. Done for cybersecurity diploma study and skill-building.

> **Scope note:** Everything here targets hardware and networks I own (my own router, my own Kali VM). This repo is private and should stay that way — it may reference captured handshake files and crack attempts against my own Wi-Fi password.

## Setup

- **Host:** HP OMEN 16 (Intel Core Ultra 7 255H, RTX 5050 Laptop GPU, Windows 11)
- **VM:** Kali Linux, running in VMware Workstation Pro
- **Adapter:** Qualcomm Atheros AR9271 chipset (USB) — supports monitor mode and packet injection natively, no driver patching needed

## Repo layout

- `notes/` — dated session logs: what I did, why, and what I learned
- `commands/` — raw command history/snippets used each session, with annotations
- `screenshots/` — terminal/output screenshots (added as sessions are connected to the desktop app, or pasted in manually)
- `docs/` — the final "teach-it-back" write-up(s), built from the notes once a phase of the project wraps up

## Progress log

See `notes/` for dated entries. Latest: [2026-12-30](notes/2026-12-30-wpa2-capture-and-crack-attempt.md)

## Disclaimer

This is educational work against my own equipment only. None of the techniques here should be used against networks or devices you don't own or have explicit written permission to test.
