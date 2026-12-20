# Changelog

## Compass Forever v1.14 (2026-12-20)

- **Much lighter after login.** Reading the continent's walking paths in
  the background after you log in or `/reload` takes about a sixth of the
  time it used to, with no long stutters (it could hold a frame for 60 ms
  or more) and about half the memory. Walls, zone lines and ledges are
  now looked up piece by piece instead of whole, and the work stops for
  the next frame as soon as its share of the frame is used. The paths
  found are the same as before.

- **Standard-size minimap button.** The minimap button is back to the
  usual LibDBIcon size, like other addons' buttons, instead of one and a
  half times it.

- **Grim Batol clears.** In the Wetlands, Grim Batol stayed on the list
  after it was done in the Legacy achievement: Forever's redrawn map has
  no piece for it, so the map never showed it uncovered. Its Legacy
  criterion alone now decides.

## Compass Forever v1.13 (2026-11-23)

- **Works with OpenMap.** On OpenMap's stitched world map the area
  outlines, the route and its markers were drawn under OpenMap's art, so
  they didn't show. They now go above it, placed on OpenMap's own map,
  and the zones next door that are in view get their outlines too.
  They follow the zone in the middle of OpenMap's view: they go as you
  zoom out and come back as you zoom in, as OpenMap's own explore
  outlines do.
  Compass's gray for unexplored areas stays off there, as OpenMap
  already darkens unexplored land. *Route and markers* and *Area
  borders* also show in OpenMap's menu, under Compass Forever. Untested
  in game.
- **Another addon on /cf.** When CozyFire (or any other addon) also uses
  /cf, so /cf may open that one instead, Compass Forever says so once in
  chat and on its minimap icon's tooltip, and its command list shows
  /compassforever. The minimap icon and /compassforever always work.

## Compass Forever v1.12 (2026-11-23)

- **Uncovered areas leave the world map and the minimap.** Once an area is
  uncovered it's already in colour on the world map, so its outline no
  longer shows there or on the minimap: only the areas still to find keep
  theirs. The window's map still draws them all (faintly for uncovered
  ones), and *Uncovered area borders* now only applies to it. Untested in
  game.
- **No bar on the world map for a fully explored zone.** With nothing left
  to plan, the bar at the top and its **Plan** button no longer show. If a
  route is still running there, the bar stays with only **Stop route**.
  Untested in game.
- **The fanfare plays however a zone gets finished.** It used to need the
  zone's route running; now the last area uncovered on foot, on a flight or
  with no route at all says the zone is fully explored and plays the
  music. A zone finished long ago never plays it. Untested in game.
- **Quieter flight maps.** How many flight points the flight map knows is no
  longer said in chat every time; only when the map couldn't be read.

## Compass Forever v1.11 (2026-11-12)

- **Area borders on the world map and the minimap.** Each area's outline,
  as the window's map draws it, now shows on the game's world map too
  (under its markers and pins, one width as you zoom) and on the minimap
  around you (at its zoom, turning with it). Same colours: still covered in
  gold, the next stop in green, uncovered ones faint, and *Uncovered area
  borders* hides those everywhere. Each has its own option, *Area borders
  on the world map* and *Area borders on the minimap*, both on. Untested in
  game.

## Compass Forever v1.10 (2026-11-11)

- **The Plaguelands towers aren't flight points.** Plaguewood, Northpass,
  Eastwall and Crown Guard Tower are in the game's flight table (their
  flights are the reward for capturing them), so they were listed as
  flight masters to discover. Points no character ever learns are now left
  out, which also drops the druid-only Nighthaven in Moonglade.

## Compass Forever v1.9 (2026-10-20)

- **Silithus can be finished.** Cenarion Hold was looking for an old piece
  of the zone map that the redrawn map doesn't have, so it never showed as
  uncovered and Silithus stuck at 7 / 8. It now uses the redrawn map's
  piece in the same spot (the one named Twilight Base Camp), and the extra
  Twilight Base Camp area is gone: Silithus has 7 areas. Its outline is the
  ground that uncovers the piece, not the whole of the old Cenarion Hold.
  Untested in game.
