![Moto G4 Linux — Hermes with a face and a voice, plus a real Linux terminal](https://raw.githubusercontent.com/holiveiraa/moto-g4-linux/main/docs/assets/banner.svg)

# Moto G4 Linux handbook

Give a retired phone a second life as a **fullscreen Hermes voice companion**
and a **native Linux terminal**. Open the animated face, say **Olá Hermes**,
converse hands-free and return to persistent terminal tabs, SSH and Tailscale.

[Comece em português](https://github.com/holiveiraa/moto-g4-linux/wiki/Portugues) · [Source and screenshots](https://github.com/holiveiraa/moto-g4-linux/blob/main/README.md) ·
[Contribute](https://github.com/holiveiraa/moto-g4-linux/wiki/Contributing)

> **Experimental source port.** The reference is a Moto G4 Plus **XT1640 /
> athene P2A, 2 GB / 32 GB**. There is no universal installer or public flashable
> image. Check the hardware and recovery path before any device writes.

## Start here

| You want to… | Start with… |
| --- | --- |
| Connect your existing Hermes to the Moto | [First connection checklist](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Setup#first-connection-checklist) / [tutorial em português](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Quickstart-PT) |
| Tell Hermes what to prepare on its server side | **[Instructions to send your Hermes agent](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Server-Agent)** — includes ready-to-copy prompts |
| See the face, terminal and controls | [Screenshot gallery](https://github.com/holiveiraa/moto-g4-linux/wiki/Screenshots) |
| Install Linux on another handset | [Hardware compatibility](https://github.com/holiveiraa/moto-g4-linux/wiki/Hardware-Status), [agent workflow](https://github.com/holiveiraa/moto-g4-linux/wiki/Agent-Installation), [installation/recovery](https://github.com/holiveiraa/moto-g4-linux/wiki/Installation) |

## Connect your Hermes

The **Moto app** handles voice activation through Groq, microphone capture,
transcription, the face and playback. **Your existing Hermes** handles the
chosen agent profile, conversation/tools and Edge speech synthesis. The phone
uses a separate conversation in that profile; **Nova conversa** changes context
without resetting Telegram. Closing the app releases audio and restores Linux.

For Umbrel, the existing app gateway/login stays in front of Hermes's built-in
chat/audio APIs. Password-only and challenged 2FA accounts are supported. No
extra server plugin is required for the documented contract. The owner gives
the [server guide](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Server-Agent) to Hermes itself; the client agent
does not administer the Umbrel host or configure Hermes remotely.

The app is installed on the reference phone with native fixture tests passing.
Real wake/noise, thermal/battery and complete live conversation acceptance
remain open. [Current evidence](https://github.com/holiveiraa/moto-g4-linux/wiki/Hardware-Status#fullscreen-hermes-voice-pet-revision--installed-live-voice-pending).

## Use your phone

The [user guide](https://github.com/holiveiraa/moto-g4-linux/wiki/User-Guide) covers Hermes voice commands, terminal tabs, keyboard shortcuts, saved
Wi-Fi, first Tailscale enrollment, SSH favorites, dictation, audio and power.
For failures, start with [troubleshooting](https://github.com/holiveiraa/moto-g4-linux/wiki/Troubleshooting) and preserve logs
privately before changing the system.

## Build and contribute

| Goal | Guide |
| --- | --- |
| Build the kernel, boot components and clean userspace | [Building](https://github.com/holiveiraa/moto-g4-linux/wiki/Building) |
| Understand boot, services, UI and integration contracts | [Architecture](https://github.com/holiveiraa/moto-g4-linux/wiki/Architecture) |
| Review the Alpine UI update and its validation | [Interface refresh](https://github.com/holiveiraa/moto-g4-linux/wiki/Interface-Refresh) |
| Review the Rust voice companion and Umbrel integration | [Hermes research and implementation](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Assistant-Plan) |
| Build and configure the optional voice companion with your own account | [Hermes setup](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Setup) |
| Let Hermes prepare its own app side, without Umbrel host access | [Hermes-side agent instructions](https://github.com/holiveiraa/moto-g4-linux/wiki/Hermes-Server-Agent) |
| Verify changes without disturbing live sessions | [Testing](https://github.com/holiveiraa/moto-g4-linux/wiki/Testing) |
| Propose fixes and contribute | [Contributing](https://github.com/holiveiraa/moto-g4-linux/wiki/Contributing) |
| Understand security limits and report vulnerabilities | [Security](https://github.com/holiveiraa/moto-g4-linux/wiki/Security) |
| Prepare source or future binary releases | [Release preparation](https://github.com/holiveiraa/moto-g4-linux/wiki/Releases) |
| Maintain this handbook and its Wiki export | [Wiki maintenance](https://github.com/holiveiraa/moto-g4-linux/wiki/Wiki-Maintenance) |

## Built on the community

The port builds on postmarketOS research, the Motorola/Qualcomm Linux kernel,
lk2nd, Alpine, AsteroidOS and the terminal/network/audio ecosystems. Read the
[credits](https://github.com/holiveiraa/moto-g4-linux/wiki/Credits), [notices](https://github.com/holiveiraa/moto-g4-linux/blob/main/NOTICE.md),
[license scope](https://github.com/holiveiraa/moto-g4-linux/wiki/Licenses) and [source pins](https://github.com/holiveiraa/moto-g4-linux/blob/main/sources.lock.json).

These public guides are maintained in the source repository and exported to the
Wiki. Private development journals, device identifiers, credentials and backups
stay outside both repositories.
