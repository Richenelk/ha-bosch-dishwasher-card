# Bosch Dishwasher Card voor Home Assistant

Een compacte Lovelace-kaart voor je Bosch/Siemens vaatwasser via de **Home Connect Alt** integratie: programma, status, eindtijd, voortgangsbalk en bediening in één kaart.

```
┌────────────────────────────────────────────────────┐
│  (🍽)  Auto 45-65°                            01:52 │
│         Washing · 42%                finish·tomorrow│
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Door closed                        1 h 24 min left │
│  ( Washing ) ( On ) ( 23:00 )                       │
└────────────────────────────────────────────────────┘
```

## ✨ Functies

- **Kopregel** — icoon in een getinte cirkel, programmanaam en status (`Washing · 42%`, `Ready`, `Delayed start`, ...)
- **Eindtijd rechts** — groot `HH:MM` met `finish` / `finish · tomorrow` als de cyclus over middernacht loopt
- **Voortgangsbalk** — `timer-bar-card`, telt mee zolang de cyclus loopt
- **Voetregel** — deurstand links, resterende tijd rechts (`1 h 24 min left`)
- **Bediening** — tik op de statuschip om te starten/stoppen, dubbeltik voor start/pauze, plus aan/uit en de 23:00 daluren-start
- **Thema-vriendelijk** — gebruikt `--primary-color`, `--secondary-text-color` en `--divider-color`, dus werkt in licht en donker

## 📋 Vereisten

### Integratie

