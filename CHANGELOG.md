# Osysharp.RecordTimeline — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ActivityOf(…)` → `ActivityEntry.Timeline(…)`
  - `SweepActivity(…)` → `ActivityEntry.Sweep(…)`
- `Said` is private to `ActivityEntry` now: only the timeline read it.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.RecordTimeline@1;`, then the calls above.
