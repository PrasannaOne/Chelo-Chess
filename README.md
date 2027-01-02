<div align="center">

# Chelo — Offline-First Chess Companion

**An ad-free, offline-first chess companion for web (PWA) and Android (`dev.prasannaone.chelo`) — built from scratch by solo developer [Prasanna](https://prasannaone.github.io/).**

[**Play at chelo.in**](https://chelo.in/) · [**Google Play**](https://play.google.com/store/apps/details?id=dev.prasannaone.chelo) · [**Offline Game Review**](https://chelo.in/review) · [**CheloFlips**](https://chelo.in/flips/) · [**Benchmarks**](https://chelo.in/benchmarks) · [**Discord**](https://discord.gg/JCm6Jc2TnZ)

</div>

---

## About Chelo

**Chelo** is a calm, lightweight chess companion powered by an original C++20 / WebAssembly NNUE engine that runs right on your device. Your companion starts at beginner strength and grows alongside you — no ads, no third-party ad trackers, and no account required for offline play.

* **Play, Puzzles & Study:** Adaptive companion sparring, offline tactical puzzles, opening practice, and Chess Guide.
* **Offline Game Review (Chess.com & Lichess Import):** Review your own games — or inspect any public player's games from Chess.com or Lichess — locally on your device at [chelo.in/review](https://chelo.in/review).
* **Live PvP & Standings:** Peer-to-peer WebRTC matches with friends, shareable challenge links, and optional community Standings.
* **Global Languages & Regional Dialects:** Multilingual interface plus localized companion commentary and regional dialects with full right-to-left (RTL) support — see [chelo.in/languages.md](https://chelo.in/languages.md).
* **CheloFlips Mod Hub:** Swipe and play live community boards, start 1-tap Live Flip Challenges, and install custom piece sets, boards, color themes, audio, and move FX at [chelo.in/flips](https://chelo.in/flips/).

---

## Built for Trust & Verification

* **Original Engine, Open Benchmarks:** Written from scratch in C++20 (not a Stockfish or third-party derivative). Standalone Windows and Linux UCI binaries (`Chelo 1.0.1` and `CheloM 1.0.1`) for CuteChess, Arena, BanksiaGUI, Lucas Chess, and CCRL/CEGT testing are published in [**PrasannaOne/Chelo-UCI**](https://github.com/PrasannaOne/Chelo-UCI), with unhandicapped 1,000-game CCRL-anchor gauntlet reports at [chelo.in/benchmarks](https://chelo.in/benchmarks).
* **Privacy by Default:** Offline play collects zero personal data. Optional cloud saves can be exported anytime as a portable `.chelo` file or permanently deleted in one tap from the app or web.
* **Clear Rules & Human Support:** Plain-English [Privacy Policy](https://chelo.in/privacy), [Terms of Service](https://chelo.in/terms), and direct founder support at [support@chelo.in](mailto:support@chelo.in).

---

## Create a Custom Mod Pack (`starter-mod-pack/`)

Everything you need to build a custom board, piece set, color theme, sound pack, or move FX for Chelo lives in [`starter-mod-pack/`](starter-mod-pack/):

1. Copy or download [`starter-mod-pack/`](starter-mod-pack/) (or grab a localized starter ZIP directly from Chelo Settings or CheloFlips).
2. Edit `theme.json`, swap any assets in `pieces/`, `board/`, `audio/`, or `fx/`, and remove anything you want left as Chelo defaults.
3. Compress the folder into a `.zip` (under 6 MB) and load it via **Chelo → Settings → Custom mod packs**, or publish it directly on [**CheloFlips**](https://chelo.in/flips/).
4. Share your creations on [**CheloFlips**](https://chelo.in/flips/) or in the [**Chelo Discord**](https://discord.gg/JCm6Jc2TnZ).

Full packaging limits, filenames, audio mixing, and FX craft rules are in [`starter-mod-pack/README.md`](starter-mod-pack/README.md) and online at [chelo.in/pack.md](https://chelo.in/pack.md).

---

## Official Links & Documentation

| Resource | Link |
| :--- | :--- |
| **Web App (PWA)** | [chelo.in](https://chelo.in/) · [Explore](https://chelo.in/explore) |
| **Android App** | [Google Play (`dev.prasannaone.chelo`)](https://play.google.com/store/apps/details?id=dev.prasannaone.chelo) |
| **Offline Game Review** | [chelo.in/review](https://chelo.in/review) |
| **CheloFlips Mod Hub** | [chelo.in/flips](https://chelo.in/flips/) · [Mod Pack Spec](https://chelo.in/pack.md) |
| **Desktop UCI Engines** | [github.com/PrasannaOne/Chelo-UCI](https://github.com/PrasannaOne/Chelo-UCI) · [Benchmarks](https://chelo.in/benchmarks) |
| **Reference Docs** | [Languages (`languages.md`)](https://chelo.in/languages.md) · [Site Index (`llms.txt`)](https://chelo.in/llms.txt) |
| **Community & Support** | [Discord](https://discord.gg/JCm6Jc2TnZ) · [Ko-fi](https://ko-fi.com/PrasannaOne) · [support@chelo.in](mailto:support@chelo.in) |
| **Legal & Trust** | [Privacy Policy](https://chelo.in/privacy) · [Terms of Service](https://chelo.in/terms) · [Security Policy](SECURITY.md) |

---

## License

* **Chelo Brand, App & Docs:** Copyright © 2026–2027 Prasanna Venkatachalam. All Rights Reserved.
* **Starter Mod Pack (`starter-mod-pack/`):** Released under the **MIT License** so creators can freely remix, customize, and share their own packs. See [`LICENSE`](LICENSE) for details.
