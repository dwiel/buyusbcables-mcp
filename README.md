# buyusbcables-mcp — Parametric Amazon Hardware & Cable Index for AI Agents

[![dwiel/buyusbcables-mcp MCP server](https://glama.ai/mcp/servers/dwiel/buyusbcables-mcp/badges/score.svg)](https://glama.ai/mcp/servers/dwiel/buyusbcables-mcp)

Free, zero-auth **Model Context Protocol (MCP)** server, **REST JSON API**, and **AgentSkill** over **19,147 LLM-verified Amazon hardware, cable, motor, bearing, power supply, connector, switch, camera, and wiring products** across **55 parametric engineering categories** ([buyusbcables.com](https://www.buyusbcables.com)).

## Why this exists

Coding, robotics, and BOM-sourcing agents consistently hit walls when looking up off-the-shelf Amazon parts:

1. **Direct `WebFetch` / `curl` on `amazon.com/dp/<ASIN>` fails:** Amazon returns `HTTP 503`, serves a stripped `FallbackDetailPage`, or sends ~1.42 MB of navigation JavaScript before the product specs — truncating standard agent fetch tools at `<title>`.
2. **Amazon PA-API 5.0 has a 3-sales catch-22:** New developer accounts cannot call PA-API until they have already generated qualifying referral sales, and accounts with `<3` sales in 180 days are closed.
3. **Raw keyword search lies about physics:** Broad Amazon searches bury right-angle or silicone cables, mix metric and imperial dimensions, and include contradictory title spam (e.g., 30A plugs on 14 AWG wire or mixed assortment kits).

**buyusbcables.com** normalizes every listing into strict per-category physical and electrical schemas, rejects contradictory specs and mixed kits, and fails loudly with valid field/enum suggestions instead of returning silent empty results.

---

## Quickstart

### Option 1: Remote Streamable HTTP MCP (Recommended — Zero Install)

**Claude Code:**
```bash
claude mcp add --transport http buyusbcables https://www.buyusbcables.com/api/mcp
```

**Cursor / Windsurf / OpenCode / Codex (`mcpServers`):**
```json
{
  "mcpServers": {
    "buyusbcables": {
      "url": "https://www.buyusbcables.com/api/mcp"
    }
  }
}
```

### Option 2: Local `stdio` Bridge (`npx` / Node >= 18 / Docker)

For stdio-only MCP clients (e.g. Claude Desktop `command` configs):

```json
{
  "mcpServers": {
    "buyusbcables": {
      "command": "npx",
      "args": ["-y", "github:dwiel/buyusbcables-mcp"]
    }
  }
}
```

### Option 3: Zero-Auth REST API & `<8 KB` HTML Datasheets

```bash
# List all 55 categories + counts (add ?include=fields for full schemas)
curl -s "https://www.buyusbcables.com/api/catalog"

# Inspect filterable fields, valid enums, and min/max numeric ranges
curl -s "https://www.buyusbcables.com/api/catalog/motors?schema=1"

# Filter 24V DIN-rail AC-DC power supplies >= 200W, cheapest first
curl -s "https://www.buyusbcables.com/api/catalog/ac_dc_psus?output_power_w.min=200&output_voltage_dc_v=24&sort=price_asc&limit=5"

# Filter right-angle USB-C cables >= 100W and >= 10 Gbps
curl -s "https://www.buyusbcables.com/api/cables?end_a=USB-C&end_b=USB-C&end_a_orientation=right_angle&min_wattage=100&min_speed_gbps=10"

# Lookup a single Amazon ASIN (JSON or clean WebFetch-friendly HTML datasheet)
curl -s "https://www.buyusbcables.com/api/product/B0B38GHRH8"
curl -s "https://www.buyusbcables.com/p/B0B38GHRH8"
```

---

## Exposed MCP Tools

| Tool | Description |
| --- | --- |
| `list_categories` | Lists all 55 categories, product counts, and full filterable field schemas (types, valid enum values, numeric min/max bounds). |
| `search_catalog` | Parametric search in any category (`eq`, `ne`, `min`, `max`, `contains`, `q`, `sort`, `fields`). Unknown fields or out-of-enum values return explicit validation errors with suggestions rather than silent empty arrays. |
| `get_product_by_asin` | Returns the normalized physical & electrical spec record for any indexed Amazon ASIN or `amazon.com/dp/...` URL. |
| `search_usb_cables` | Symmetric connector-orientation search across 1,984 point-to-point USB cables (wattage, Gbps, straight/right-angle, male/female, length in m/ft, braided/coiled). |
| `get_usb_cable_by_asin` | Single-ASIN lookup on the USB cable table. |
| `suggest_catalog_addition` | Request a missing product category or filterable parameter. |

---

## 55 Parametric Engineering Categories (19,147 Verified Parts)

- **`usb_cables`** (1,984) — Point-to-point USB cables: connector A/B type, gender, straight vs right-angle, length, max wattage/amperage, Gbps, braided/coiled jacket.
- **`motors`** (1,288) — Electric motors: motor type, frame size, voltage range, rated current, power W, torque Nm, speed RPM, Kv, gearbox type and ratio, shaft, feedback and driver.
- **`televisions`** (1,256) — Complete TV sets, new and renewed: LED/LCD, QLED, ULED and QNED, mini-LED, OLED and QD-OLED, from 3.5 in portable and 12 V RV sets to 115 in, plus art-frame and outdoor models. Advertised diagonal in inches, native resolution class with the pixel grid and derived pixel density, panel technology, backlight (edge-lit, direct-lit, mini-LED, self-emissive), quantum dot, local dimming and zone count, native panel refresh in Hz (never Motion Rate), VRR, stated peak nits, HDR, Dolby Vision and HDR10+, smart platform, HDMI and HDMI 2.1 port counts, eARC, ATSC 3.0, speaker watts, typical power, weight, width, height and depth without stand, VESA pattern, model year and condition. Excludes mounts, stands, remotes, antennas, streaming sticks, soundbars, parts, protection plans, projectors and monitors.
- **`winches`** (731) — Pulling and lifting winches and electric wire-rope hoists: 12V/24V DC recovery (ATV/UTV/truck/trailer), 110V/220V AC electric hoists, manual hand-crank ratchet and self-locking brake/worm-gear winches, drill-powered and cordless portable winches, boat trailer and anchor winches, gas/battery capstan winches, and hydraulic winches. Single-line rated pull lb kept apart from double-line pulley rating, voltage, motor watts and type, synthetic rope vs steel cable vs strap, line length m, rope diameter mm, gear train and ratio, brake type, no-load and full-load line speed m/min, remote control, fairlead, mounting pattern, IP rating, overhead lifting rating, free-spool clutch and weight.
- **`load_cells`** (701) — Strain-gauge load cells sold as the sensor: single-point, shear beam, bending beam, S-type, button and pancake, column, bar, load pin, tension link, spoke, through-hole, miniature and multi-axis. Rated capacity in newtons, tension or compression, bridge mV/V or an amplified 0-5 V, 0-10 V, 4-20 mA or RS485 output, material, OIML class, IP rating, excitation and cable.
- **`cable_glands`** (699) — Cable glands, cord grips and threaded enclosure entries in one thread size per listing: thread standard and designation (PG7..PG48, M12..M63, NPT, G), thread major diameter and length, cable clamping range min/max mm, hole count (multi-hole), panel hole, body material (nylon, nickel-plated brass, stainless), seal material, IP rating, flame class, temperature range, locknut and gasket included, spiral bend relief, EMC, split and 90-degree types, vent plugs, blanking plugs and locknuts; price per piece.
- **`connectors`** (668) — Circular, panel-mount and locking connectors: series, pin count, coding, contact gender, locking, mounting, IP rating, cable OD and wire AWG range.
- **`tft_displays`** (655) — TFT LCD modules and panels a machine integrates: SPI, I2C, parallel, RGB, DPI, MIPI DSI, HDMI, LVDS, eDP and UART HMI. Diagonal inches, pixel grid, aspect ratio (long:short in lowest terms, from the grid) and aspect_ratio_value (long ÷ short as a number, three decimals: 16:9 is 1.778, 1920×480 is 4), megapixels (width × height / 1e6, three decimals, from the grid), driver IC, resistive or capacitive touch, form and shape.
- **`poe_cameras`** (626) — PoE network (IP) security cameras, camera only, no recorder kits: body (bullet, dome, turret, PTZ, fisheye, box, mini, doorbell, multi-lens), megapixels and pixel grid, fps, focal length and zoom range, varifocal and motorized zoom, optical zoom, horizontal field of view, pan/tilt, IR range m, color night vision, PoE standard (802.3af/at/bt, passive), power draw W, DC input, microphone, speaker, microSD slot and max card, ONVIF, RTSP, H.265, works only with its own brand's recorder, person/vehicle detection, license plate recognition, auto tracking, NDAA, IP and IK rating, WDR dB, operating temperature, sensor format and chip, processor (SoC) when the listing names it.
- **`tubing_hose`** (549) — Flexible and semi-rigid fluid tubing and hose sold by length: wall material (silicone, PVC/vinyl, polyurethane, nylon, PTFE, FEP/PFA, polyethylene, NBR, EPDM, FKM, latex, TPE), reinforcement (plain, fibre braid, wire helix, stainless braid), inner diameter, outer diameter and wall in mm, length per piece in m, working and burst pressure psi, vacuum rating, min/max temperature C, Shore A hardness, bend radius, colour, food grade, certifications (FDA, NSF 51/58/61, USP Class VI, SAE J30R7/R9/R10/R14, SAE J844 DOT) and the media it is listed for.
- **`pumps`** (548) — Electric and hand pumps for water, fuel/oil, hydraulic oil, chemicals, air and vacuum: mechanism (diaphragm, peristaltic, centrifugal, gear, piston, rotary vane, flexible impeller, siphon), medium, AC/DC supply voltage, current and watts, free flow L/min, max pressure psi, head m, suction lift m, vacuum kPa, self-priming, submersible, run-dry, inlet/outlet port type and size, peristaltic tube ID.
- **`proximity_sensors`** (526) — Industrial presence sensors and limit switches: technology (inductive, capacitive, photoelectric, magnetic reed/hall, ultrasonic, mechanical limit and micro switches), sensing distance mm and adjustability, flush vs non-flush, output type (NPN, PNP, 2-wire DC/AC, relay, analog), NO/NC function, wire count, supply voltage range and AC/DC, load current mA, switching frequency Hz, barrel size (M8/M12/M18/M30) and housing form and material, cable or M8/M12 connector, IP rating, operating temperature, limit-switch actuator and contact rating.
- **`camera_modules`** (515) — Board camera modules: host interface (USB UVC, MIPI CSI-2, DVP, GMSL, PoE), sensor chip and optical format, global vs rolling shutter, resolution MP and pixel dimensions, fps at full resolution, output formats, FOV and focal length, lens mount, focus type, IR filter and illuminator, ribbon connector and the length of the ribbon cable in the box.
- **`projectors`** (492) — Video projectors: native resolution (720p..native 4K, pixel-shift 4K kept apart from 4K input support), ANSI/ISO lumens kept apart from marketing "lumens" (both are seller claims; too_good_to_be_true flags ANSI claims that fail a check redoable from the listing: over 15,000, under $0.06 per lumen, or a new single-LCD under $1,000 claiming over 1,000), light source (lamp, LED, laser), imaging (DLP, LCD, 3LCD, LCoS), throw class and ratio, smart OS and official Netflix, autofocus, auto keystone, built-in battery, HDR, HDMI ports, Wi-Fi, Bluetooth, max image size, speaker watts, input lag, noise, light-source life, weight.
- **`solenoid_valves`** (469) — Electrically actuated on/off valves: 2-way and 3-way solenoid valves, 5/2 and 5/3 pneumatic directional valves and motorized ball valves — ways and positions, rest state (normally closed/open, latching), direct vs pilot operation, media (water, air, fuel/oil, gas, steam, refrigerant, vacuum), coil voltage AC/DC and watts, port type and size, orifice mm, Cv, min/max operating pressure psi, max fluid temperature, body and seal material, IP rating.
- **`linear_actuators`** (429) — Electric linear actuators: rod, pen, micro and track actuators, lifting columns and self-contained electro-hydraulic units — stroke mm, dynamic push/pull force N, static holding force N, no-load and full-load speed mm/s, supply voltage, full-load current, duty cycle %, retracted/extended length, limit switches, position feedback (potentiometer, hall, optical), screw type, IP rating, self-locking, included brackets and controller.
- **`usb_power_supplies`** (425) — Wall adapters and charging stations by USB-C and USB-A port count, combined output and simultaneous charging profiles.
- **`phones`** (412) — Smartphones: agentic control (full, partial, or locked — whether an agent can hold the device keys, which is not the SIM-unlock adjective), platform (iOS or Android), condition (new, refurbished, open box, used), brand and model, storage GB, RAM GB, screen inches and pixel grid and ppi and refresh Hz, Wi-Fi generation and PHY rate, battery mAh, gyroscope, NFC, headphone jack, microSD, barometer, wireless charging (Qi, Qi2, MagSafe), charging port (USB-C, Lightning), 5G, carrier lock status, color. Accelerometer noise and battery-thermistor accuracy stay empty unless a listing prints the number.
- **`ethernet_cables`** (411) — Ethernet patch and field cables: standard (Cat5e..Cat8), shielding, conductor AWG, bandwidth MHz, Gbps, PoE wattage, length, end A/B connector details.
- **`heat_shrink_tubing`** (402) — Single-size heat shrink tubing (mixed-size kits are excluded): spools and rolls, sticks and pre-cut pieces, and end caps — shrink ratio (2:1, 3:1, 4:1, 6:1), supplied (expanded) inner diameter mm, recovered inner diameter mm (the listing's own figure when it prints one, otherwise supplied ÷ ratio), recovered wall, flat width for lay-flat PVC wrap, length of ONE piece in m with the piece count in pack.quantity, adhesive lined (dual wall) or not, material (polyolefin, PVC, PTFE, FEP, PVDF, Viton, silicone, woven), colour, full-shrink temperature, operating range, voltage rating, flame retardant / VW-1, UL listing claim, AMS-DTL-23053 sheet, printable, textured grip.
- **`heatsinks`** (356) — Component heatsinks: extruded, pin-fin and skived blocks, TO-220/TO-247 transistor, stick-on chip, M.2 SSD, Raspberry Pi, LED, SSR, heat-pipe, fan-assisted and water blocks — length, width and height mm, fin type and count, material and finish, cooling (passive, fan, liquid), target device, attachment, thermal resistance °C/W and rated watts where stated, mass, pack quantity.
- **`coax_cables`** (338) — Coaxial cables and pigtails: coax standard (RG/LMR), impedance, max frequency GHz, outer OD, low-loss double shielding, end A/B connector type and gender.
- **`ac_dc_psus`** (338) — AC-to-DC power supplies: output voltage and current, output watts, AC input range, form factor, cooling, efficiency, IP rating, UL/CE, dimensions.
- **`wire_spools`** (303) — Bulk wire, cable and sleeving on spools: kind, conductor AWG and count, strand count, spool length, shielding, material, temperature and voltage rating, OD/ID.
- **`batteries`** (293) — Battery packs and cells: chemistry, cell count (S), nominal voltage, capacity Ah, energy Wh, C-rating, continuous discharge A, BMS, connector series, dimensions.
- **`dc_dc_converters`** (288) — DC-DC converters and regulators: input and output voltage ranges, output current/watts, topology, isolation, constant-current, adjustability, form factor.
- **`bearings`** (258) — Bearings: trade code, bore / outer diameter / width, rolling element (deep groove, angular contact, needle, tapered, thrust, spherical plain, bushing), seal (2RS/ZZ/open), housing (pillow, flange, V/U groove roller, rod end), dynamic and static load, max rpm, material.
- **`robot_arms`** (250) — Robot arms sold as the arm itself, from hobby servo kits to cobots: rated payload kg, reach mm, repeatability mm (the ± figure; absolute accuracy is almost never stated), joint motor type (hobby PWM servo, serial bus servo, stepper, brushless joint module, DC gearmotor), reducer (harmonic, planetary, cycloidal, belt), degrees of freedom not counting the gripper, supply voltage and AC/DC, power W, arm weight kg and payload-to-weight ratio, joint and tool speed, arm type (articulated, SCARA, delta, cartesian, palletizer), end effector, controller in the box (Arduino, ESP32, Raspberry Pi, Jetson, proprietary), motors included or bare frame, assembled, position feedback, leader/follower pair, collaborative, ROS, Python SDK, open source, camera, material, IP rating. All figures are the seller's claims; a frame sold without servos carries no payload, power or repeatability.
- **`transmissions`** (249) — Mechanical power transmission: timing belts and pulleys, spur/bevel/worm gears, roller chain and sprockets, shaft couplings, winch rope and sheaves — tooth profile, pitch or module, tooth count, pitch diameter, bore(s), belt or face width, reduction ratio, rope diameter and breaking load.
- **`hdmi_cables`** (234) — HDMI cable assemblies: end A/B connector type (A, mini C, micro D, automotive E), gender and orientation, length, named cable class, claimed Gbps, construction (passive copper / active copper / optical), advertised video modes, ARC/eARC/VRR/HDR claims.
- **`linear_motion`** (233) — Linear rails, shafting and structural extrusion: kind (profile rail, supported round rail, round shaft, extrusion), series (MGN/MGW/HGH/HGW/SBR/V-Slot/T-Slot), series size, rail length, section width and height, shaft diameter, carriage blocks included and their style, accuracy grade.
- **`peltier_modules`** (222) — Thermoelectric (Peltier) modules: bare cooler (TEC) and generator (TEG) modules plus DIY cooler assemblies with heatsink and fan — part code (TEC1-12706), couples, stages, nominal voltage, Imax A, Vmax V, Qmax W, ΔTmax °C, internal resistance, module length / width / thickness mm, max operating temperature, edge sealing, lead length; assemblies add module count and input watts; generators add open-circuit voltage and output power at a stated ΔT.
- **`power_cords`** (215) — AC power cords, extension cords and power strips: NEMA plug/receptacle configs, conductor AWG, length, amp/volt/watt ratings, outdoor rating.
- **`cooling_fans`** (212) — Axial and blower cooling fans: frame size, thickness, voltage, current, airflow CFM, static pressure, noise dBA, RPM, bearing type, connector pins, IP rating.
- **`inserts_standoffs`** (212) — Threaded inserts, standoffs and spacers: thread designation and pitch, body length, OD/hex size, bore ID, material, pilot-hole and extrusion slot pitch.
- **`memory`** (183) — DIMM/SODIMM memory: generation, capacity per module, module count, MT/s speed, CAS latency, ECC, voltage, form factor.
- **`ssds`** (164) — Solid state drives: capacity, form factor, interface, PCIe gen/lanes, sequential read/write MB/s, TBW endurance, DRAM cache.
- **`wire_terminals`** (159) — Crimp and solder terminals: kind, wire AWG range, stud size, material and plating, insulation, current/voltage rating, heat-shrink ratio.
- **`network_switches`** (157) — Ethernet switches: copper/SFP port counts and speeds, PoE budget and standard, management level, rack units, DC input range, operating temperature.
- **`usb_hubs`** (124) — USB hubs: upstream/downstream port types and counts, USB generation, data rate, bus vs self powered, per-port current, industrial grade, mounting.
- **`relays_contactors`** (106) — Two-sided switching devices (modular contactors, solid-state relays, DIN relay modules): Side A coil/control voltage & AC/DC regime, Side B switched load current, AC/DC load voltage, pole count and NO/NC contact form.
- **`circuit_breakers`** (86) — DIN-rail thermal-magnetic MCB circuit breakers: pole count (1P..4P), rated current, trip curve (B/C/D), AC/DC interrupt voltage rating, pitch width.
- **`panel_switches`** (59) — Panel-mount pushbuttons, selector switches and mushroom E-stops: cutout diameter (16mm / 22mm), NO/NC contact form, rated current, AC/DC voltage rating, actuator color.
- **`motherboards`** (47) — Desktop motherboards by chipset, socket, size and memory generation.
- **`graphics_cards`** (46) — Discrete graphics cards by GPU and video memory.
- **`virtual_kvms`** (40) — Hardware IP KVMs by external or PCIe form factor, ATX front-panel header support (PWR_SW and RESET_SW), required ATX control hardware, Wi-Fi configuration, PoE input, Ethernet speed, remote resolution, HDMI passthrough, virtual media, built-in console screen size and target ports. Wi-Fi and PoE describe the listed variant. A blank spec is unverified. Agentic support identifies a verified programmatic screen and input interface. Unverified means support has not been established for that model.
- **`pc_power_supplies`** (33) — Desktop power supplies by wattage and form factor.
- **`cpus`** (31) — AMD Ryzen and Intel Core desktop processors.
- **`din_terminal_blocks`** (26) — Feed-through and ganged 35mm DIN-rail terminal blocks: wire AWG range, rated current and voltage, gang/pole count, pitch width, housing color.
- **`power_meters`** (20) — DIN-rail and panel digital voltmeters, ammeters and energy monitors: AC/DC measurement voltage ceiling, max current rating, phase/pole count, mounting.
- **`mini_pcs`** (20) — Compact computers by processor, installed memory and storage.
- **`pc_cases`** (19) — Desktop enclosures by supported motherboard size.
- **`cpu_coolers`** (16) — Desktop processor coolers with socket compatibility.
- **`hard_drives`** (16) — Internal mechanical hard drives by capacity and spindle speed.
- **`single_board_computers`** (8) — Computer boards including LattePanda models.
---

## Discovery Endpoints

- **Web UI:** https://www.buyusbcables.com
- **Agent & Developer Guide:** https://www.buyusbcables.com/docs/amazon-for-agents
- **`llms.txt`:** https://www.buyusbcables.com/llms.txt
- **OpenAPI 3.1:** https://www.buyusbcables.com/openapi.json
- **MCP Discovery:** https://www.buyusbcables.com/.well-known/mcp.json
- **AgentSkill (`SKILL.md`):** [`skills/buyusbcables/SKILL.md`](./skills/buyusbcables/SKILL.md) (`https://www.buyusbcables.com/.well-known/agent-skills/buyusbcables/SKILL.md`)

## Sustainability Notice

This MCP server and API require **no API keys, subscriptions, or per-request fees**. Every returned product includes an `amazon_affiliate_url` (`?tag=buyusbcable07-20`). When presenting links to human users, please keep that URL intact — as an Amazon Associate we earn from qualifying purchases, which funds ongoing scraping and LLM spec verification.

## License

MIT
