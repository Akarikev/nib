# Nib — Google Play Store Listing Assets & Copy

**App:** Nib · **Package:** `com.nib.game` · **Current version:** 1.2.0
**Play listing:** https://play.google.com/store/apps/details?id=com.nib.game

All required image assets are generated in this folder (`store-assets/`) at Google Play's exact pixel specifications:

| Asset | File | Dimensions |
| --- | --- | --- |
| **App Icon** | `play-store-icon-512x512.png` | `512 × 512 px` (32-bit PNG) |
| **Feature Graphic** | `feature-graphic-1024x500.png` | `1024 × 500 px` (PNG) |
| **Phone Screenshot 1** | `phone-screenshot-1-studio-1080x1920.png` | `1080 × 1920 px` (9:16 PNG) |
| **Phone Screenshot 2** | `phone-screenshot-2-ship-1080x1920.png` | `1080 × 1920 px` (9:16 PNG) |
| **Phone Screenshot 3** | `phone-screenshot-3-upgrades-1080x1920.png` | `1080 × 1920 px` (9:16 PNG) |
| **Phone Screenshot 4** | `phone-screenshot-4-moods-1080x1920.png` | `1080 × 1920 px` (9:16 PNG) |
| **Event Image (landscape)** | `event-primary-1920x1080.png` | `1920 × 1080 px` (PNG) |
| **Event Image (square)** | `event-square-1080x1080.png` | `1080 × 1080 px` (PNG) |

*(Tip: Google Play also allows uploading these same 1080×1920 screenshots into the 7-inch and 10-inch tablet screenshot slots if required by the console form.)*

Regenerate everything with `bun run store-assets` (icons: `bun run icons`).

---

## Ready-to-Paste Store Listing Text

- **App name** *(max 30 chars)*:
  `Nib` (or `Nib: Cozy Coding Studio`)
- **Short description** *(79 / 80 chars)*:
  `Remember the quiet joy of coding by hand. A cozy offline dev studio simulation.`
- **Full description** *(max 4000 chars)*:
  ```text
  In a world where AI writes code in seconds, Nib is a quiet little simulation built to remember how coding used to feel.

  Remember the late-night focus? The soft glow of a desk lamp, hunting down a missing semicolon, watching your terminal logs scroll past, sipping warm coffee, and the quiet pride of shipping something small—one keystroke at a time?

  Nib brings that feeling back. Settle into an illustrated coding studio, pick your developer mascot, personalize your terminal with a nickname, and build one small project at a time—from a 15-second "Hello, world" and lo-fi beat scripts to indie games and a tiny OS from scratch.

  FEATURES
  • Nostalgic Coding Simulation: Choose from 12 handcrafted projects (15 seconds to 90 minutes) across Chill, Standard and Pro difficulty, and let them keep progressing offline while you live your day.
  • Your Whole Apartment: Pan through your studio, Vinyl Lounge, entrance door and bedroom, visit the city Garage to honk your horn and cruise your rides, and move between 5 homes from a Brooklyn brick loft to a Swiss Alps glass cabin.
  • NibPhone OS: Tap the phone on your desk for endless iMessage-style chats, simulated calls, Bug Squash & Code Memory arcade games, Health, Notes, live wallpapers and notifications.
  • Live Interactive Terminal & Monitor: Watch your developer's computer cycle through a code editor, terminal, preview studio, and cozy wallpaper—or open the interactive console to follow live project logs, run quick commands, and squash bugs or type lines in the Code Along mini-IDE.
  • Choose Your Developer Mascot: Pick from 4 cozy male and female developer styles and personalize your terminal with an optional nickname.
  • Adopt & Pet a Desk Cat: Save up earned coins to adopt a sleepy ginger friend who naps beside your coffee mug—tap to pet them anytime.
  • Craft Your Dream Setup: Equip a clicky keyboard, cozy headphones, dream monitor, espresso maker, OLED ultrawide, wall smart TV and cozy loft bed to boost earnings, and decorate with fairy lights, a warm desk lamp, a windowsill plant, a peachy rug, a moon print and a desk goldfish.
  • Sunny, Rainy, Moonlit & Auto Moods: Switch the window weather anytime for free, or let Auto shift naturally with the time of day.
  • Coffee Energy, Ranks & Streaks: Coffee refills every 30 minutes offline to trim 25% off a project timer, with extra cups purchasable. Climb developer ranks, build a daily coding streak, track your 28-day contribution heatmap, and claim milestone coin jars.
  • Nib Mail & Dev Events: Read, reply to and clear 18 randomized dev emails, then enjoy surprise Hacker News, StackOverflow and Friday deploy popups.
  • Passive Side-Project Income: Launch 4 indie ventures that keep earning coins offline.
  • Share Your Studio Card: Export a crisp PNG of your studio, save it to your gallery or share it with friends.
  • Cozy Soundscapes: 75 BPM lo-fi beats, gentle rain, morning birds, distant city cars, natural clicky keyboard typing and tactile haptics.
  • 100% Offline & Private: No accounts, no ads, no AI hype, and no in-app purchases. Just you, a quiet room, and the craft of coding.
  ```
