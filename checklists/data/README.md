# Structured checklist data

These JSON files are the only source of checklist content. The
[schema](checklist.schema.json) defines fields and permitted values,
[style-guide.md](style-guide.md) the binding spelling conventions. This file
keeps only editing rules and source evidence, no second field reference or
change log.

## Editing and matching

- `challenge` names the system, `response` the state or action. Maintain
  conditions, alternatives and notes separately. Texts are single-line; the UI
  wraps them.
- The content and completeness of `speech` follow the
  [style guide](style-guide.md#spoken-announcements-speech).
- `needsReview` and a specific `reviewNote` mark unresolved content.
- `decision` records why an entry deliberately deviates from what the style
  guide or the other checklists would suggest. It is internal: app, companion
  and exports never show or speak it, and reviews do not flag such entries
  again. Changing them needs a new decision.
- Checklist, group (`sections` in the JSON) and item IDs are stable semantic
  slugs in `lower-kebab-case`, even when texts change. Item IDs are unique
  within their group; references look like
  `sikorsky-mh-60/engine-start/engine-1-start`.
- The array order alone determines the sequence; there is no separate
  `order`. Each group gets a phase from the schema. `Engine Start` also covers
  preparation, APU and follow-up work, `Taxi` the taxi preparation,
  `Departure` the takeoff preparation, takeoff and climb, `Scooping` a
  firefighting refill cycle from setup to water takeoff. No empty groups for
  unused phases. The G36 group `Approach` stays assigned to this phase despite
  its landing configuration.
- `Taxi to` items state `Maximum 20 kt ground speed per career mode rules`:
  MSFS 2024 career mode penalizes faster taxiing
  ([forum](https://forums.flightsimulator.com/t/remove-the-20kt-taxi-speed-limit-in-career-mode/677556));
  real operators often allow more, Airbus for example 30 kt.
- Phases serve the display, `Skip phase` and the phase end: consecutive groups
  with the same phase form one block, and the app stops its automatic advance
  after the block's last group. Check phase changes for this effect as well.
- `aircraft.msfsMatches`: rules are alternatives; all fields of a rule must
  match together. `equals`/`contains` are compared normalized; `contains`
  needs at least four normalized characters. Derive new rules from observed
  MSFS values. Missing or ambiguous matches load no default checklist; the
  displayed diagnostic values help add a rule.

```json
{
  "atcType": { "contains": "MH-60" },
  "title": { "contains": "MH60" }
}
```

After data changes, run `task validate`; before completion, `task check` and
deployment according to [AGENTS.md](../../AGENTS.md). Changed spoken texts
require matching [audio assets](../../assets/audio/README.md).

Source references under `checklists/references/` justify values and
deliberate omissions. Do not version original manuals or complete procedure
transcriptions, and do not maintain a second app checklist in the
documentation.

## Content provenance

The checklists are compilations adapted for the app from in-game procedures
and the manual sources documented below. AI tools were used as aids during
editing; the technical evidence is the original publications named here. The
[provenance review](../../docs/checklist-license-review.md) records the vendor
attribution and the assessment of the reviewed set.

- The minimal Cessna 152 checklist is cross-checked against the original
  Cessna POH. Provenance, page references and the values chosen within the POH
  ranges are in [`../references/cessna-152/`](../references/cessna-152/).
- Behavior changes of the Miltech MH-60 are listed in the changelog of the
  [Miltech Bug Tracker](https://bugs.miltechsimulations.com/) (product
  `MH60`), machine-readable at
  `https://bugs.miltechsimulations.com/api/products` (field `changelog`,
  including `EXPERIMENTAL` builds). The older forum topic
  [MH60 Release Notes](https://miltechsimulations.talkyard.net/-337/miltech-simulations-mh60-release-notes)
  ends at V1.1.0. Keybinds and system description:
  [Miltech Documentation Hub](https://docs.miltechsimulations.com/miltech-simulations-mh60).
  `AUTO PLT`, `TRIM`, `DE-ICE Master` and the position `NORM` follow the
  cockpit labels; `Computer Power [PRI+BU]` (primary and backup) follows the
  [quick-start guide](https://docs.miltechsimulations.com/miltech-simulations-mh60/product-guides/quick-start-guide.md).
- The H125 order for the compact engine start is based on the published
  [AS350/H125 operator checklist](https://aviapages.com/media/2022/03/14/Checklist_H125.pdf):
  pitot heat follows the generator and avionics and comes before moving the
  twist grip to `FLIGHT`.
- The H125 procedures relevant to prestart, engine start, run-up and shutdown
  are recorded with page references and provenance in
  [`../references/h125/`](../references/h125/).
- The compact OH-6A/H500C checklist is derived from the Expert checklist in the
  published Taog's Hangar flight manual. Provenance, variant scope and
  deliberate omissions are in
  [`../references/oh6a-h500c/`](../references/oh6a-h500c/).
- The compact H125 shutdown is based on the published
  [AS350 B3e flight manual excerpt](https://data.ntsb.gov/Docket/Document/docBLOB?FileExtension=.PDF&FileName=Excerpts+from+AS350+Flight+Manual%2C+Revisions+2+%26+3+-+Normal+Procedures-Master.PDF&ID=40431411):
  twist grip to `IDLE`, 30 seconds of cool-down, then switch off the systems
  used, and apply the rotor brake only at 140 rotor RPM or less.
- The A400M checklist reflects an in-game procedure adapted for the app. Page
  names and fields were added according to the
  [iniBuilds manual](https://flightsimulator.azureedge.net/wp-content/uploads/2024/11/Airbus-A400M-MSFS-Manual.pdf)
  (MFD menus and KCCU keys pages 22–23, INIT REQUEST page 24, DEPARTURE
  insertion with TMPY F-PLN page 26, NAVAIDS page 28, PERF APPR page 31).
  The bracket names the MFD page as in its header without the main menu
  `ACTIVE`, whose pages have KCCU direct keys; other menus stay, as in
  `[POSITION/NAVAIDS]`. A PERF panel such as `APPR` is the first word of the
  challenge. The `ACTIVE/F-PLN/ARRIVAL` fields `RWY`, `APPR` and `STAR` follow
  the in-game page.
  `BLOCK` denotes the total fuel on board at the start of the flight, see
  [Airbus: Fuel Leak Management](https://safetyfirst.airbus.com/fuel-leak-management-in-flight/).
  The addition `T.O CONFIG` on the ECAM control panel follows the in-game
  hint; it comes after the takeoff flap configuration. The after-takeoff
  controls in `Takeoff`, the landing configuration and the groups from
  `After Landing` onward follow the iniBuilds Quick Reference Card v1.0.0,
  using the challenge names already in use and separate items per control.
  `Descent Preparation`, `Descent` and `Approach` follow the in-game ILS and
  autoland procedure. In `Landing`, the gear comes before flaps 2 and the
  flaps 2 to `FULL` are one item, since their limits are visible on the PFD
  (user choice). `Taxi to Runway`, the ATC steps, the
  takeoff guidance, the optional autopilot and the PFD-triggered `MCL` follow
  the in-game procedure; the Quick Reference Card does not cover them. The
  landing lights follow the card's `Strobe and Landing Lights`; `LDG` is a
  separate switch (manual page 5). Switching them off above and on below
  10,000 ft is a user choice with the DA42 wording; the card has no such
  threshold. Selecting `STD` at the transition altitude in the climb is also a
  user choice that the card does not cover. Selecting `ON GPU` on the EFB `Panel State` page (manual page 13)
  after the batteries works around a simulator bug that keeps the wheel
  chocks active internally. The autopilot altitude and speed before takeoff
  and the approximate Vapp are in-game experience values. The Vfe of flaps 1 in the
  approach follows the flap speed table on manual page 8. Probe and
  strobe lights use the cockpit switch positions `OFF`/`DIM`/`BRT` instead of
  the card's `On`. The beacon has two switches, `UPPER`/`BOTH` and
  `OFF`/`DIM`/`BRT`. `BAT`, `ENG Master`, `ENG Start Mode`, `NAV Lights`,
  `ANTI ICE`, the FCU buttons `LS` and `APPR` and the altimeter setting `STD`
  are the cockpit labels.
- The DA42 `Avionics Master` follows the cockpit label; the H125 and OH-6 use
  `Avionics`.
- The G36 checklist is deliberately a minimal, incomplete memory aid of
  selected speeds, flap and landing gear positions.
- The AT-802 checklist is likewise a minimal memory aid: speeds, flaps,
  scooping and dump steps and handling reminders per firefighting phase from
  the maintainer's own flight notes, without manufacturer or in-game sources.
  `Fill Level`, `Fill to` and `Scoops Mode` follow these notes. The notes do
  not say when to use which flap setting for the water drop, so `10° or Full`
  stays open.
- The PC-12 NGX checklist starts from the maintainer's own flight notes, which
  end with the climb. The groups `Takeoff` and `Descent` to `Shutdown`, the
  speeds and the conditions follow the Pilatus
  [Pilot's Information Manual](https://manualshive.com/en/manual/pilatus/pc-12-ngx/1556198)
  for the PC-12/47E from MSN 2001: the oxygen lever, `On` before the engine
  start, from the oxygen limitation in section 2, Vr, Vfe, Vlo and the
  approach speed from section 4-2, the green trim range from 4-8, power lever,
  gear and flap retraction from 4-9, `MCP` and `STD` at the transition
  altitude from 4-11, ATIS and altimeters from 4-13 and 4-14, the
  after-landing items from 4-17, the two minutes at ground idle and the switch
  order from 4-18. Vr applies at the maximum takeoff weight, the approach
  speed at the maximum landing weight. `STBY BUS`, `EPS` with `Armed`,
  `Engine Switch` with `Run` and `Power Control Lever` follow the manual,
  `INERT SEP`, `NAV Lights` and `OXYGEN Lever` the cockpit labels. The
  checklist is a selection: a cruise group, the ice protection steps including
  the inertial separator in the approach, the yaw damper and the transponder
  are deliberately omitted. `Avionics Master [1+2]`, `Generators [1+2]`,
  `Speed Bugs` and the autopilot check come from the flight notes alone; the
  altimeter setting before taxi follows the other checklists. `Before Taxi`
  places ATIS, IFR clearance and the flight plan after the engine start
  because MSFS 2024 users report that two display units stay dark on battery
  power until `GEN 1` is online and that external power does not help
  ([forum](https://forums.flightsimulator.com/t/pilatus-pc-12-screens-not-working/731477)).
  `Taxi` opens with a request to Ground for pushback and lists the pushback
  itself later as optional.
