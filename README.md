# Volta

BMS controller with brake chopper of the
[unimoc](https://github.com/Tecnologic/unimoc) project. Volta watches the cells
of the traction battery, switches the contactor and the precharge, measures the
pack current, publishes the battery state on the cart's Cyphal/CAN-FD bus and
drives the brake chopper on the DC link. It takes **swappable packs**: the
large LiFePO4 block for electric driving, or a small 6S LiPo as a buffer for
the pedal generator (muscle-power mode).

Volta is the hardware (a KiCad project, not started yet). The firmware lives in
the unimoc repository.

| | |
|---|---|
| Board directory (firmware) | `boards/unimoc/volta/` |
| Board name | `unimoc_volta` |
| Cyphal node name | `org.unimoc.volta` |
| Application (firmware) | `apps/bms/`, portable code in `lib/battery/` |
| Battery status message | `unimoc.cart.BatteryStatus.0.1` |
| System plan | [unimoc `docs/system_plan.md`](https://github.com/Tecnologic/unimoc/blob/develop/docs/system_plan.md), sections 5.5 and 7.2 |
| Cart (24 V) | [unimoc `docs/cart_mechanics_plan.md`](https://github.com/Tecnologic/unimoc/blob/develop/docs/cart_mechanics_plan.md), section 7 |

**Status:** planning. Nothing is designed, built or measured. The plan is in
[docs/design.md](docs/design.md).

## Planned ratings

Targets for the schematic, not results.

| | Target | Why |
|---|---|---|
| Pack voltage | **18–44 V**, the cart uses the **24 V class** (8S LiFePO4, 6S LiPo) | 6S LiPo under load (3.0 V/cell) up to a 36 V system while charging; 60 V parts as on Jacobi |
| Cells | up to **12 in series**, more only with a second front end | 6S LiPo, 8S/12S LiFePO4, 10S Li-ion |
| Pack current | **±180 A peak**, ~60 A continuous | four Jacobi drives, a 60C 3 Ah LiPo |
| Chemistries | LiFePO4, LiPo/Li-ion; lead-acid without cell taps | one profile per pack, chosen by pack identification, never by voltage |
| Bus | Cyphal/CAN-FD | as all nodes of the cart |

## License

The hardware design (schematics, layout, footprints, production data and the
enclosure) is released under the CERN Open Hardware Licence Version 2 -
Permissive (CERN-OHL-P-2.0), see [`LICENSE`](LICENSE). The firmware in the
unimoc repository is GPL-3.0-or-later. Datasheets in `datasheets/` belong to
their manufacturers and are not covered.

Use it, copy it, build it into your own product, commercial or not; you owe
nothing back.

## Contributing

Improvements and fixes are very welcome as a pull request, even a rough one.
Read [`AGENTS.md`](AGENTS.md) first: it has the rules for schematic sheets,
refactors and the PCB layout.