- **The arrow lets you cut corners.** When you're near the path, the arrow
  and the drawn line head straight for the furthest bend ahead (up to 120
  yards away) that you can walk to directly, with no wall, ledge or terrain
  in the way. They no longer send you back to the nearest point on the line
  first. Untested in game.

## Compass Forever v1.8 (2026-10-15)

- **A road through a wall is a way through.** Where a road is drawn across a
  wall or a cliff edge, routes may follow it across, both ways.

## Compass Forever v1.7 (2026-10-14)

- **Stop on the arrow.** Whatever the arrow is leading you to (a zone's route,
  one area picked on a map, a flight or boat on the way), the x on it stops
  it. The Stop route button in the window and on the world map now also
  stops a route to one picked area.
- **Never stuck behind a wall.** Walls, zone lines and ledges say where a
  route may be drawn, not where you can stand. If you're somewhere they shut
  off, the arrow leads you out the nearest way, and if a stop has no way in
  that keeps to them, the route goes in crossing as few as it can, rather
  than the arrow pointing straight.
- **Flight masters on the map.** The window's maps mark every flight point
  for your faction: green if you know it, yellow if not, with its name under
  the cursor.
- **Walls hold everywhere.** No path crosses a wall any more, not even to get
  on or off the walking network or along a road drawn across one, and roads
  no longer take paths inside a zone across its zone lines (those are only
  for coming into or leaving the zone).
- **One area at a time.** Start route no longer plans the whole zone: it heads
  for the area nearest to where you are (or where you walk in, or where a
  flight lands), and once that one is uncovered, for the nearest one left from
  there. Areas uncovered on the way don't change where it's heading. Skip
  picks another area; skipped ones come back when nothing else is left.
- **No more arrow or lines to your corpse.** As a ghost, the arrow, the minimap
  button and the route's lines no longer lead back to your body; the route
  carries on as usual.
- **Routes keep inside the zone.** The path from one stop to the next, and
  from you to the next stop while you're in the zone, no longer leaves the
  zone to go round a wall: it keeps to the zone's own ground (worked out from
  the game's terrain, a little over 100 yards past its edge), so the walls
  and zone lines drawn round each map hold even where there are gaps between
  them. Where there's no way through inside the zone, the path still goes
  round outside.

## Compass Forever v1.6 (2026-10-14)

- Maps:
  - Azshara redrawn again; every area can be reached, Tower of Eldara and
    Temple of Arkkoran included.

## Compass Forever v1.5 (2026-10-14)

- **The route keeps its order.** Uncovering an area, on the route or on the way
  to another, just drops it; the rest of the route stays as planned instead of
  being worked out again each time.
- Maps:
  - Azshara redrawn.

## Compass Forever v1.4 (2026-10-14)

- **Steady flights.** On a flight nothing changes until you land: the route
  isn't replanned as you fly over areas, the arrow says where you're flying
  instead of turning, and the lines and the minimap button hold still. On
  landing the route is planned again from where you come down.
- The zone's flight masters you haven't met are always stops on its route;
  the Stop at new flight masters option (and /cf flightpoints) is gone.
- Maps:
  - Westfall redrawn: Westfall Lighthouse can be reached.
  - Thousand Needles: routes go up and down Freewind Post's mesa where its
    lifts are.
  - Tanaris: more walls and zone lines.
  - Un'Goro Crater: a new road.

## Compass Forever v1.3 (2026-10-13)

**Every zone mapped by hand.** All of Kalimdor and the Eastern Kingdoms
(Riverglades too) have been walked, and walls, zone lines and roads drawn
where the terrain data alone gets it wrong. They're built in and steer every
route, so paths keep to ground you can really run.

**Area outlines instead of spots.**
- Each map area's real outline comes from the game's terrain. The route
  heads for the nearest point just inside each area, and you've arrived as
  soon as you're anywhere in it.
