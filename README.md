# PS4 FW 13.52 WebKit Exploit - Educational Research

WebKit type confusion exploit (SSV / history.replaceState) for PS4 firmware 13.52.

## What this is

A browser-based userland exploit that achieves arbitrary read/write in the PS4's WebKit process. Tested on FW 13.52.

## How it works

1. Triggers a type confusion bug in WebKit's `history.replaceState` to corrupt a typed array
2. Uses the corrupted array to build `addrof` (leak JS object addresses) and `read64`/`write64` (arbitrary memory R/W) primitives
3. Achieves stable userland R/W — confirmed working on FW 13.52

## Limitations

- Userland only — kernel jailbreak not included
- FW 13.52 uses KPTI; kernel pages are not accessible from userland via this primitive
- Full kernel exploit would require chaining a separate kernel vulnerability

## Usage

Serve `jb.html` over HTTP and open it in the PS4 browser. Add `?jb=1` to attempt the jailbreak gate.

## Disclaimer

For educational and research purposes only. Study of memory safety vulnerabilities and exploitation techniques.
