<img src="banner.png" alt="Copper layers of boards I designed: Mars Rover PDB v2, Zynq-7010 trading board, FPGA LED controller, nRF52 wrist pod" width="100%">

### I design FPGA logic, the boards it runs on, and now chips

Second-year Electrical Engineering student at NUS. I write Verilog, verify it bit for bit against a software golden model, and design the boards it runs on. Everything in the banner above is a real copper layer from a board I laid out. In December 2026 I taped out my first chip.

[**Portfolio**](https://silverajat.github.io) · [LinkedIn](https://www.linkedin.com/in/rajat-gupta-ee) · [Email](mailto:rg192007@gmail.com) · Looking for summer 2027 or May to December 2027 internships in FPGA, digital design and verification

---

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/silverajat/tt-ledctl-pixel"><img src="https://raw.githubusercontent.com/silverajat/tt-ledctl-pixel/main/docs/images/gf26g_3d_angle.jpg" alt="3D view of my Tiny Tapeout tile on GlobalFoundries 180 nm"></a>

**My first chip: the ledctl pixel engine**<br>
The light engine of my LED controller as a 1×1 Tiny Tapeout tile on GlobalFoundries 180 nm: brightness curve, temporal dithering, WS2812B output and two PWM channels.

- **Submitted to Tiny Tapeout GF 26g** on 10 Dec 2026, at the NUS Make Your Own Chip workshop
- cocotb tests, layout, precheck and gate-level tests all pass · 49.6% of the tile
- My LED board has the chip's sockets and runs the same Verilog on its FPGA until the chip arrives
</td>
<td width="50%" valign="top">
<img src="card_asic.png" alt="Protocol emulator ASIC concept: 8x4 Tiny Tapeout tiles">

**Protocol emulator ASIC**<br>
A chip that runs wire protocols as programs, so the same silicon can speak UART, SPI, I2C or CAN. My entry for Jane Street's open ASIC competition (Tiny Tapeout, IHP 130 nm, 8×4 tiles).

- Running on the FPGA of my LED-controller board, talking to real chips
- Checked clock by clock against a Python golden model, plus gate-level simulation
- Submission due 18 Jan 2027 · the full repo goes public with it
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/silverajat/ledctl"><img src="card_led.png" alt="FPGA LED controller board copper layers"></a>

**Music-sync LED controller**<br>
My own 4-layer board (Gowin GW2AR-18 FPGA + ESP32-C3) that turns music into a light show on a 115-LED strip.

- Laptop "music brain" finds beats, bars, drops and genre, and picks looks like a club lighting operator
- FPGA drives the strip at 60 fps with its own brightness curve and temporal dithering
- Wrote a JTAG loader so the ESP32 configures the FPGA at boot when the flash programmer failed
- **Done** · its LED engine became my first chip
</td>
<td width="50%" valign="top">
<a href="https://github.com/silverajat/lift-tracker"><img src="card_pod.png" alt="nRF52840 wrist pod board copper layers"></a>

**Lift tracker wearable**<br>
Fitbit-sized wrist pod and Android app that count gym reps live, grade each rep's range of motion and end the set on their own.

- **32 of 33** recorded sets counted exactly on the prototype, all within one rep
- Kotlin pipeline checked against a Python reference model in CI
- My own 4-layer nRF52840 + LSM6DSV16X board, 0.55 mm thinner than a Fitbit Air
- **Done** · built and in daily use
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/silverajat/ofe-trader-board"><img src="card_zynq.png" alt="Zynq-7010 trading board copper layers"></a>

**Crypto order-flow engine + Zynq-7010 board**<br>
Verilog engine that rebuilds a live order book and computes trading signals in hardware, with a PicoRV32 control CPU and a hardware risk gate.

- **102,044 / 102,044** events of a 69-minute real market stream identical to the C++ reference
- Packet-to-features latency **p50 3.4 µs, p99 7.6 µs** after a tick-ladder book redesign
- Own **6-layer Zynq-7010 board** with DDR3L · RTL verified · boards arrived, bring-up under way
</td>
<td width="50%" valign="top">
<a href="https://silverajat.github.io/#rover"><img src="card_pdb.png" alt="Mars Rover power distribution board v2"></a>

**NUS Mars Rover · power distribution**<br>
Designed the rover's PDB v1, then PDB v2 end to end: a 4-layer high-current board with precharge, brake chopper, eFuse protection and hardware e-stop logic.
</td>
</tr>
</table>

**Two of them, for real:**

<table>
<tr>
<td width="57%" valign="top">
<a href="https://github.com/silverajat/ledctl"><img src="https://raw.githubusercontent.com/silverajat/ledctl/main/docs/images/demo_music.gif" alt="My LED controller lighting the strip around a pinboard in sync with a song: build-up, one dark beat, then the drop" width="100%"></a>

**LED controller:** the strip around my pinboard synced to a song: build-up, one dark beat, then the drop.
</td>
<td width="43%" valign="top">
<a href="https://github.com/silverajat/lift-tracker"><img src="https://raw.githubusercontent.com/silverajat/lift-tracker/main/docs/images/demo_preacher_curl.gif" alt="A set of preacher curls filmed from the machine, with a rep counter ticking from 0 to 8 above a trace of the pod's forearm-turn signal" width="100%"></a>

**Lift tracker:** one set of preacher curls. The counter and the trace are the pod's own recording of that set.
</td>
</tr>
</table>

### Toolbox

**Digital design:** Verilog · cocotb · Vivado · Gowin EDA · Yosys / nextpnr · Verilator · RISC-V (PicoRV32)<br>
**Chips:** Tiny Tapeout · LibreLane (RTL to GDS) · GF180 and SkyWater 130 · gate-level simulation · KLayout<br>
**Hardware:** KiCad (4- and 6-layer) · DDR3L layout · power electronics · JLCPCB assembly · ESP32 · nRF52<br>
**Software:** Python · C / C++ · Kotlin · Git · Linux

**Earlier:** CHOMS coral-health monitor, Gold Medal and Best Project (1st of 77 teams) at JISF 2023 · VANDA International Science Competition, Gold (11th globally)
