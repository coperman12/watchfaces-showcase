# All-in Live - watch faces for Garmin and Wear OS

**All-in Live Digital** and **All-in Live Analog** are configurable watch faces for round AMOLED watches.
On **Garmin** they are written in **Monkey C** with the **Connect IQ SDK** and built for 41 models (All-in Live Digital runs on a tactix 8).
On **Wear OS** (Samsung Galaxy Watch, Pixel Watch) All-in Live Digital is written in the **Watch Face Format**, generated from Python.

> **This is a showcase.** The source code lives in private repositories, one per watch face with a folder per platform,
> because the watch faces are headed for the Connect IQ Store and Google Play. Below are the screens, what the project contains, how it is built,
> and excerpts of the real code shown as images. Happy to walk through the full code in an interview.

<p>
  <img src="images/live-face-morning.jpg" width="200" alt="All-in Live Digital, live background, morning">
  <img src="images/live-face-midday.jpg" width="200" alt="All-in Live Digital, live background, midday">
  <img src="images/live-face-evening.jpg" width="200" alt="All-in Live Digital, live background, evening">
  <img src="images/live-face-night.jpg" width="200" alt="All-in Live Digital, live background, night">
</p>

*The live background follows the time of day, the weather and the heart-rate zone. Screenshots from the Connect IQ simulator (fēnix 8 / tactix 8, 454×454).*

## What the project contains

| Project | Platform | Status |
|---|---|---|
| All-in Live Digital | Garmin | **v1.0.0**, builds for 41 round AMOLED models, submitted to the Connect IQ Store (in Garmin review) |
| All-in Live Digital | Wear OS 5+ | **v0.1.0**, runs in the Wear OS emulator |
| All-in Live Analog | Garmin | **v1.0.0**, builds for 41 round AMOLED models, submitted to the Connect IQ Store (in Garmin review) |
| All-in Live Analog | Wear OS 5+ | Next |
| Torch app | Garmin | Watch app. Flashlight test: LED color and strobe |
| Torch toggle | Garmin | Watch app + complication. Turns the LED on/off and exits; publishes a complication so a watch face can launch it |
| Probe face | Garmin | Device probe: Hebrew rendering, long press, double press, `Complications.exitTo` |
| Tools | Scripts | Build for all models, simulator and emulator screenshots, demo variants, this showcase |

## All-in Live Digital

- **Time and date** with seconds, a **second time zone** (including half- and quarter-hour offsets such as UTC+5:30), and current weather with high/low
- **Two arcs**: steps toward the daily goal (footprints) and battery (cells that drain from both ends)
- **4 layouts** and **6 data slots**, each one set to any of 15 metrics: heart rate, stress, Body Battery, steps, calories, altitude, floors, intensity minutes, Pulse Ox, respiration, temperature, notifications, battery, sunrise/sunset, distance
- **Cards with sparklines** (last hours of heart rate, stress, Body Battery, altitude, SpO2) or a goal bar
- **6 backgrounds**: none, flame, sunset, running track, sea, solid color, with 3 intensity levels. The background colors follow the color theme by default, or one of 4 palettes (warm, tactical, camping, sea)
- **Live layers on any background**: time of day shifts the colors (golden morning, red evening, blue night), and the weather is drawn on top: sun or moon, clouds, rain, snow, storm and fog. Heart-rate rings go over everything. With no background, the live layers draw the scene themselves: sunrise, bright midday, dusk and a starry night. Live layers have their own intensity
- **One "Colors" menu** on the watch (theme, background, live background) that shows only the options the chosen background uses. On the phone the same settings are grouped
- **5 color themes** and **8 languages**: English, Hebrew, Spanish, French, German, Italian, Portuguese, Russian, or follow the watch language
- **Settings in two places**: the Garmin Connect phone app and an on-watch menu, both writing the same properties
- **Long press** on the face opens a chosen complication, meaning any app or system feature that publishes one

### Layouts

<p>
  <img src="images/layout-v2.jpg" width="180" alt="Layout V2: arcs, cards and two rows">
  <img src="images/layout-a.jpg" width="180" alt="Layout A: six equal slots">
  <img src="images/layout-b.jpg" width="180" alt="Layout B: big cards and one row">
  <img src="images/layout-c.jpg" width="180" alt="Layout C: arcs and two big values">
</p>

V2 (arcs + cards + rows) · A (six equal slots) · B (big cards + row) · C (arcs + two big values)

### Background styles

