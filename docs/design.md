# Volta design plan

Plan for the Volta BMS controller with brake chopper. The short overview is in
the [README](../README.md). The system around it (bus, messages, fault
reactions, pedal generator) is in the unimoc
[system plan](https://github.com/Tecnologic/unimoc/blob/develop/docs/system_plan.md),
sections 5.5 (BMS controller) and 7.2 (empty battery, no battery, pedal
generator). This file adds what the board itself needs.

> **Status (2026-11-29):** planning. Nothing is designed, built or measured.
> The numbers are estimates from datasheet class values; the motor values of
> the hoverboard generator (Ke, R) still have to be measured.

## 1. Scope

Volta is one node on the cart's Cyphal/CAN-FD bus:

- monitors every cell (voltage, temperature) and balances,
- measures the pack current and counts charge,
- switches the pack onto the DC link (precharge, then contactor or
  MOSFET disconnect),
- publishes `unimoc.cart.BatteryStatus.0.1` with the charge and discharge
  current limits,
- drives the brake chopper on the DC link, in hardware, without the bus.

New compared to system plan 5.5: **swappable packs**. The same cart runs on

- the **large LiFePO4 pack (8S, 32 Ah cells, ~820 Wh; cells not bought yet)**
  for normal electric driving, or
- a **6S LiPo (3000 mAh, 60C)** as a light buffer for the pedal generator
  (Drais): the cart is driven by the rider's power alone, the LiPo only
  covers the peaks (starting, short climbs) and takes the regenerative
  energy.

## 2. Packs and profiles

Each pack has a profile in the firmware with the cell count, the cell limits,
the current limits and the DC-link thresholds of the drives.

| Pack | Cells | Cell window | Pack window | Charge limit | Discharge |
|---|---|---|---|---|---|
| LiFePO4 32 Ah (own cells) | **8S** (decided 2026-11-29) | 2.5–3.65 V | 20–29.2 V | ~0.5C = 16 A | pack BMS / cell limits |
| 6S LiPo 3000 mAh 60C | 6S | 3.3–4.2 V (3.0 V hard) | 19.8–25.2 V | **5C = 15 A** (datasheet) | 60C = 180 A |
| 10S Li-ion (system plan) | 10S | 3.0–4.2 V | 30–42 V | pack dependent | pack dependent |
| 3 × 12 V lead-acid (system plan) | no cell taps | — | ~30–44 V | pack dependent | pack dependent |

- **Decision 2026-11-29: the cart stays in the 24 V class** (8S LiFePO4,
  6S LiPo; unimoc `docs/cart_mechanics_plan.md`). It is enough with the
  4.00-6 tyres and the hoverboard motors; Jacobi could run 36 V (48 V with
  80 V FETs), but that is too much for children. The 10S Li-ion and
  lead-acid rows stay as options of the board, not of this cart.
- The board covers **18–44 V** (60 V parts, as on Jacobi) and up to 12 cell
  taps.
- **First tests on the 6S LiPo** (already there), before the LiFePO4 cells
  are bought; until Volta exists there is no BMS on the cart: the LiPo is
  charged on a hobby charger with balancer, and the undervoltage derating
  of the Jacobi drives protects it (unimoc `docs/cart_mechanics_plan.md`
  section 7). The LiFePO4 pack is only used with Volta.
- A profile holds: cell count, chemistry, cell limits for charge stop, cut-off
  and hard cut-off, charge current over temperature, discharge current over
  state of charge, the open-circuit voltage curve for the state of charge, and
  the DC-link thresholds of section 4.

## 3. Pack identification

**The profile is never chosen from the pack voltage.** The LiFePO4 8S charge
stop (29.2 V) on a 6S LiPo is 4.87 V per cell. Three independent checks:

1. **Mechanically different connectors** per voltage class, so a pack cannot
   reach the wrong connector at all.
2. **Coding pin** in the pack connector (a resistor to ground, read by an ADC),
   one value per profile.
3. **Cell count on the balance lead**: the front end sees which taps carry a
   cell. It must match the profile of the coding pin.

If the checks disagree, Volta keeps the disconnect open and reports a fault.

The LiPo is connected through a small **pack adapter**: main leads, its
JST-XH balance plug, the coding resistor and an NTC taped to the pack (a hobby
LiPo has no temperature sensor).

## 4. Pack voltage and the pedal generator

This is the main coupling between Volta and Drais.

**The back-EMF of the generator must stay below the lowest pack voltage.**
Above it, the body diodes of the generator bridge charge the pack without
control whenever the bridge is off (trip, start-up). Field weakening keeps it
under control while the generator runs, but not after a trip (system plan
7.2.3).

Hoverboard motor: the factory flux (ψ ≈ 23 mWb, 15 pole pairs, unimoc
`docs/cart_mechanics_plan.md` section 8) gives 25.6 V line-to-line peak at
about 410 rpm, so about 0.062 V per motor rpm (system plan 7.2.3 assumes
0.10 V/rpm; to measure). Rider cadence 60–90 rpm, typically 75 rpm:

| Pack class | Lowest DC link | Gear ratio for E(90 rpm) below it | E at 75 rpm | Copper loss at 150 W (R ≈ 0.2 Ω, to measure) |
|---|---|---|---|---|
| 6S LiPo / 8S LiFePO4 (**this cart**) | ~19.8 V | about **3.4:1** (2:1 at 0.10 V/rpm) | ~16 V | ~12 % |
| 10S / 12S, 36 V system (not this cart) | ~30 V (derate band) | about **5:1** (3:1 at 0.10 V/rpm) | ~24 V | ~5 % |

The relative copper loss is about P × R / E², so a higher pack voltage gives
the generator a better efficiency.

Consequences:

- **One voltage class per cart**, or a generator gear ratio per pack. With
  the 24 V class both packs of this cart (8S LiFePO4, 6S LiPo) share one
  fixed ratio; the lower end is set by the LiPo (19.8 V) and the empty
  LiFePO4 (20 V).
- The DC-link thresholds of the drives (undervoltage derate and cut-off,
  system plan 7.2.1) and of the generator (setpoint, clamp, 7.2.3) belong to
  the pack profile, not to the board.
- How the drives get them is open (section 9): written to their registers by
  Volta or the VDC when a pack is detected, or a new minor version of
  `BatteryStatus` that carries them.

## 5. Charge current limit

With the 6S LiPo the charge current, not the discharge current, limits the
cart:

- 150 W of pedal power at 22 V is about 7 A, 2.3C: within the 5C of the
  pack.
- Regenerative braking with 1 kW would be about 45 A, 15C: three times the
  5C (15 A) limit.

So:

- Volta publishes the `charge_current_limit` from the datasheet value, the
  cell voltage and the temperature.
- The drives limit regenerative braking to it (as already planned), the
  generator limits its torque to it as well (pedal resistance drops).
- The **chopper takes what is left**; the mechanical brake covers the rest.
- No charging below about 5 °C (lithium plating); below that the charge limit
  is 0 and everything goes into the chopper.

## 6. Muscle-power mode (6S LiPo)

- The VDC keeps an **energy account**: the drives may take the pedal power
  of the generator plus what the LiPo holds above its lower target.
- Target state of charge **50–60 %** (about 3.8 V per cell, the storage
  voltage): best for the LiPo, and room in both directions for starting and
  for regenerative braking.
- The display shows the account; the speed limit falls with it.
- The useful energy is ~67 Wh, enough as a buffer; on asphalt it would also
  drive a few kilometres electrically.

## 7. Hardware blocks

| Block | Plan | Open |
|---|---|---|
| MCU | STM32H7 (system decision 2026-11-03), preferably the STM32H743VIT6 of Jacobi (one part, one platform) | a smaller H7 if the pins allow |
| CAN | TCAN334 (CAN FD), split termination, as on Jacobi | — |
| Cell front end | up to 12 taps, passive balancing, cell temperatures; candidates TI BQ76952 (3–16S, LiFePO4 and Li-ion, coulomb counter, high-side FET drivers) or ADI LTC6811 / ADBMS6815 (12 cells) | choice, check datasheets |
| Current sense | shunt in the pack path, bidirectional, ±180 A peak; fast overcurrent through an MCU comparator, slow through the front end's coulomb counter | shunt value, amplifier |
| Disconnect | precharge resistor plus contactor (system plan), or back-to-back MOSFETs (bidirectional, faster, no coil power) | decision, see section 9 |
| Fuse | at the pack, in the pack adapter for the LiPo | rating per pack |
| Brake chopper | MOSFET or half bridge with resistor on the DC link; H7 comparator with DAC threshold drives the timer directly (system plan 5.5) | resistor power and energy (system plan question 7) |
| Supply | **diode-OR from the pack and from the DC link**, start from ~10 V | see below |
| Temperatures | cell NTCs (pack adapter), shunt, disconnect, chopper resistor | — |
| Interfaces | USB (DFU, shell), SWD, pack connector with coding pin | connector types per voltage class |

**Supply from the DC link:** with Volta fed from the DC link as well, it keeps
running with the pack removed or the disconnect open, while the generator
turns. Then its chopper is the **clamp without battery** of system plan 7.2.4,
and no separate clamp board is needed. To check against the chopper and
excitation module of system plan 5.2.1.

## 8. Firmware (unimoc repository)

- Board `boards/unimoc/volta/` (`unimoc_volta`), Cyphal node
  `org.unimoc.volta`, application `apps/bms/`, portable code in
  `lib/battery/` with ztest suites in `tests/lib/battery/` (system plan 5.5).
- `lib/battery/`: pack profiles, identification (coding pin plus cell count),
  state of charge, charge and discharge limits over cell voltage, temperature
  and state of charge, chopper thresholds and resistor energy.
- Settings registers: the active profile (read-only, from the
  identification) and the profile parameters.
- The chopper path runs without the CPU; if a part of it has to run in an
  interrupt, the zero-latency rules of the unimoc `AGENTS.md` apply.
- Simulation: a pack model with profile, state of charge and internal
  resistance on the simulated DC link of `native_sim`.

## 9. Open questions

1. ~~**Cell count of the LiFePO4 block**~~: 8S, 24 V class (2026-11-29).
2. **Generator gear ratio:** measure ψ of the generator motor; 3.4:1 with the
   factory value, 2:1 with the value of system plan 7.2.3.
3. **How the drives get the pack-dependent thresholds:** register writes at
   pack detection, or a new minor version of `BatteryStatus`.
4. ~~**LiPo charge rate**~~: 5C, 15 A (2026-11-29).
5. **Cell front end:** BQ76952, LTC6811/ADBMS6815 or another part.
6. **Disconnect:** contactor or back-to-back MOSFETs; with MOSFETs the
   front end may drive them.
7. **Supply from the DC link:** Volta as the clamp without battery (section 7).
8. **Brake resistor:** power and energy (system plan question 7).
9. **Connectors** per voltage class and the pack adapter for the LiPo.
