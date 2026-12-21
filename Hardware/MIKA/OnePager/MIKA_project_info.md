# MIKA — Project Info

## Basics
- **Project name (as shown on site):** MIKA — Main Informatics & Kontrol Apparatus
- **What MIKA stands for:** **M**ain **I**nformatics & **K**ontrol **A**pparatus
- **One-line hook:** The solar car's brain for the dashboard, telemetry, camera and cellular link.
- **Team / org:** Longhorn Racing Solar (LHR Solar), VCAT system
- **Your role/title:** Vehicle Controls & Telemetry Lead; lead designer of MIKA
- **Date range:** Jul 2026 – present *(CDR passed Nov 15, 2026)*
- **Status:** In design: schematic complete, Rev A in layout review / high-speed routing
- **Solo or team project:** Solo. I designed MIKA end to end; the team reviews it at design reviews.

## What & Why
- **What problem does the board solve?**
  MIKA drives the driver's dashboard display. It also bridges the car's two CAN FD buses (CarCAN and TelemCAN) to the dashboard and streams CAN data and the rear camera to our cloud dashboard (Photon) over cellular. It also hands out clean, supervised 12 V / 5 V power to the router and telemetry boards.
- **Where does it live in the bigger system?**
  It sits in the car's data interface enclosure, connected to:
  - CarCAN and TelemCAN
  - the 5.5″ dashboard display (HDMI)
  - the rear camera (USB 3.0)
  - the cellular router (Ethernet)
  - an onboard M.2 / XBee cellular modem
  - 3 antennas: LTE main, LTE diversity and GNSS
- **Why a custom PCB instead of off-the-shelf?**
  The previous Pi carrier board **boot-looped on the car**: the display's startup surge made the input protection chatter, the 5 V rail dropped to ~2.75 V and the CM5 kept resetting. Off-the-shelf carriers have no automotive-grade input protection or power sequencing, and no dual CAN FD. They also can't test three cellular options on one board, so MIKA is built around those needs.

## Hardware Specs
- **Main IC:** Raspberry Pi Compute Module 5 (CM5), running Linux and the Photon dashboard GUI
- **Other key ICs:**
  - **CAN:** MCP2518FD SPI CAN FD controllers ×2, TCAN3413 CAN FD transceivers ×2, CDSOT23-T24CAN bus protection
  - **Input protection:** LM74502H ideal-diode controller with PSMN012-100YS FETs
  - **Supervisors:** TPS37A010122 on +12 V MIKA and +12 V Telem
  - **Power conversion:** TPS566238 12→5 V buck (5 A), separate 5 V DAQ buck, MCP1826S 3.3 V LDO, TPS2117 5 V power mux
  - **Current limiting:** TPS259480 USB-C eFuse, TPS2557 current-limited switches on the HDMI / USB 5 V outputs
  - **ESD:** TPD4E05U06 / TPD1E05U06 / SP0503 on USB, HDMI and Ethernet
  - **Sensors:** ASM330LHHX IMU + MMC5983MA magnetometer
  - **Connectivity:** Pulse JXD6-0001NL RJ45 MagJack
  - **Cellular slots:** M.2 B-key slot (Quectel RM520N-GL) and XBee 3 LTE Cat 4 socket
- **Power input and rails:** +12 V in → protection → supervisor → 5 V (5 A buck) → 3.3 V (LDO + radio rails). There's also a +5 V DAQ rail, +12 V router pass-through and a supervised +12 V Telem output.
- **Power protection:**
  - fuse, TVS and ideal-diode (reverse-current) front end
  - supervisor with a 100 ms / 500 ms stable-input delay (any dip restarts the timer)
  - 47–100 µF bulk per rail
  - current-limited 5 V outputs
  - ESD on all external data lines
- **Communication interfaces:**
  - 2× CAN FD (via SPI)
  - PCIe (M.2 cellular)
  - USB 3.0 (camera)
  - USB-C 2.0 (flashing/debug)
  - HDMI (display)
  - Ethernet (router)
  - SPI (IMU)
  - USB/UART (XBee)
  - PWM + tach (fan)
