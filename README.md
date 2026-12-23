# Nib

A cozy offline developer studio game. Pick a project, let your little developer code, collect coins, and build out your apartment, garage, and dream setup. Android first, with a browser preview.

**Live on Google Play:** <https://play.google.com/store/apps/details?id=com.nib.game> · Current version: **1.2.0** · Package: `com.nib.game`

## Play locally

```sh
cd /home/elorm/Desktop/projects/nib
bun install
bun run start
```

Scan the QR code with the SDK 57-compatible Expo Go Android app. For a browser preview run `bun run web`. `bun run android` opens an available Android emulator/device through Expo Go.

Keep the phone and computer on the same Wi-Fi. To generate a shareable QR from the LAN URL: `bun run qr exp://YOUR_LAN_IP:8081`. After changing Babel/animation dependencies, restart Metro with `bunx expo start --lan --clear`.

## Checks

```sh
bun run typecheck
bun run test
bunx expo install --check
bun run export
```

`bun run export` writes Android Hermes + web bundles to `dist/` (not an installable APK/AAB).

## Features (v1.2.0)

- **12 coding projects** from a 15-second "Hello, world" to a Tiny OS, with Chill / Standard / Pro difficulty. Progress continues offline using the device clock.
- **4 developer mascots** (Leo, Maya, Kai, Zoe) with an optional terminal nickname, interactive terminal, and live monitor screens.
- **Pannable apartment**: studio, Vinyl Lounge & entrance door, bedroom, and a city **Garage** with 5 collectable rides.
- **5 moveable homes** (Brooklyn, San Francisco, Tokyo, Swiss Alps, …), room tech, decorations, and an adoptable desk cat.
- **NibPhone OS**: iMessage-style chats, simulated calls, Bug Squash & Code Memory arcade games, Health, Notes, notifications.
- **Nib Mail**, dev events, **Code Along** mini-IDE, 28-day heatmap, ranks, streaks, and passive side-project income.
- **Coffee energy**: up to 3 charges (extra cups purchasable), refills every 30 minutes offline; each use trims 25% off a running project.
- **Offline lo-fi beats, soundscapes, and haptics**; Sunny / Rainy / Moonlit / Auto weather.
- **Studio Card** export as a PNG (save to gallery or share).

Release history lives in `src/changelog.json` and is shown in-app via What's New.

## Privacy & data

No accounts, ads, analytics, or in-app purchases. Gameplay is fully offline; saves stay local to the installation/browser origin (AsyncStorage). Clearing app data or uninstalling loses the save. An unreadable save is retained with a retry screen rather than silently reset. Changing the device clock can advance projects.

The only network use is the optional update check (`https://nib.elorm.xyz/version.json`) and EAS Update (OTA). Android blocks camera, microphone, and media read permissions; media library is used only to save the Studio Card. Privacy policy: `public/privacy.html` (served at nib.elorm.xyz).

## Releasing

Builds and submissions use EAS (`eas.json`, owner `elormtsx`):

```sh
eas build --platform android --profile production   # AAB, auto-incremented versionCode
eas submit --platform android --profile production  # Play internal track, draft
eas update --channel production                     # JS-only OTA update
```

`runtimeVersion` follows `appVersion`, so OTA updates only reach builds with the same `version`. Any native change (dependency, permission, plugin) requires a new store build and a version bump.

To ship a new version: bump `version` in `app.config.ts`, `package.json`, `src/config.json`, and `public/version.json`; add an entry to `src/changelog.json`; update `store-assets/README.md` release notes.

Store listing copy and Play-spec images: `store-assets/` (regenerate with `bun run store-assets`; icons with `bun run icons`).

## Where to work

- `App.tsx`: main screen, navigation, and serialized persistence actions.
- `src/game/game.ts`: catalog, pricing, progress, rewards, and save validation (tests in `game.test.ts`). `events.ts` and `mail.ts` hold dev events and Nib Mail content.
- `src/components/room.tsx`, `developer.tsx`: SVG apartment, furniture, mascots, cat, and reduced-motion-aware animation.
- `src/components/phone.tsx`, `garage.tsx`, `mail.tsx`, `code-along.tsx`, `terminal.tsx`, `studio-card.tsx`: feature screens.
- `src/components/shop.tsx`, `settings.tsx`, `onboarding.tsx`, `whats-new.tsx`, `update-prompts.tsx`, `privacy.tsx`: shop, settings, and app-lifecycle UI.
- `src/components/ui.tsx`, `toast.tsx`, `alert.tsx`, `float-pop.tsx`: shared icons, notifications, and effects.
- `src/config.json`: app name, version, version-check URL, and Play Store URL shared with Expo config.
- `AGENTS.md` and `continual-learning.json`: durable agent instructions and latest development checkpoint.