- **Home Connect Alt** — [ekutner/home-connect-hass](https://github.com/ekutner/home-connect-hass)
  - Installeer via HACS → Integraties
  - De officiële `home_connect` integratie hoeft niet actief te zijn; deze kaart gebruikt de entiteiten van Alt

### HACS frontend-kaarten

| Kaart | Gebruikt voor |
|---|---|
| [button-card](https://github.com/custom-cards/button-card) | kopregel (icoon, programma, eindtijd) en voetregel |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | `mushroom-chips-card` |
| [stack-in-card](https://github.com/custom-cards/stack-in-card) | alle onderdelen als één kaart |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | randen/padding weghalen |
| [timer-bar-card](https://github.com/rianadon/timer-bar-card) | de voortgangsbalk |

> `bar-card` en `entity-progress-card` zijn **niet** meer nodig.

## 🚀 Installatie

### Stap 1 — Scripts

Maak twee scripts aan via **Instellingen → Automatiseringen & Scènes → Scripts → + Script toevoegen**, en kies rechtsboven **Bewerken als YAML**:

1. [`dishwasher-smart-toggle-script.yaml`](dishwasher-smart-toggle-script.yaml) → `script.dishwasher_smart_toggle`
   Start Auto 45-65° als de vaatwasser stil staat, stopt de cyclus als hij loopt.
2. [`dishwasher-smart-start-script.yaml`](dishwasher-smart-start-script.yaml) → `script.dishwasher_smart_start_23_00`
   Zet het programma klaar en plant de start om 23:00 (daluren), altijd naar boven afgerond op 30 minuten.

### Stap 2 — Kaart

1. Open je dashboard → **Dashboard bewerken** → **+ Kaart toevoegen**
2. Scroll naar beneden → **Handmatig**
3. Plak de inhoud van [`dishwasher-card.yaml`](dishwasher-card.yaml)
4. **Opslaan**

## 🔧 Entity ID's

De kaart gaat uit van de standaardnamen van Home Connect Alt. Wijkt je installatie af, pas ze aan in `dishwasher-card.yaml`:

| Entiteit | Waarvoor |
|---|---|
| `sensor.dishwasher_operation_state` | status (Run, Ready, Pause, Finished, DelayedStart) |
| `sensor.dishwasher_active_program` | actief programma |
| `select.dishwasher_programs` | geselecteerd/te starten programma |
| `sensor.dishwasher_remaining_program_time` | eindtijd als timestamp |
| `sensor.dishwasher_program_progress` | voortgang in procenten |
| `binary_sensor.dishwasher_bsh_common_status_doorstate` | deur open/dicht |
| `switch.dishwasher_power` | aan/uit |
| `button.dishwasher_start_pause` | start/pauze |
| `button.dishwasher_stop` | stop (in het toggle-script) |
| `select.dishwasher_bsh_common_option_startinrelative` | uitgestelde start (in het 23:00-script) |

## 🎛 Aanpassen

### Programmanaam

Pas `program_map` in de eerste kaart aan:

```jinja
{% set program_map = {
  'Dishcare.Dishwasher.Program.Auto2': 'Auto 45-65°',
  'Dishcare.Dishwasher.Program.Eco50': 'Eco 50°',
  ...
} %}
```

Onbekende programma's vallen terug op het laatste deel van de enum-naam.

### Kleuren en hoogte van de balk

```yaml
bar_height: 8px
bar_radius: 4px
bar_foreground: '#5E8FCC'
bar_background: var(--divider-color)
```

### Starttijd van de daluren-knop

In `dishwasher-smart-start-script.yaml`:

```jinja
{% set target = now_time.replace(hour=23, minute=0, second=0, microsecond=0) %}
```

## 🧠 Hoe het werkt

**Status en eindtijd.** De statusregel onder het programma komt uit de operation state; de eindtijd staat rechts in de kop:

| Operation state | Statusregel | Eindtijd rechts |
|---|---|---|
| `Run` | `Washing · NN%` | `HH:MM` + `finish` |
| `DelayedStart` | `Delayed start` | `HH:MM` + `finish` |
| `Finished` | Cycle complete | (leeg) |
| `Pause` | Paused | (leeg) |
| `Ready` | Ready | (leeg) |
| `ActionRequired` / `Error` | Action required / Error | (leeg) |
| anders | Off | (leeg) |

De eindtijd komt uit `RemainingProgramTime`, dat de vaatwasser als **timestamp** levert. Daarom is er geen extra template-sensor meer nodig. De voetregel rekent daar de resterende tijd uit (`1 h 24 min left`).

**Waarom sommige sensoren `unavailable` zijn.** Home Connect Alt maakt de programmasensoren (`program_progress`, `remaining_program_time`, `active_program`) alleen aan als er een programma geladen is. Staat de vaatwasser uit, dan meldt Home Assistant "no longer being provided" — dat is normaal en ze komen terug bij de volgende cyclus. Verwijder ze dus niet.

## 🐛 Probleemoplossing

**De kaart toont niets / "Custom element doesn't exist"**
Controleer of alle vijf HACS-kaarten geïnstalleerd zijn en of de resource-URL's bestaan (Instellingen → Dashboards → Bronnen).

**Er staat `BSH.Common.EnumType.OperationState...` in de kaart**
Dan gebruik je de officiële Home Connect integratie in plaats van Alt, of je entiteiten hebben andere namen. Zie de tabel hierboven.

**De balk beweegt niet**
De balk gebruikt `active_state` + `end_time`. Controleer of `sensor.dishwasher_remaining_program_time` tijdens een cyclus een datum/tijd bevat.

**Verkeerde eindtijd ten opzichte van de Bosch-app**
De kaart toont wat de vaatwasser zelf rapporteert (`RemainingProgramTime`, gemarkeerd als schatting). De Bosch-app rekent met zijn eigen duurinschatting, dus een paar minuten verschil is mogelijk.

## 📄 Licentie

Vrij te gebruiken en aan te passen voor persoonlijk gebruik.

## 🗒 Changelog

- **2026-12** — Nieuwe opzet: kopregel met programma, status en een grote eindtijd (`HH:MM` + `tomorrow`), `timer-bar-card` als voortgangsbalk, voetregel met deurstand en resterende tijd, en drie statuschips. Gebouwd op Home Connect Alt; `template.yaml` (minutes-sensor), het losse start-script en de ongerelateerde Sonoff-automatisering zijn verwijderd.