<p>
  <img src="images/bg-flame.jpg" width="150" alt="Flame">
  <img src="images/bg-sunset.jpg" width="150" alt="Sunset">
  <img src="images/bg-track.jpg" width="150" alt="Running track">
  <img src="images/bg-hr-rings.jpg" width="150" alt="Heart-rate rings">
  <img src="images/bg-sea.jpg" width="150" alt="Sea and summer">
  <img src="images/bg-flame-tactical.jpg" width="150" alt="Flame, tactical palette">
</p>

Flame · Sunset · Running track · Heart-rate rings (live layer) · Sea · Flame with the tactical palette

### Live background, without the data on top

<p>
  <img src="images/live-tod-morning.jpg" width="150" alt="Morning sky">
  <img src="images/live-tod-evening.jpg" width="150" alt="Evening sky">
  <img src="images/live-wx-rain.jpg" width="150" alt="Rain over the midday sky">
  <img src="images/live-hr-z3.jpg" width="150" alt="Heart-rate zone 3">
  <img src="images/live-hr-z5.jpg" width="150" alt="Heart-rate zone 5">
</p>

Morning · Evening · Rain · Heart-rate zone 3 · Zone 5. Each zone adds a ring and shifts the color from blue to red.

### On-watch settings

<p>
  <img src="images/menu-background.jpg" width="180" alt="Background settings menu on the watch">
  <img src="images/menu-slot-metric.jpg" width="180" alt="Choosing the metric for a data slot">
</p>

Background submenu · Choosing the metric for a slot

## All-in Live Analog

<p>
  <img src="images/analog-skeleton.jpg" width="200" alt="All-in Live Analog with skeleton hands">
  <img src="images/analog-live-day.jpg" width="200" alt="All-in Live Analog, live background, day">
  <img src="images/analog-live-night.jpg" width="200" alt="All-in Live Analog, live background, night">
</p>

The analog version of All-in Live Digital. It keeps the same data, layouts, steps and battery arcs, backgrounds, live layers,
languages and settings, and shows the time with hands over the data.

- **8 hand styles**: skeleton (the data stays readable through it), solid, needle, dauphine, sport, ceiling fan, propeller and jet turbine
- **The fan, propeller and jet styles** each have their own second hand: a small airplane flies around the dial on the propeller style, and the turbine in the middle of the jet style turns with the seconds. Their colors change as a set: original, black and gold, ocean, tactical, racing red
- **Hand colors** for the first five styles: a color for the hands, a separate one for the second hand, and an optional thin frame around the hands
- **Sleep mode**: every style turns into a thin outline with no second hand, to save the AMOLED screen and the battery

<p>
  <img src="images/analog-solid.jpg" width="150" alt="Solid hands">
  <img src="images/analog-needle.jpg" width="150" alt="Needle hands">
  <img src="images/analog-dauphine.jpg" width="150" alt="Dauphine hands">
  <img src="images/analog-sport.jpg" width="150" alt="Sport hands">
  <img src="images/analog-orange.jpg" width="150" alt="Orange hands">
  <img src="images/analog-blue.jpg" width="150" alt="Blue dauphine hands">
</p>

Solid · Needle · Dauphine · Sport · Orange hands · Blue hands

<p>
  <img src="images/analog-fan.jpg" width="180" alt="Ceiling fan hands">
  <img src="images/analog-propeller.jpg" width="180" alt="Propeller hands with an airplane second hand">
  <img src="images/analog-jet.jpg" width="180" alt="Jet turbine hands">
  <img src="images/analog-jet-gold.jpg" width="180" alt="Jet turbine hands, black and gold set">
</p>

Ceiling fan · Propeller · Jet turbine · Jet turbine in black and gold

## All-in Live Digital on Wear OS

<p>
  <img src="images/wearos-live-night.png" width="260" alt="All-in Live Digital on Wear OS, live sky at night">
  <img src="images/wearos-track.png" width="260" alt="All-in Live Digital on Wear OS, running track background">
</p>

*Screenshots from the Wear OS emulator (large round, 454×454).*

- **Watch Face Format.** Google Play takes new watch faces only in this format: XML with no app code. The face has no `onUpdate` to draw in, so every live behavior becomes an expression the system evaluates: the time of day is a condition on the hour, the steps arc is a transform on its end angle, and each battery cell fades by its distance from the middle
- **One drawing, two platforms.** A Python script writes the XML from the same drawing as the Garmin backgrounds: the same colors, gradients and glows, and the same pseudo-random sequence, so the stars, rain and snow land in the same places
- **On the watch:** six backgrounds, live weather, heart-rate zone rings, steps arc, battery cells, a second time zone, an accent color and three complication slots for any data the watch offers. Settings in English and Hebrew. Ambient mode keeps only the time, the date and the second time zone

## How it works on Garmin

