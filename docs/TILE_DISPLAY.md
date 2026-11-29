# CivTerm — Tile Display Specification

Exact logic for painting a single map tile. Source: `src/tui/game_screen/tiles.rs`
(`paint_tile`). A tile spans `TILE_WIDTH` (2) terminal columns.

## Inputs

- `x, y` — screen cell origin.
- `view` — `GameView`.
- `world_x, world_y` — world coordinates (wrap horizontally).
- `map_w, map_h` — map dimensions.
- `selected_city: Option<CityId>` — city window target.
- `selected_unit: Option<UnitId>` — selected unit.
- `blinking: bool` — global blink phase (on for first 500ms of each second).
- `hover_target: Option<(usize,usize)>` — hovered move target.
- `hidden_units: &HashSet<UnitId>` — rival-move animation in-flight units.

## Step 1 — Map coordinate

```
map_x = world_x % map_w
```

(Computed twice in source; harmless.)

## Step 2 — Out-of-bounds row

If `world_y >= map_h`: paint two spaces with bg `Rgb(6,6,22)`, return `None`.

## Step 3 — Marker (spare column)

`marker = terrain_marker(tile)` only if:
- `world_y < map_h`
- `view.explored(map_x, world_y)`
- `view.city_at(map_x, world_y).is_none()`

`terrain_marker` = `resource_glyph(tile)` OR `improvement_glyph(tile)`:
- Resource glyph outranks improvement.
- Improvement order: Irrigation (`≈`, blue) → Mine (`⛏`, lavender) → Road (`+`, tan).

City tiles, fogged tiles, and below-map gutter get no marker.

## Step 4 — Terrain colours

`tile_style(explored, terrain)`:
- Unexplored: fg `Rgb(20,20,20)`, bg `Rgb(10,10,36)`.
- Explored: `(fg, bg)` from `terrain_colors(terrain)`.

## Step 5 — Units and city on tile

- `unit = view.units_at(map_x, world_y)` (transported units omitted).
- `city = view.city_at(map_x, world_y)`.

## Step 6 — `selected_idle_here`

True iff `selected_unit` exists and `view.unit(id)`:
- `location == (map_x, world_y)`
- `order == Idle`
- and:
  - if transported: carrier exists with `move_credit() > 0` and `order == Idle`
  - else: `move_credit() > 0`

## Step 7 — Visible unit

`visible_unit` = selected unit if present in `unit` (not hidden, not fortified on city tile),
else first non-hidden non-fortified unit, else none.

## Step 8 — Symbol

- If explored && visible_unit is None && city exists: `population_text(city.population())` (city name returned for label).
- Else if explored && visible_unit exists: first letter of unit class; city name from city.
- Else if explored: terrain `as_char()`.
- Else (fog): space.

## Step 9 — Style modifications

1. City tile: bg = civilization colour of city owner. If `selected_city == city.id()` and no unit on tile: add `UNDERLINED`.
2. Unit on tile: bold + underlined; fg = unit owner's civ colour unless tile already wears that flag (own-city case), then terrain fg keeps legibility.
3. Blink: if `blinking && selected_idle_here`:
   - own-city tile: add `REVERSED`.
   - else: bg = current player's civ colour; fg = terrain fg if present.

## Step 10 — Write left cell

Set symbol (first char) and style on `(x, y)`.

## Step 11 — Spare column (right cell)

- If hovered: `▓` with style.
- Else if symbol has second char: that char with style (two-digit population).
- Else if marker exists: marker glyph with `style.fg(color)`.
- Else: space with style.

## Hover

`hovered = hover_target == Some((map_x, world_y))` hatches both cells with `▓`.

## Hidden units

Units in `hidden_units` are suppressed from `visible_unit` selection but still
count for city outline. Fortified units on city tiles are hidden (garrison).

## Wide glyphs

Wide glyphs (e.g. 💥) anchor in the left column only.