- The window draws the outlines: covered areas in gold, the next stop in
  green, uncovered ones faintly. Hover over an area for its name; click it
  to go there next. Two options under Display turn the borders and the
  uncovered ones' borders off.
- Seven pieces of the redrawn maps that no Explore criterion names are areas
  of their own now (the middle of Shen'dralas, New Avalon, Krol'dok
  Stronghold, Whispering Forest, Skywatcher Plateau, Hive'Ashi and Twilight
  Base Camp), so a zone isn't done until its map is.
- An area counts as uncovered only once the zone map shows it, not just once
  the achievement ticks it (Razorwind Canyon used to tick Drygulch Ravine).
- Drygulch Ravine's credit is in its cave at 51.5, 27.7: the route goes there.

**Flights.**
- Flights only between flight points you've learned. Forever's flight map
  lists every point of your faction, and every character was counted as
  knowing them all. Known points are read from the flight map again: open
  any flight master's map once on each character.
- From another zone, a route can start where your flight lands rather than
  at the corner nearest you; the chat line says where you'll land. Only the
  zone's own flight points count (Ashenvale's route no longer flies to Sun
  Rock Retreat, which is on Ashenvale's map but in Stonetalon).
- A flight is taken when it saves running, even if it takes longer than
  running there would: a minute in the air counts as a quarter of a minute
  on foot. The flight line says how much running it saves.
- Opening a flight master's map says how many flight points you know, and
  the flight the route plans or why there's none.
- The zone's flight masters you haven't met are always stops on its route
  (Stop at new flight masters), and only the zone's own.
- Off a zeppelin or boat, the route flies on when that's quicker, instead of
  walking all the way.
- A stop on the other continent: the arrow, the lines and the flight planner
  take you to the nearest zeppelin or boat, with "Board the zeppelin" at the
  dock.
- Rut'theran Village: routes take the portal from Darnassus (23.3, 55.5) or
  the boat from Auberdine, and the arrow says to take it.

**Getting around.**
- Walking paths come from a waypoint graph built ahead of time, so finding
  one takes about a millisecond and never more than 2 ms of a frame; the
  route's order uses the same walking costs.
- Less lag: kills, loot and quests no longer replan everything, and the
  arrow and minimap button no longer fight over the walking path.
- Dead: the arrow and the route's lines lead back to your corpse.

**The map window.**
- It opens every map, cities included, and can stand in for the world map
  (Options, Display: Open instead of the world map).
- A Me button opens your zone centered on you and keeps you in the middle as
  you move. Map only shrinks the window to its map; drag the corner grip to
  resize it.
- The route is drawn on the minimap too (Options, Display: Route on the
  minimap).
- The minimap button is a compass arrow pointing at the next stop.
- Uncovered areas are per character, as the Legacy window has them: an
  area counts once this character's Explore challenge has it, and its
  piece of the map shows. Another character's exploration no longer shows
  as uncovered (Moonglade on a character that never went there).
- No more spots: areas have no markers on the world map or dots in the
  window; their outlines show where they are. World map markers (off by
  default) are now the route bar and the route's numbered stops while it
  runs. Still-covered areas show gray on the world map on their own option.
- A new 48-second fanfare for a finished zone, with a Stop music button
  (Options, Display: Fanfare turns it off).
- /cf perf [seconds] measures what the addon costs, for reporting lag.
- Fixed a Lua error when starting a route (MinimapRoute.lua).

## Compass Forever v1.2 (2026-10-12)

- The window is laid out again so nothing overlaps or runs off: the trail
  over the map no longer slides away when the map is zoomed or collides with
  the settings, long route text wraps beside the route buttons instead of
  running under them, and zone names in the list are cut short before they
  reach the count.
- Settings moved into an Options panel (top right), grouped into Routes and
  Display, each with a line saying what it does. New there: routing past new
  flight masters, on-screen messages and the minimap button (also
  /cf minimap).
- Zoom buttons (+ and -) beside the trail, and a line under the map saying
  how to work the map that is shown.
- The zone list: tabs for the continents, a colored stripe and a line for
  the zone you're in and the zone you're routing, and opening a zone scrolls
  it into view.