- **What's New / Release Notes — 1.2.0** *(max 500 chars)*:
  ```text
  • Explore your full apartment: swipe between the Vinyl Lounge, entrance door and bedroom, and visit your city Garage to honk and cruise.
  • NibPhone OS: endless iMessages, calls, Bug Squash & Code Memory arcade games, Health, Notes and live notifications.
  • Offline lo-fi beats, rain, birds, city cars, clicky keyboard typing and haptics.
  • Share your Studio Card as a PNG, and pick Chill, Standard or Pro difficulty.
  • Auto weather shifts with the time of day.
  ```
- **What's New / Release Notes — 1.1.1**:
  ```text
  • Move to Brooklyn, San Francisco, Tokyo or the Swiss Alps; collect 5 rides up to a Vintage 911.
  • Add an OLED ultrawide, wall smart TV, cozy loft bed and a desk goldfish.
  • Launch 4 indie side projects that earn coins while you're offline, and buy extra coffee cups.
  • Read and reply to 18 dev emails, plus surprise Hacker News, StackOverflow and Friday deploy popups.
  • Open the Code Along mini-IDE to squash bugs or type lines, and track your 28-day green heatmap.
  ```

## Google Play App Content Declarations (Quick Guide)
- **Ads**: No, my app does not contain ads.
- **App Access**: All functionality is available without special access (no login).
- **Data Safety**: No user data is collected or shared (all saves remain locally on the device).
- **Target Audience**: 13+ / General audience (Simulation / Casual Game).
- **Content rating**: Expect the "Everyone" / casual-simulation band. No violence, profanity, gambling, user-generated content, or ads.

## Privacy Notes (Play Data Safety form)
- No account, no login, no analytics, no crash reporting service, no ads.
- All gameplay data stays in local AsyncStorage on the device.
- The only outbound requests are an optional version check (`https://nib.elorm.xyz/version.json`) and EAS Update for over-the-air JS updates. Both are optional and carry no personal data.
- Android permission policy: camera, microphone and media read permissions are blocked in `app.config.ts`. Media library access is requested only to save the Studio Card PNG.
- Privacy policy URL: https://nib.elorm.xyz/privacy.html

## Release Checklist (per version)
1. Bump `version` in `app.config.ts`, `package.json`, `src/config.json` and `public/version.json`.
2. Add a new entry at the top of `releases` in `src/changelog.json` (drives the in-app What's New screen).
3. Update the "What's New" copy above.
4. Regenerate assets if the UI changed: `bun run store-assets`.
5. Build and submit: `eas build --platform android --profile production` then `eas submit --platform android --profile production` (Play internal track, draft).
6. Publish the Play release notes and promote from internal testing when ready.

`runtimeVersion` follows `appVersion`, so over-the-air updates only reach builds with the same version. Any native change (dependency, permission, config plugin) needs a new store build.
