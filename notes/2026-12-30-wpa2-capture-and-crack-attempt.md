# 2026-12-30 — WPA2 handshake capture & first crack attempt

## What was done
- Captured a WPA2 4-way handshake from my own home router using the AR9271 adapter in monitor mode (Kali VM, VMware Workstation Pro).
- Ran `hashcat` against the captured hash using the `rockyou.txt` wordlist.
- Result: exhausted the wordlist, password not found.

## Status
Not cracked with rockyou alone. Next step is either a bigger/better wordlist (with rule-based mutation) or GPU acceleration — see below.

## Key blocker identified
Hashcat was running on CPU inside the Kali **VM**. VMware Workstation does not pass the host's RTX 5050 GPU through to the guest by default, so hashcat inside Kali likely can't see the GPU at all (`hashcat -I` should confirm this next session). This explains why the crack attempt was slow.

## Options going into next session
1. **Rule-based attack instead of a bigger wordlist** — apply mutation rules (capitalization, leetspeak, appended digits) to rockyou.txt rather than switching to a raw larger list. Much higher yield per hour of compute.
   - `hashcat -a 0 -m <mode> hash.hc22000 rockyou.txt -r rules/best64.rule`
2. **Bigger wordlists** — SecLists repo has larger password lists (e.g. combined lists running into the hundreds of millions of entries) if rules alone don't find it.
3. **GPU setup** — the real fix for speed. Either:
   - Run hashcat on the **Windows host** directly (native RTX 5050 access), or
   - Set up GPU passthrough from VMware to the Kali VM (not always supported on laptop hybrid-graphics/Optimus setups), or
   - Use a cloud GPU instance for one-off heavy cracking jobs.

## Commands used this session
See `commands/2026-12-30.md` for the raw command log (to be filled in as exact commands are confirmed).

## Terms / concepts to understand (for the final write-up)
- WPA2 4-way handshake and why it's crackable offline (PSK + PMK/PTK derivation)
- Monitor mode vs managed mode
- Packet injection and why the AR9271 chipset matters (native support, no patched drivers)
- Dictionary attack vs rule-based attack vs mask attack
- Why GPU matters for hash cracking (parallel hash computation vs CPU)
