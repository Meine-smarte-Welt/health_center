| [🇩🇪<br>**Deutsch**](README.md) | [🇬🇧<br>**English**](README.en.md) | 🇳🇱<br>**Nederlands** |
|:-:|:-:|:-:|

[![Abonneren op YouTube](https://img.shields.io/badge/YouTube-Abonneren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Volgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Volgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Volgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lezen-3b6642)](https://meinesmartewelt.de)
[![Steunen](https://img.shields.io/badge/Steunen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Health Center banner](docs/images/health-center.webp)

# Health Center 0.0.2

📖 Blogbericht: [meinesmartewelt.de](https://meinesmartewelt.de) (Duits)

Health Center herkent automatisch welke gezondheidssensoren je in de Home Assistant Companion-app hebt ingeschakeld (Android: Health Connect, iOS: Health), koppelt ze aan gebruikersprofielen en toont ze in een dashboardkaart in de stijl van Samsung Health.

## Functies

- Automatische herkenning van Companion-app-sensoren (stappen, afstand, verdiepingen, energie, actieve minuten, slaap met fasen, hartslag, rusthartslag, HRV, VO₂max, …), tolerant voor verschillende sensornamen.
- Automatische toewijzing aan profielen via de persoon-entiteit (`user_id`); handmatig te wijzigen (beheerder).
- Kaarttabs: Overzicht (ringen + tegels), Activiteit, Slaap (fasendiagram), Hart (24-uursverloop), Statistieken (7/30/90 dagen), Instellingen.
- Eigen dagverloop met aanvulling uit de recorder; dagdoelen per profiel; gebeurtenis bij bereikt doel.
- Privacy: niet-beheerders zien alleen hun eigen profiel (uit te zetten).
- Talen: Duits, Engels, Nederlands.

## Nieuw in 0.0.2

Experimentele functies zijn altijd actief en alleen gemarkeerd: de hoofdschakelaar en de losse schakelaars (integratie en kaart) vervallen, opgeslagen waarden worden genegeerd. Nieuw: badge "Experimentell" met groen vinkje en rood kruisje, feedback en wens, lijst van experimentele functies en "Meine smarte Welt" in de kaartinstellingen, knoppen en privacysectie in de README.

## Nieuw in 0.0.1

Eerste versie. Alles is nieuw; zie [EXPERIMENTELL.md](EXPERIMENTELL.md) (Duits) voor onggeteste extra functies.

## Afbeeldingen

Er zijn nog geen screenshots, omdat de kaart tot nu toe alleen met testgegevens in een browser is gecontroleerd.

## Vereisten

- Home Assistant 2025.6 of nieuwer
- Home Assistant Companion-app met ingeschakelde gezondheidssensoren (Instellingen → Companion-app → Sensoren)
- Persoon-entiteiten gekoppeld aan een gebruiker

## Installatie

**HACS:** voeg de aangepaste repository `https://github.com/meine-smarte-welt/health_center` toe (categorie Integratie), installeer en herstart Home Assistant.

**Handmatig:** kopieer de map `custom_components/health_center` naar `config/custom_components/` en herstart.

## Instellen

Instellingen → Apparaten en diensten → Integratie toevoegen → “Health Center”. Bij dashboards in opslagmodus wordt de kaart automatisch als resource geregistreerd. In YAML-modus voeg je de resource `/health_center_files/health-center-card.js?v=0.0.1` (JavaScript-module) handmatig toe.

## De kaart

```yaml
type: custom:health-center-card
title: Health Center
default_tab: overview
show_sleep: true
zoom: 1
read_only: false
```

Elke categorie heeft een schakelaar `show_<categorie>` (`overview`, `activity`, `sleep`, `heart`, `body`, `stats`, `settings`). `profile` legt een profiel vast (persoon-entiteit). Het tabblad “Lichaam” is experimenteel en draagt de badge.

## Kleuren

| Sleutel | Betekenis |
|---|---|
| `color_tab_active` | actief tabblad |
| `color_success` / `color_warning` / `color_error` / `color_info` | statuskleuren |
| `color_row_icon` | alle pictogrammen |
| `color_live_banner` | banner |
| `color_steps` / `color_energy` / `color_exercise` / `color_sleep` / `color_heart` | diagrammen |
| `color_icon_<categorie>` | pictogramkleur per tabblad |

Toegestaan: hex, `rgb()`, `hsl()` en `var(--…)`.

## Services

| Service | Doel |
|---|---|
| `health_center.rescan` | sensoren en toewijzing opnieuw zoeken (beheerder) |
| `health_center.set_goal` | dagdoel van een profiel instellen (beheerder) |
| `health_center.assign_device` | apparaat aan een persoon toewijzen (beheerder) |

## Gebeurtenissen

`health_center_goal_reached`, `health_center_sensor_detected`, `health_center_sensor_lost`, `health_center_profile_added` (uit te zetten in de opties; geen gebeurtenissenvloed bij het starten).

## Sensoren

Aantal profielen, aantal herkende sensoren en de voortgang van het dagdoel per profiel.

## Versieweergave en updatemelding

De versie staat in de kaart (tandwiel → App-versie), bovenaan de kaarteditor en in het optiesdialoogvenster. Elke 12 uur wordt GitHub gecontroleerd op een nieuwere versie. Update via HACS, herstart Home Assistant, laad de browser opnieuw (Ctrl+F5).

## Instellingen

Opties (Configureren): alle profielen voor iedereen zichtbaar, gebeurtenissen verzenden, geschiedenis importeren (dagen), standaarddoelen.

## Beveiliging

Schrijfacties alleen voor beheerders, invoer wordt in de backend gecontroleerd, teksten in de kaart worden ge-escaped, kleuren via een allowlist. **Let op:** de Companion-app-sensoren zelf zijn in Home Assistant voor alle gebruikers zichtbaar; Health Center beperkt alleen de kaart. Geschiedenisopvragen (`details`) werken alleen voor zichtbare profielen.

## Feedback en privacy

- Feedback gaat naar `https://feedback.meinesmartewelt.de/`. Er wordt **alleen na jouw klik** op "Verzenden" verstuurd.
- Het groene vinkje stuurt project, versie, functiesleutel en de Home Assistant-versie. Het venster toont vooraf precies deze gegevens.
- Het rode kruisje, "Feedback geven" en "Wens voorstellen" openen de pagina in een venster. **De pop-up laadt feedback.meinesmartewelt.de pas na een klik.** Daar kun je tekst en afbeeldingen toevoegen.
- Er worden geen namen, entiteit-ID's, adressen of logboeken automatisch meegestuurd.
- Of je al feedback over een functie hebt gegeven, onthoudt Home Assistant in je gebruikersgegevens (`frontend/user_data`, sleutel `health_center_feedback`), alleen voor de huidige versie.
- Tickets en hulp: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Bekende beperkingen

- **Ongetest:** niet getest op echte Android-/iOS-apparaten, alleen met een gesimuleerde Home Assistant (8 geautomatiseerde tests) en een browsercontrole met testgegevens.
- Sensornamen zijn deels aangenomen; herkenning is tolerant en gebruikt naamdelen.
- Het formaat van slaapfase-attributen is ongetest; zonder fasen toont de kaart alleen totalen.
- Aanvullen uit de recorder is ongetest.
- De mobiele app meldt waarden soms alleen bij wijziging of met vertraging.
- Geen medische beoordeling; slaapscore en trendhints zijn richtwaarden.
- De Lovelace-resource wordt alleen in opslagmodus automatisch geregistreerd.

## Probleemoplossing

- Kaart toont “Geen Companion-app gevonden”: log in bij de app, schakel sensoren in, gebruik “Sensoren opnieuw zoeken” in het tandwiel-tabblad.
- Leeg profiel: de persoon-entiteit moet aan de gebruiker gekoppeld zijn, of wijs het apparaat handmatig toe.
- Kaart laadt niet: wis de browsercache (Ctrl+F5).

## Versiegeschiedenis

| Versie | Wijziging |
|---|---|
| **0.0.2** | Experimentele functies altijd actief en gemarkeerd (geen schakelaars meer), feedback, "Meine smarte Welt", release-workflow |
| **0.0.1** | Eerste versie |

## Bestandsintegriteit

SHA-256 van de JSON-bestanden. De bestanden `.py`, `.js` en `.yaml` dragen hun hash in de eerste regel (`tail -n +2 bestand | sha256sum`).

| Datei | SHA-256 |
|---|---|
| `custom_components/health_center/icons.json` | `0eff86dff91d31975f01248b8e9741579a6555e0a1e9ac9bf550c5c538879b18` |
| `custom_components/health_center/manifest.json` | `e1e1f47373abb96e7872a23330e55dd501129d8337fb828fe6792eb0f84ff958` |
| `custom_components/health_center/strings.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/de.json` | `2441a7805af80da00bdd9959951467cf457529ac8d6f2f388c3ac832ea6297d0` |
| `custom_components/health_center/translations/en.json` | `1159ffc22d5a6f1f84b72fc726304226359e784022b9dc670ee555bd66b3c2ec` |
| `custom_components/health_center/translations/nl.json` | `41b4cf3811faab20ae7ce5e3574db20ef65dfd256acdd7853e48077e53c95c48` |

## Licentie

MIT, zie [LICENSE](LICENSE).

