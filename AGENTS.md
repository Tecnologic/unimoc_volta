# Agent rules for this repository

Volta will be a KiCad 10 project (`volta.kicad_pro`, root sheet
`volta.kicad_sch`); today the repository holds only the plan in
`docs/design.md`. These rules apply to every schematic change, by humans and by
agents. They follow the rules of
[unimoc_jacobi](https://github.com/Tecnologic/unimoc_jacobi/blob/main/AGENTS.md).

## Before the schematic exists

- Decisions go into `docs/design.md` with their date and the reason. Open
  points stay in its "Open questions" section until they are decided.
- Keep the plan consistent with the unimoc system plan
  (`docs/system_plan.md`, sections 5.5 and 7.2). If a decision here changes
  the system (messages, thresholds, fault reactions), note it and change the
  system plan in the unimoc repository as well.

## Schematic sheet rules

1. **Every sheet is A4.** No A3 or larger. If a sheet does not fit on A4, split it
   into more sheets (new sheets are welcome).
2. **Hierarchy follows the function blocks:** `volta` -> `logic` (MCU, CAN,
   USB, supplies) and `power` (pack connector and identification, cell
   monitoring, current sense, disconnect and precharge, brake chopper). A
   sheet is either an overview (only sheet blocks and notes) or a leaf (only
   parts).
3. **Every sheet has a title block and notes.** Fill in `title`, `date`, `rev`,
   `company` and add a bold heading plus short text notes on the sheet itself:
   what the sheet does, key parts and values, what connects to it. Put notes in
   free space, never over parts or wires.
4. **One function per sheet.** Keep a sheet readable at a glance: one stage or
   one connector group. Repeated circuits use one file with several sheet
   instances.
5. **Signals leave a sheet through hierarchical labels**, named the same as the
   net on the parent sheet. Supplies use power symbols (`+PACK`, `+DCLINK`,
   `GNDPWR`, `GND`, `+3V3`, `GNDD`, ...). Do not use global labels for signals.
6. **Overview sheets** connect sheet pins with a short wire stub and a net label
   (same name on both ends). No long cross-sheet wire spaghetti.
7. **Wiring style.** Everything on the 1.27 mm grid. Wire directly to pins
   where it is short and clear. Use a net label or a power symbol where a wire
   would cross others. Flow left to right: inputs left, outputs right, supply
   up, ground down. Put a junction on every T connection, including at the end
   of a bus.
8. **ERC clean.** Every supply net has a `PWR_FLAG` once. No new ERC warnings or
   errors compared to the commit before.
9. **Keep grounds separate.** Power ground and logic ground are different nets.
   Do not merge them.

## Rules for refactors

- A refactor must not change the netlist. Export it before and after with
  `kicad-cli sch export netlist --format kicadsexpr` and compare the pin sets
  of every net (net names may change because of the hierarchy path, pin sets
  may not).
- Keep reference designators and sheet UUIDs of existing sheets. Add new sheets
  to `sheets` in `volta.kicad_pro`.
- Number pages in reading order: root, logic tree, power tree.
- Check the result visually: `kicad-cli sch export pdf volta.kicad_sch`, then
  look at every changed page.
- Run `kicad-cli sch erc volta.kicad_sch` and compare with the baseline.

## Safety rules for the battery side

- **The pack profile never comes from the pack voltage.** It comes from the
  pack identification (section 3 of `docs/design.md`). A LiFePO4 profile on a
  LiPo overcharges it.
- Every cell is monitored in hardware; no profile may charge on the pack
  voltage alone.
- The brake chopper must work without the firmware (comparator path); do not
  route it through a bus message.

## Other

- Datasheets go to `datasheets/`, footprints to `footprints/volta.pretty`.
- Commit messages: short imperative subject, then a line or two of why.
