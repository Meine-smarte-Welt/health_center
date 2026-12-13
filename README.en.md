| [🇩🇪<br>**Deutsch**](README.md) | 🇬🇧<br>**English** | [🇳🇱<br>**Nederlands**](README.nl.md) |
|:-:|:-:|:-:|

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Follow-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Follow-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Read-3b6642)](https://meinesmartewelt.de)
[![Support](https://img.shields.io/badge/Support-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Health Center banner](docs/images/health-center.webp)

# Health Center 0.0.2

📖 Blog post: [meinesmartewelt.de](https://meinesmartewelt.de) (German)

Health Center automatically detects which health sensors you enabled in the Home Assistant Companion App (Android: Health Connect, iOS: Health), assigns them to user profiles and shows them in a dashboard card styled after Samsung Health.

## Features

- Automatic detection of Companion App sensors (steps, distance, floors, energy, active minutes, sleep with stages, heart rate, resting heart rate, HRV, VO₂ max, …), tolerant of different sensor names.
- Automatic assignment to profiles via the person entity (`user_id`); can be changed manually (administrator).
- Card tabs: Overview (rings + tiles), Activity, Sleep (stage chart), Heart (24 h trend), Statistics (7/30/90 days), Settings.
- Own daily history with recorder backfill; daily goals per profile; event when a goal is reached.
- Privacy: non-administrators only see their own profile (can be turned off).
- Languages: German, English, Dutch.

## New in 0.0.2

Experimental features are always active and only marked: the master switch and the single switches (integration and card) are gone, stored values are ignored. New: "Experimentell" badge with green check mark and red cross, feedback and wishes, a list of experimental features and "Meine smarte Welt" in the card settings, buttons and a privacy section in the README.

## New in 0.0.1

First version. Everything is new; see [EXPERIMENTELL.md](EXPERIMENTELL.md) (German) for untested extra features.

## Images

No screenshots yet, because the card has so far only been checked in a browser with test data.

## Requirements

- Home Assistant 2025.6 or newer
- Home Assistant Companion App with health sensors enabled (Settings → Companion App → Sensors)
- Person entities linked to a user

## Installation

**HACS:** add the custom repository `https://github.com/meine-smarte-welt/health_center` (category Integration), install, restart Home Assistant.

**Manual:** copy the folder `custom_components/health_center` to `config/custom_components/` and restart.

## Setup

Settings → Devices & services → Add integration → “Health Center”. On dashboards in storage mode the card is registered as a resource automatically. In YAML mode add the resource `/health_center_files/health-center-card.js?v=0.0.1` (JavaScript module) manually.

## The card

```yaml
type: custom:health-center-card
title: Health Center
default_tab: overview
show_sleep: true
zoom: 1
read_only: false
```

Each category has a switch `show_<category>` (`overview`, `activity`, `sleep`, `heart`, `body`, `stats`, `settings`). `profile` pins a profile (person entity). The “Body” tab is experimental and carries the badge.

## Colors

| Key | Meaning |
|---|---|
| `color_tab_active` | active tab |
| `color_success` / `color_warning` / `color_error` / `color_info` | status colors |
| `color_row_icon` | all icons |
| `color_live_banner` | banner |
| `color_steps` / `color_energy` / `color_exercise` / `color_sleep` / `color_heart` | charts |
| `color_icon_<category>` | icon color per tab |

Allowed: hex, `rgb()`, `hsl()` and `var(--…)`.

## Services

| Service | Purpose |
|---|---|
| `health_center.rescan` | search sensors and assignment again (administrator) |
| `health_center.set_goal` | set a profile's daily goal (administrator) |
| `health_center.assign_device` | assign a device to a person (administrator) |

## Events

`health_center_goal_reached`, `health_center_sensor_detected`, `health_center_sensor_lost`, `health_center_profile_added` (can be turned off in the options; no event flood at startup).

## Sensors

Number of profiles, number of detected sensors and the daily goal progress per profile.

## Version display and update notice

The version is shown in the card (cog → App version), at the top of the card editor and in the options dialog. GitHub is checked for a newer version every 12 hours. Update via HACS, restart Home Assistant, reload the browser (Ctrl+F5).

## Settings

Options (Configure): all profiles visible to everyone, send events, import history (days), default goals.

## Security

Write actions are administrator-only, input is validated in the backend, texts in the card are escaped, colors use an allowlist. **Note:** the Companion App sensors themselves are visible to all users in Home Assistant; Health Center only restricts the card. History queries (`details`) only work for visible profiles.

## Feedback and privacy

- Feedback goes to `https://feedback.meinesmartewelt.de/`. Something is sent **only after you click** "Send" or "Submit".
- The green check mark sends the project, version, feature key and the Home Assistant version. The window shows exactly these details beforehand.
- The red cross, "Give feedback" and "Suggest a wish" open the page in a window. **The popup only loads feedback.meinesmartewelt.de after a click.** There you can add text and images.
- No names, entity IDs, addresses or logs are sent automatically.
- Whether you already gave feedback on a feature is remembered by Home Assistant in your user data (`frontend/user_data`, key `health_center_feedback`), for the current version only.
- Tickets and help: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Known limitations

- **Untested:** not tested on real Android/iOS devices, only with a simulated Home Assistant (8 automated tests) and a browser check with test data.
- Sensor names are partly assumed; detection is tolerant and matches name parts.
- The format of sleep stage attributes is untested; without stages the card shows totals only.
- Recorder backfill is untested.
- The mobile app sometimes reports values only on change or with delay.
- No medical assessment; sleep score and trend hints are guide values.
- The Lovelace resource is only registered automatically in storage mode.

## Troubleshooting

- Card shows “No Companion App found”: sign in to the app, enable sensors, use “Rescan sensors” in the cog tab.
- Empty profile: the person entity must be linked to the user, or assign the device manually in the cog tab.
- Card does not load: clear the browser cache (Ctrl+F5).

## Version history

| Version | Change |
|---|---|
| **0.0.2** | Experimental features always active and marked (no switches), feedback, "Meine smarte Welt", release workflow |
| **0.0.1** | First version |

## File integrity

SHA-256 of the JSON files. The `.py`, `.js` and `.yaml` files carry their hash in the first line (`tail -n +2 file | sha256sum`).

| Datei | SHA-256 |
|---|---|
| `custom_components/health_center/icons.json` | `0eff86dff91d31975f01248b8e9741579a6555e0a1e9ac9bf550c5c538879b18` |
| `custom_components/health_center/manifest.json` | `e1e1f47373abb96e7872a23330e55dd501129d8337fb828fe6792eb0f84ff958` |
| `custom_components/health_center/strings.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/de.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/en.json` | `1159ffc22d5a6f1f84b72fc726304226359e784022b9dc670ee555bd66b3c2ec` |
| `custom_components/health_center/translations/nl.json` | `41b4cf3811faab20ae7ce5e3574db20ef65dfd256acdd7853e48077e53c95c48` |

## License

MIT, see [LICENSE](LICENSE).

