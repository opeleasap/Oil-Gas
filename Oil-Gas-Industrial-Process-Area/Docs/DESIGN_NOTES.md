# Design Notes

This project is an engineering-style visual model of an oil and gas process area.

## Main Intent

The model is intended to show familiarity with:

- Process equipment layout
- Pipe routing
- Pipe rack organization
- Color-coded services
- Access platforms
- Pumps and vessels
- Valves, flanges, nozzles, and instruments
- Industrial CAD presentation

## Equipment List

| Tag | Description |
|---|---|
| `V-101` | Slug catcher / horizontal inlet vessel |
| `V-201` | Three-phase separator |
| `T-301` | Crude storage tank |
| `T-401` | Produced water tank |
| `P-301A` | Export pump skid |
| `P-401A` | Water transfer pump |

## Line List

| Line name | Service | Color |
|---|---|---|
| `black_crude_oil_line_8in` | Crude oil | Black |
| `yellow_gas_line_6in` | Gas | Yellow |
| `blue_produced_water_line_6in` | Produced water | Blue |
| `purple_chemical_injection_line_2in` | Chemical injection | Purple |
| `red_flare_relief_header_4in` | Flare/relief | Red |
| `black_export_pump_discharge_6in` | Export oil | Black |
| `blue_water_transfer_discharge_4in` | Water transfer | Blue |

## Important Limitations

- This is not a pressure-rated design.
- Pipe sizes are visual approximations.
- Equipment dimensions are schematic.
- Pipe stress, access clearance, process safety, and code compliance are not validated.
- Do not use this as construction documentation.

