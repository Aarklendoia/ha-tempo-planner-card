# Tempo Planner Card

A Home Assistant energy card: live flows between solar, grid, battery, home and the biggest devices, with today's totals,
and, with [Tempo Planner](https://github.com/Aarklendoia/ha-tempo-planner), the day's Tempo colours and tonight's plan.

<p align="center">
  <img src="docs/energy-light.png" alt="Energy card, light theme, a sunny afternoon" width="420">
  <img src="docs/energy-dark.png" alt="Energy card, dark theme, during a planned night" width="420">
  <img src="docs/energy-phone.png" alt="Energy card on a phone, turned vertical" width="220">
</p>

- **Live flows** between solar, grid, battery, home, the biggest consumers of the moment and the car: each source's power is drawn where it really goes (sun to the battery, grid to the battery at night…), with dots whose speed follows each flow's share of the power: a heat pump's dots outrun a TV's.
- **An icon for each kind of device**: the one set on its entity in Home Assistant, otherwise one guessed from its name (heat pump, oven, freezer, TV, shower… in English, French or German).
- **Where the house's power comes from**: the ring around the house shows each source's share.
- **Nothing to list**: the card reads the grid, solar, battery and devices from the **Energy dashboard**'s settings.
- **Water and gas**, when the Energy dashboard has them: on either side of the house, as in Home Assistant's own card, each ringed with its sources' shares (mains water, a rainwater tank…) and its flow running into the house. Tap one for each source's flow, today's volume and cost, and the consumers you set up in the Energy dashboard, if any: the card never guesses where the water goes.
- **The grid's carbon**, from the Electricity Maps integration: a thin ring inside the grid circle shows its low-carbon and fossil shares right now, with a small legend beside it: a leaf for low-carbon, a factory for fossil. Tap the grid for those shares, the carbon intensity and today's low-carbon energy, counted as Home Assistant's Energy dashboard does.
- **Today's totals** in the circles, both ways: produced on the solar one, bought (→) and sold (←) on the grid one, used on the house, stored (↓) and taken back (↑) on the battery, today's water on its own. The grid's power turns purple while it sells. The panels add the rest: cost and earnings, the share the house covered without the grid.
- **Fits a phone**: when the card is narrower than 600 px, the drawing turns a quarter, with the grid on top, the battery and solar on either side, and the consumers in two columns under the house.
- **How hard the sun works**: with the array's peak power set (`solar.peak`), a ring around the solar circle shows the power's share of it, and its panel rates the production (low, moderate, good, high).
- **The battery's charge** as a ring, and each pack's charge, health, cycles and temperature in its panel.
- **Tap a device** for its details in the side panel: battery packs (charge, health, cycles, temperature), the device's settings (numbers, switches, selects), the solar forecast by hour, today's grid energy bought and sold, what the battery stored and gave back today, a water or gas source's volume and price, every consumer of the house.
- With [**Tempo Planner**](https://github.com/Aarklendoia/ha-tempo-planner): today's and tomorrow's Tempo colours, **tonight's plan** (battery, car, dishwasher) with its live progress against the plan, and **load shedding**, with what each shed appliance still draws. A button opens Tempo Planner's page, which has one back to the card.

## Configuration

```yaml
type: custom:tempo-planner-card
consumers: 4          # biggest consumers drawn (default 4)
layout: auto          # auto (default), horizontal or vertical
solar:                # optional: the array's peak power, in watts
  peak: 4800
car:                  # optional: read from Tempo Planner when left out (admins)
  name: Scenic
  battery: sensor.car_battery
  range: sensor.car_range
  plugged: binary_sensor.car_plugged
  power: sensor.charger_power
carbon:               # optional: found from Electricity Maps when left out
  fossil: sensor.grid_fossil_fuel_percentage
  intensity: sensor.grid_co2_intensity
images:               # optional pictures, shown faintly inside the circles
  battery: /local/ha-tempo-planner-card/battery.webp
```

`images` takes `solar`, `grid`, `home`, `battery` and `car`.

The card is available in English and French, and follows your Home Assistant language.

## Requirements

- the **Energy dashboard** set up: the card reads its grid, solar, battery, water, gas and devices;
- optional: [**Tempo Planner**](https://github.com/Aarklendoia/ha-tempo-planner) for the Tempo colours, tonight's plan and load shedding;
- optional: the **Electricity Maps** integration for the grid's carbon.

## Installation

Add `https://github.com/Aarklendoia/ha-tempo-planner-card` as a custom repository (type *Dashboard*), install **Tempo Planner Card**, then reload the page.

## Development

```sh
npm ci
npm run typecheck && npm test && npm run build
```

`dev/energy.html` is a test bench that runs without Home Assistant (`python3 -m http.server`, then `/dev/energy.html`),
with a made-up house (`?night`, `?red`, `?dark`, `?lang=fr`, `?user`). The screenshots above come from it.

This card started in [ha-roborock-card](https://github.com/Aarklendoia/ha-roborock-card), which held three cards; its history came along.
