| 🇩🇪<br>**Deutsch** | [🇬🇧<br>**English**](README.en.md) | [🇳🇱<br>**Nederlands**](README.nl.md) |
|:-:|:-:|:-:|

[![YouTube abonnieren](https://img.shields.io/badge/YouTube-Abonnieren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Folgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Folgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Folgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lesen-3b6642)](https://meinesmartewelt.de)
[![Unterstützen](https://img.shields.io/badge/Unterst%C3%BCtzen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Health Center Banner](docs/images/health-center.webp)

# Health Center 0.0.2

📖 Blogbeitrag: [meinesmartewelt.de](https://meinesmartewelt.de)

Health Center erkennt automatisch, welche Gesundheitssensoren Du in der Home-Assistant-Companion-App (Android: Health Connect, iOS: Health) aktiviert hast, ordnet sie den Benutzerprofilen zu und zeigt sie in einer Dashboard-Karte im Stil von Samsung Health.

## Funktionsumfang

- Automatische Erkennung der Companion-App-Sensoren (Schritte, Distanz, Etagen, Energie, Aktivminuten, Schlaf mit Phasen, Herzfrequenz, Ruhepuls, HRV, VO₂max u. a.), tolerant gegenüber verschiedenen Sensornamen.
- Automatische Zuordnung zu Profilen über die Person-Entität (`user_id`); manuell änderbar (Administrator).
- Karte mit Tabs: Übersicht (Ringe + Kacheln), Aktivität, Schlaf (Phasen-Diagramm), Herz (24-h-Verlauf), Statistik (7/30/90 Tage), Einstellungen.
- Eigener Tagesverlauf mit Nachladen aus dem Recorder; Tagesziele je Profil; Ereignis bei erreichtem Ziel.
- Datenschutz: Nicht-Administratoren sehen nur ihr eigenes Profil (abschaltbar).
- Mehrsprachig: Deutsch, Englisch, Niederländisch.

## Neu in 0.0.2

Experimentelles ist immer aktiv und nur gekennzeichnet: Der Hauptschalter und die Einzelschalter (Integration und Karte) entfallen, gespeicherte Werte werden ignoriert. Neu: Badge „Experimentell“ mit grünem Haken und rotem Kreuz, Rückmeldung und Wunsch, Liste der experimentellen Funktionen und „Meine smarte Welt“ in den Einstellungen der Karte, Schaltflächen und Datenschutz-Abschnitt in der README.

## Neu in 0.0.1

Erste Version. Alle Funktionen sind neu; siehe [EXPERIMENTELL.md](EXPERIMENTELL.md) für ungeprüfte Zusatzfunktionen.

## Bilder

Es liegen noch keine Screenshots bei, da die Karte bisher nur mit Testdaten im Browser geprüft wurde.

## Voraussetzungen

- Home Assistant 2025.6 oder neuer
- Home-Assistant-Companion-App mit aktivierten Gesundheitssensoren (Einstellungen → Companion-App → Sensoren)
- Person-Entitäten mit verknüpftem Benutzer

## Installation

**HACS:** Benutzerdefiniertes Repository `https://github.com/meine-smarte-welt/health_center` (Kategorie Integration) hinzufügen, installieren, Home Assistant neu starten.

**Manuell:** Ordner `custom_components/health_center` nach `config/custom_components/` kopieren und neu starten.

## Einrichtung

Einstellungen → Geräte & Dienste → Integration hinzufügen → „Health Center“. Die Karte wird bei Dashboards im Speichermodus automatisch als Ressource eingetragen. Im YAML-Modus: Ressource `/health_center_files/health-center-card.js?v=0.0.1` (Typ JavaScript-Modul) manuell eintragen.

## Die Karte

```yaml
type: custom:health-center-card
title: Health Center
default_tab: overview
show_sleep: true
zoom: 1
read_only: false
```

Jede Kategorie hat einen Schalter `show_<kategorie>` (`overview`, `activity`, `sleep`, `heart`, `body`, `stats`, `settings`). `profile` legt ein festes Profil fest (Person-Entität). Der Tab „Körper“ ist experimentell und trägt das Badge.

## Farben

| Schlüssel | Bedeutung |
|---|---|
| `color_tab_active` | aktiver Tab |
| `color_success` / `color_warning` / `color_error` / `color_info` | Statusfarben |
| `color_row_icon` | alle Symbole |
| `color_live_banner` | Banner |
| `color_steps` / `color_energy` / `color_exercise` / `color_sleep` / `color_heart` | Diagramme |
| `color_icon_<kategorie>` | Symbolfarbe je Tab |

Erlaubt sind Hex, `rgb()`, `hsl()` und `var(--…)`.

## Services

| Service | Zweck |
|---|---|
| `health_center.rescan` | Sensoren und Zuordnung neu suchen (Administrator) |
| `health_center.set_goal` | Tagesziel eines Profils setzen (Administrator) |
| `health_center.assign_device` | Gerät einer Person zuordnen (Administrator) |

## Ereignisse

`health_center_goal_reached`, `health_center_sensor_detected`, `health_center_sensor_lost`, `health_center_profile_added` (in den Optionen abschaltbar; beim Start entsteht keine Ereignisflut).

## Sensoren

Anzahl Profile, Anzahl erkannter Sensoren und je Profil der Tagesziel-Fortschritt.

## Versionsanzeige und Update-Hinweis

Die Version steht in der Karte (Zahnrad → App-Version), oben im Karten-Editor und im Optionen-Dialog. Alle 12 Stunden wird GitHub nach einer neueren Version gefragt. Update über HACS, Home Assistant neu starten, Browser neu laden (Strg+F5).

## Einstellungen

Optionen (Konfigurieren): alle Profile für alle sichtbar, Ereignisse senden, Verlauf nachladen (Tage), Standardziele.

## Sicherheit

Schreibende Aktionen nur für Administratoren, Eingaben werden im Backend geprüft, Texte in der Karte maskiert, Farben nur per Allowlist. **Hinweis:** Die Companion-App-Sensoren selbst sind in Home Assistant für alle Benutzer sichtbar; Health Center beschränkt nur die Karte. Der Verlaufsabruf (`details`) ist nur für sichtbare Profile möglich.

## Rückmeldung und Datenschutz

- Rückmeldungen gehen an `https://feedback.meinesmartewelt.de/`. Gesendet wird **nur nach Deinem Klick** auf „Senden“ bzw. „Absenden“.
- Der grüne Haken sendet Projekt, Version, Funktionsschlüssel und die Home-Assistant-Version. Das Fenster zeigt vorher genau diese Angaben.
- Rotes Kreuz, „Rückmeldung geben“ und „Wunsch vorschlagen“ öffnen die Seite in einem Fenster. **Das Popup lädt erst nach einem Klick die Seite auf feedback.meinesmartewelt.de.** Dort kannst Du Text und Bilder hinzufügen.
- Es werden keine Namen, Entitäts-IDs, Adressen oder Protokolle automatisch mitgeschickt.
- Ob Du zu einer Funktion schon eine Rückmeldung gegeben hast, merkt sich Home Assistant in Deinen Benutzerdaten (`frontend/user_data`, Schlüssel `health_center_feedback`), nur für die aktuelle Version.
- Tickets und Hilfe: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Bekannte Einschränkungen

- **Ungeprüft:** Die Integration wurde nicht an echten Android-/iOS-Geräten getestet, nur mit simuliertem Home Assistant (8 automatisierte Tests) und einer Browser-Prüfung mit Testdaten.
- Sensornamen sind teils vermutet; erkannt wird tolerant über Namensteile.
- Format der Schlafphasen-Attribute ist ungeprüft; ohne Phasen zeigt die Karte nur Summen.
- Nachladen aus dem Recorder ist ungeprüft.
- Die Mobile-App meldet Werte teils nur bei Änderung oder zeitverzögert.
- Keine medizinische Bewertung; Schlafwert und Trend-Hinweise sind Richtwerte.
- Lovelace-Ressource wird nur im Speichermodus automatisch eingetragen.

## Fehlerbehebung

- Karte zeigt „Keine Companion-App gefunden“: In der App anmelden, Sensoren aktivieren, im Zahnrad „Sensoren neu suchen“.
- Profil leer: Person-Entität muss mit dem Benutzer verknüpft sein, oder Gerät im Zahnrad manuell zuordnen.
- Karte lädt nicht: Browser-Cache leeren (Strg+F5).

## Versionshistorie

| Version | Änderung |
|---|---|
| **0.0.2** | Experimentelles immer aktiv und gekennzeichnet (keine Schalter mehr), Rückmeldung, „Meine smarte Welt“, Release-Workflow |
| **0.0.1** | Erste Version |

## Datei-Integrität

SHA-256 der JSON-Dateien. Die Dateien `.py`, `.js`, `.yaml` tragen den Hash in der ersten Zeile (`tail -n +2 datei | sha256sum`).

| Datei | SHA-256 |
|---|---|
| `custom_components/health_center/icons.json` | `0eff86dff91d31975f01248b8e9741579a6555e0a1e9ac9bf550c5c538879b18` |
| `custom_components/health_center/manifest.json` | `e1e1f47373abb96e7872a23330e55dd501129d8337fb828fe6792eb0f84ff958` |
| `custom_components/health_center/strings.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/de.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/en.json` | `1159ffc22d5a6f1f84b72fc726304226359e784022b9dc670ee555bd66b3c2ec` |
| `custom_components/health_center/translations/nl.json` | `41b4cf3811faab20ae7ce5e3574db20ef65dfd256acdd7853e48077e53c95c48` |

## Lizenz

MIT, siehe [LICENSE](LICENSE).