```mermaid
flowchart LR
    T["onUpdate<br/>every second when awake,<br/>every minute asleep"] --> M{"new minute?"}
    M -- yes --> S["refreshSlow:<br/>sensor history, weather,<br/>sunrise/sunset, only for the<br/>metrics on screen"]
    M -- no --> B
    S --> B{"background key changed?<br/>style, palette, time of day,<br/>HR zone, weather"}
    B -- yes --> R["render the background<br/>into a BufferedBitmap"]
    B -- no --> D
    R --> D["draw bitmap, arcs,<br/>time, data slots"]
```

- **Memory.** A watch face gets about 124 KB. Background images would not fit, so every background is drawn in code, rendered once into a `BufferedBitmap` (graphics pool, not the app heap) and redrawn only when its inputs change. The face uses about 55 KB.
- **Battery and AMOLED.** Slow data is cached once a minute, and only the metrics that are on screen are loaded. In sleep mode the background is black.
- **No GPS permission.** Time of day comes from sunrise and sunset at the weather forecast's location. Heart-rate zones come from the user profile.
- **41 devices from one codebase.** APIs that differ between models are checked at runtime with `has`, and fonts are picked by measuring what fits each screen.
- **Hebrew (RTL).** Digits and Hebrew words are drawn as separate strings, because a mixed string can come out in the wrong order.
- **Testing.** Scripts build every model, run the simulator and capture only its window. Each demo variant gets its own app id, because the simulator keeps settings per app id, and states like a heart-rate zone or the weather can be fixed per variant to screenshot each one.

## Trial, purchase and gift codes

The store build has a 3-day trial and a one-time purchase through KiezelPay. The personal build is compiled without
any of it: Monkey C annotations and a separate build file keep the payment library, and the extra permissions it needs,
out of that version. A gift code unlocks one specific watch: it is derived from a hash of the watch ID and a secret
that stays outside the repository.

## Code samples

Excerpts from the private repositories, generated from the current code.

The background is drawn once into a `BufferedBitmap` and redrawn only when its inputs change. Every other second just copies the bitmap.

<img src="images/code-background-cache.png" alt="The background is drawn once into a BufferedBitmap and redrawn only when its inputs change. Every other second just copies the bitmap.">

No image assets: gradients and glows are drawn in code, which keeps the face at about 55 KB of its 124 KB budget.

<img src="images/code-procedural-drawing.png" alt="No image assets: gradients and glows are drawn in code, which keeps the face at about 55 KB of its 124 KB budget.">

Time of day from today's sunrise and sunset at the forecast location, so the face needs no GPS permission.

<img src="images/code-time-of-day.png" alt="Time of day from today&#x27;s sunrise and sunset at the forecast location, so the face needs no GPS permission.">

The heart-rate zone comes from the user's own zones, read once and cached.

<img src="images/code-heart-rate-zone.png" alt="The heart-rate zone comes from the user&#x27;s own zones, read once and cached.">

Slow data is refreshed once a minute, and only for the metrics that are on screen.

<img src="images/code-slow-data.png" alt="Slow data is refreshed once a minute, and only for the metrics that are on screen.">

On-watch settings with `Menu2`. They write the same properties as the phone app, so both stay in sync.

<img src="images/code-watch-menu.png" alt="On-watch settings with Menu2. They write the same properties as the phone app, so both stay in sync.">

One command builds the face for all 41 supported Garmin models.

<img src="images/code-build-all.png" alt="One command builds the face for all 41 supported Garmin models.">

Wear OS faces are XML with no code, so a Python script writes the XML from the Garmin drawing. The time of day becomes a condition on the hour, and the Garmin pseudo-random sequence is replayed, so the stars land in the same places on both platforms.

<img src="images/code-wearos-port.png" alt="Wear OS faces are XML with no code, so a Python script writes the XML from the Garmin drawing. The time of day becomes a condition on the hour, and the Garmin pseudo-random sequence is replayed, so the stars land in the same places on both platforms.">

## Project structure

<img src="images/structure.png" alt="Project structure of the private repositories">

## Roadmap

- Flashlight from the watch face (a long press launches the torch toggle), and a tactical theme
- MIP (non-AMOLED) displays
- Public release in the Connect IQ Store: v1.0.0 of both faces is submitted and in Garmin review
- Wear OS: All-in Live Analog, then Google Play
- Amazfit (Zepp OS)

## Author

**Roy Cuperman**, full stack developer (C# / .NET) and team lead.
[LinkedIn](https://www.linkedin.com/in/roy-cuperman) · [roylp.copermans.tech](https://roylp.copermans.tech)

Screenshots and code excerpts © Roy Cuperman. All rights reserved.
