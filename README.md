# Hi, I'm Woosung Choi (최우성)

**Cross-Platform App Developer** — React Native · Expo · Flutter · iOS (Swift)

I build and operate production mobile apps across content, AI chat, education, and BLE/IoT domains (10+ apps shipped over 6 years). Lately I focus on multi-app React Native monorepos, native performance debugging, and deterministic AI-assisted engineering workflows.

## What I Work On

- **Multi-App React Native Platform**: Built and maintain 4 production React Native (Expo) apps from scratch in a single `pnpm` + `Turborepo` monorepo with isolated builds, store submissions, and EAS Update OTA channels.
- **Reliability & Performance Debugging**: Stabilized an Android React Native migration crash rate from `0.92%` (28-day initial transition average) down to `0.12%` (`0.03%` on `5.0.5`), improved 28-day Play rating (`2.20 → 2.63`), and reduced Android clip feed drag first-frame UI draw time to `< 1ms` via a Reanimated UI-thread snap worklet.
- **Native & End-to-End Ownership**: Flutter (`Provider`, `BLoC`, `Riverpod`, `Shorebird`, `Codemagic`), Swift/Kotlin native modules (`CallKit`, `PushKit`, `PiP`, `WidgetKit`, `CoreBluetooth`, `Platform Channel`), and cross-boundary server/DB root-cause fixes when mobile issues originate upstream.
- **Deterministic AI Engineering Harness**: Sped up an 11-gate local verification suite (`5` typechecks with concurrency-2 parallel execution and worktree incremental caches) from `73.5s` cold to `15.6s` warm (`~4.8x` faster vs `74.8s` baseline median), paired with blind Cold Read reviews and real-device QA automation.

## Featured Public Work

| Project | Description | Stack |
| --- | --- | --- |
| [**rn-agent-skills**](https://github.com/Urusung/rn-agent-skills) (`v1.2.0`, MIT) | Production React Native & Expo engineering skills (`8` skills, `9` dev-loop playbooks, blind Cold Read review) and `10` zero-dependency Node.js helper scripts (`52/52` CI unit tests on Node 20 & 22) for Claude Code, Codex, Gemini, and Cursor. | Node.js · React Native · Expo · CI |
| [**My Select Shop (나만의 편집샵)**](https://myselectshop.pages.dev/) | Live full-stack fashion select-shop explorer, release/collab feed (30-min ingestion & JP→KR translation), price & cm garment-measurement comparison, AI taste ranking with fallback, and an agent-friendly Node.js CLI (`59/59` unit tests). | React · TypeScript · Cloudflare Workers · D1 · Workers AI · CLI |

## Core Stack

- **Mobile**: React Native, Expo, Flutter, TypeScript, Dart, Swift, Kotlin, Reanimated, Zustand, BLoC, Riverpod
- **Infra & Ops**: pnpm, Turborepo, EAS Build/Submit/Update, Shorebird, Codemagic, Firebase (Crashlytics, Analytics, Remote Config), AppsFlyer, GitHub Actions, Cloudflare Workers/D1
- **AI Workflows**: Codex, Claude Code, Gemini, MCP