- **Inputs / outputs:**
  - **Inputs:** 12 V power, 2 CAN buses, camera
  - **Outputs:** HDMI display, Ethernet to the router, +12 V router, +12 V Telem, +5 V DAQ
  - **Antennas:** 3 SMA (LTE main, LTE diversity, GNSS), shared by whichever radio is in use
- **Layer count:** 6
- **Board size:** 114 × 152 mm
- **Component count:** ~340 placed parts, assembled on both sides
- **Connectors:**
  - 2× Deutsch DTM (power + CAN)
  - HDMI-A, USB-A 3.0, USB-C (Hirose CX90MW8), RJ45 MagJack
  - M.2 B-key, XBee socket, 40-pin header
  - 3× SMA + U.FL jumpers
  - Molex Nano-Fit (router power), fan header
- **Fab / assembly house:** JLCPCB (fab + double-sided assembly)

## Design Highlights
- **Hardest design challenge and how you solved it:**
  Stopping the brownout boot-loop from the previous design. Scope captures showed the display's inrush made the protection FET's gate toggle 4–5× in ~20 ms; the input sagged to ~14 V and 5 V to ~2.75 V. Powering the display separately gave a **clean boot in ~6 s**, which proved the cause. MIKA's fixes:
  - moved display power to the dash board
  - added supervisors with a selectable 100 / 500 ms stable-input delay
  - added an ideal-diode input stage and 47–100 µF bulk per rail
  - sized the 5 A buck for CM5 boot spikes
  - current-limited every 5 V output
- **Layout considerations:**
  - 6-layer stackup with solid reference planes
  - controlled-impedance differential pairs for PCIe, USB 3.0, HDMI and Ethernet, with length matching
  - tight buck hot loops (input cap and bootstrap cap on top, bulk caps on the bottom)
  - CAN FD controller clock kept away from noisy areas
  - RF paths: U.FL → SMA
- **Anything clever / proud of:**
  - **One board tests three cellular options:** Ethernet to an external router, an M.2 PCIe modem, or an XBee LTE module. They share one set of antennas (LTE main, diversity and GNSS), so next year we can pick the best one from real on-car data.
  - **Reused layouts:** the supervisor and buck layouts were built once and copied across rails.
  - **Rounded-rect board outline** with the USB-C connector notched into the board edge.

## Firmware / Software
- **Language / framework:** Linux on the CM5, with Linux SocketCAN drivers for the MCP2518FD. The dashboard and telemetry run on **Photon**, LHR Solar's custom team software that runs on Linux.
- **What the software does:** renders the driver dashboard, reads both CAN buses, logs telemetry, and streams CAN packets (TCP) and camera video (UDP) over cellular to Photon.
- **Repo link:** https://github.com/lhr-solar/VCAT-MIKA (Rev A PR: https://github.com/lhr-solar/VCAT-MIKA/pull/3)

## Testing & Results
- **How you tested/validated it:**
  - scoped the previous design on the car to find the brownout
  - bench-reproduced it, and confirmed the fix by isolating display power
  - measured on-car LV power draw
  - Rev A bring-up and on-car testing are planned after fab
- **Measurable results:**
  - previous design: 5 V dipped to ~2.75 V and the gate chattered 4–5× in ~20 ms
  - with the display isolated: clean boot in ~6 s
  - telemetry side measured ~10 W on the car (a target for Rev A to reduce)
- **Revisions:** previous Pi carrier → MIKA Rev A:
  - display power moved off board
  - added supervisors, ideal-diode protection and bulk capacitance
  - added the M.2 and XBee cellular slots and the 3-antenna system
  - added IMU + magnetometer
  - switched to Deutsch connectors

## Your Contribution
- **What you did:**
  - system architecture
  - full schematic: power, CAN, high-speed I/O, cellular, antennas
  - part selection and sourcing (Mouser / LCSC)
  - 6-layer PCB layout
  - brownout root-cause debugging on the car
  - design reviews (CDR)
  - antenna and coax selection