## Compass Forever v1.1 (2026-10-10)

- The walking path works from anywhere on the continent, not just inside
  the route's zone: every zone's terrain is stitched into one map of the
  continent, so from Undercity to Silverpine (say) the line and the arrow
  follow the way there across zone lines instead of a straight line.
- Routes keep to the roads where they can. Roads are found from the ground's
  own textures (every texture named as a road: cobblestone, brick, stone and
  dirt roads, zone by zone); walking along one counts as 30% shorter, so a
  route takes the road when it's at most about 40% longer. You don't move
  faster on a road, but roads skirt cliffs, woods and camps.
- Routes are drawn and followed as a few waypoints along the way rather than
  every bend: a line within 20 yards of the path is close enough.
- A flight master you haven't met, in the zone you're exploring, joins the
  route as a stop (in blue) when it costs at most 800 yards more walking, so
  you pick up the flight point on the way. Learning it takes it off the
  route. /cf flightpoints turns this off.
- The route is drawn as you'd travel it: a flight straight from flight point
  to flight point, and every walk (to the flight master, from the landing,
  and between stops) along the walking path on the map. The arrow follows
  the walking path to the flight master too.
- Known flight points are read the way the world map reads them, from
  anywhere, so flights are suggested without opening a flight map first
  (before, no flight point was known until one had been opened).
- At the flight master, a "Fly to ..." button by the flight map takes the
  planned flight in one click; with Fly automatically on (in the window, or
  /cf autofly) it's taken as soon as the map opens.
- A flight is suggested when it saves 30 seconds or more (was 45).
- The route line carries on across zone lines. Wherever you are and whatever
  map is open (the route's zone, the zone next door, the continent, Azeroth),
  the world map and the window draw the route from you: the walking path to
  the next stop, any flight (in blue), and the legs between stops, with the
  route's numbered stops.
- Routes go round what can't be walked. The terrain of every zone is mapped
  every 8 yards: slopes too steep to climb (over 50 degrees), sheer drops,
  lava and slime are avoided, deep water is swum. The route's order uses real
  walking distances, the arrow follows the walking path (aiming a little way
  ahead along it), and the window draws that path.
- Flying when it's quicker. Each character's flight points are remembered
  whenever a flight map is open; when the next stop is far and a flight saves
  real time, the arrow takes you to the flight master first and says where to
  fly, and the route carries on from where you land.
- The window's map zooms with the mouse wheel, around the point under the
  cursor, up to 4x. Drag a zoomed map to move around it. Scrolling out past
  full size goes up a level (zone, continent, Azeroth), as the world map does.

## Compass Forever v1.0 (2026-10-09)

The first release.

- All 43 zone maps the Explorer Legacy challenge needs, including Riverglades,
  Mount Hyjal and Shen'dralas, with each of their 549 areas and whether this
  character has uncovered it.
- Exact spots for every area, taken from the game's own terrain: well inside
  the area and on flat ground. Undercity, which has no ground of its own, is
  marked approximate.
- The shortest route through a zone from where you stand (exact for up to 11
  areas), replanned every time an area is uncovered. A waypoint arrow points
  at each stop; right-click it to skip one.
- On the world map: a bar with Start route for the zone on screen, a marker
  on every area still to find (click one to head there next), and the areas
  not yet uncovered drawn in gray. The markers sit above every other pin.
- Route me automatically when I enter a zone: starts the route and a banner
  says which way to run. Each uncovered area is announced with the next stop,
  and finishing a zone plays a victory fanfare (Sounds\fanfare.ogg; replace it
  with your own clip if you like).
- A window whose map works like the world map: right-click backs out from a
  zone to its continent and to Azeroth, clicking a continent or zone opens it,
  and zones light up under the cursor with how many areas they have left. A
  zone's map shows what you have uncovered in color, the rest in gray, a
  marker per area, the route as a line, and you.
- /cf (or /compassforever) opens the window; /cf route, auto, next, skip,
  stop, banner, arrow and probe do the rest.