- **Skills:** KiCad 6-layer layout, high-speed routing (PCIe / USB 3 / HDMI / Ethernet), power design (bucks, ideal diodes, supervisors, eFuses), CAN FD, RF/antenna integration, oscilloscope debugging, design reviews

## Tools / Tags
- **Software:** KiCad, Git / GitHub, Linux
- **Hardware / skills:** PCB Design, High-Speed Layout, Power Electronics, RF / Antennas, Oscilloscope, Raspberry Pi CM5
- **Protocols:** CAN FD, SPI, PCIe, USB 3.0, HDMI, Ethernet, UART

## Media
- **3D board viewer embed link (Autodesk 360):**
  - Share link: https://a360.co/3YgAUUe
  - Embed:
    ```html
    <iframe src="https://gmail6643653.autodesk360.com/shares/public/SH0b002QT4f665d759cfa59fb0ebe9a34efe?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>
    ```
  - **Display requirements for the viewer:**
    - The **board should fill the frame and be clearly visible** when the viewer opens.
    - **Keep the Autodesk viewer UI out of the way** (toolbars, model browser, top bar). Visitors don't need it, only orbit/zoom.
    - If the embed can't hide the UI through URL options, wrap the iframe in a container with `overflow: hidden` and scale/offset the iframe so the toolbars sit outside the visible area. Make sure the board itself is never cropped.
    - Keep it responsive (fixed aspect ratio, e.g. 4:3) and allow fullscreen.
- **Photos:** none yet (not fabricated). Use the latest 3D render: **`mika_3d_v2_transparent.png`** (transparent background, top view with board silkscreen). It replaces the older `mika_3d_transparent.png`.
- **Schematic / layout screenshots:** **TODO** (suggested: power protection + supervisor sheet, the buck layout)
- **Circuit snippets to highlight:** power path (protection → supervisor → buck → mux) and the 3-way cellular / shared-antenna block
- **Diagram:** `mika_architecture_transparent.png` (system architecture, transparent background; ★ marks blocks added since CDR)
- **Doc:** `MIKA_OnePager.pdf` (one-page overview)
- **Video:** none yet
- **Captions:**
  - 3D render (`mika_3d_v2_transparent.png`): "MIKA Rev A — 6-layer CM5 carrier, 114 × 152 mm"
  - 3D viewer: "Interactive 3D model — drag to rotate, scroll to zoom"
  - Architecture: "System I/O — dual CAN FD, HDMI, USB 3.0 camera, Ethernet / M.2 / XBee cellular"
  - One-pager: "Project overview and Rev A status"

## Links
- **GitHub:** https://github.com/lhr-solar/VCAT-MIKA
- **Rev A PR:** https://github.com/lhr-solar/VCAT-MIKA/pull/3
- **One-pager:** `MIKA_OnePager.pdf` (host on the site)

## Display Preferences
- **Section:** Board Designs (with VCU / Pedals). **TODO: confirm**
- **Order:** First, ahead of the other boards.
- **Do NOT mention publicly:** Nothing. Everything here is OK to publish.

## Note for Claude (website): make the 3D models load faster
The Autodesk 360 embeds are heavy and slow the page down. Find a way to make the 3D models load faster without losing the interactive viewer. Ideas to evaluate:
- **Click-to-load facade:** show the static render (`mika_3d_v2_transparent.png`) with a "View in 3D" button. Only inject the `<iframe>` when the visitor clicks or opens the tile.
- **Lazy loading:** if a viewer must be on the page, use `loading="lazy"` and/or an IntersectionObserver so nothing loads until it's near the viewport.
- **One viewer at a time:** never load several Autodesk embeds at once; unload a viewer when its tile closes.
- **Preconnect:** add `<link rel="preconnect">` for the Autodesk 360 domains, applied only once a viewer is about to load.
- **Lighter self-hosted model (optional, best performance):** export the board from KiCad as STEP/VRML, convert to a compressed `.glb` (glTF with Draco/meshopt; simplify the heavy connector models), and display it with `<model-viewer>` instead of the Autodesk iframe.
- Apply the same approach to the other boards' 3D embeds (VCU, Pedals) so the whole Board Designs section loads quickly.

