C.I.N.D.E.R. Desktop v219 — Windows build project
ICKULUS Software, LLC
This updates the v134 desktop conversion of C.I.N.D.E.R. while preserving its original graphics. It keeps the actual original SVG map, embedded sprites, sounds, combat, faction colors, turn-based rules, force limits, fog of war, and the existing turn and force rules. The shell uses Tauri 2 (Rust + WebView2). This archive is source/build material, not an already-compiled Windows game. Keep the archive private; distribute only the compiled program and installer.
v219 — Shortest flight paths and stray dots
All players must use v219 (network protocol 219).
Aircraft take the shortest route. AWACS, spy planes and bombers of every command ignored that the map wraps, so a flight from Alaska to Siberia crossed Canada, the Atlantic and Europe. They now cross the map edge when that is nearer, outbound and returning. The nearest base is chosen the same way. Fighters, transports and missiles already did this.
Bombers fly directly. Bombers climbed far north of the target before turning. They now use the same gentle arc as missiles. Flight times, hit chances and damage are unchanged.
Ranges work across the edge. A plane's radar, and SAM fire at planes and bombers, are measured the short way round to match the new routes.
Stray orange dots. Explosion debris was made invisible but never deleted. Each redraw of the wrapped map copy replayed it as clusters of dots. Each piece is now deleted when its animation ends.
v218 — Tiny islands and rebuilt cities
All players must use v218 (network protocol 218).
Tiny islands need a landing. Destroying the only city on a tiny island country used to hand it over with nobody on it. In 33 island countries with no land neighbour, a command now also needs an outpost there, or a garrison in every surviving city. Until then the owner does not change. Larger countries keep the existing conquest rules.
Antigua and Barbuda, Bahamas, Bahrain, Barbados, Cabo Verde, Comoros, Cyprus, Dominica, Fiji, Grenada, Jamaica, Kiribati, Maldives, Malta, Marshall Islands, Mauritius, Micronesia, Nauru, New Caledonia, Palau, Puerto Rico, Saint Kitts and Nevis, Saint Lucia, Saint Vincent and the Grenadines, Samoa, Sao Tome and Principe, Seychelles, Singapore, Solomon Islands, Tonga, Trinidad and Tobago, Tuvalu, Vanuatu.
Outposts rebuild destroyed cities. An outpost within 5 map units of a destroyed city in the same country rebuilds it under its old name: after 60 seconds in real time, or in the next round of a turn-based match. The outpost must survive. This works in any country, including your own.
A rebuilt city has 3 HP and belongs to the outpost's command. The outpost becomes its garrison, so it no longer uses one of the three outpost slots.
A rebuilt city can be captured or destroyed again and scores normally. It has a small new population, so world population totals are not counted twice.
Building on captured atolls. Tarawa, Majuro and similar atolls were still treated as foreign ground after you took them, so only one installation per factory cycle was allowed. They now count as your territory like any other captured country.
An enemy outpost standing on the ruin prevents rebuilding. Computer commands do not rebuild cities.
v217 — Small islands
Unit limits, ranges, costs, kits and territory rules are unchanged.
Unit symbols no longer cover the map. Every unit symbol grew with zoom. At the zoom needed to build on an island, one radar or SAM filled the whole view. Symbols and their click zones now stop growing when zoomed in, for all commands. Radar coverage and range rings keep their true size, and the full map view looks the same. Fighter patrol paths, range-ring outlines and the amber CAPTURE CITY rings no longer thicken or grow with zoom either.
Atoll cities. Airstrips, SAMs and reactors were refused beside cities that stand just off the drawn coastline, such as Tarawa, Majuro, Yaren and Funafuti; in home territory every unit was. All land units can now be built there.
Spacing on islands. Factories and artillery needed 9 map units of clear space, more than most islands have. On islands and narrow land the gap is now about 24 screen pixels at the current zoom, as it already was beside an outpost. Mainland spacing is unchanged.
Clicks just off the shore (within 12 pixels) use the nearest land you may build on.
v216 — Outpost factories and air drops
Factories fit in small countries. A factory had to stand 9 map units from its outpost, which is outside many countries. Beside an outpost the gap is now about 24 screen pixels at the current zoom, up to the same 9 units. Zoom in to build in a tiny country. Spacing elsewhere is unchanged.
Factories after a capture. Capturing a small country made it your territory, and "Build local factory" then refused every click there. It now accepts land near that outpost.
Factory symbol size. The symbol grew with zoom until it covered whole countries. It now stops at about 34 pixels.
Enemy garrisons. An enemy-held city no longer blocks building on land that is nearer to your own outpost.
AIR DROP lands on any land and never needs or takes a city: near other outposts, near enemy garrisons, in ruined countries and in your own territory. A click just off a small island uses the nearest land.
CAPTURE CITY is the only drop that takes a city. Its rules are unchanged.
The limit of three outposts is unchanged. City garrisons still do not count toward it.
v215 — Damage rolls
Two rolls per strike. A silo missile, submarine missile or bomber strike still rolls to hit exactly as before. If it hits, it now rolls a D6 and removes that many hit points instead of one.
Nothing else about HP changed. Maximum HP is the same for every unit. Silo 5: destroyed by one hit on a roll of 5 or 6. Airbase, dock and factory 6: one hit on a 6. Radar and SAM 2: one hit on 2 or more.
Cities and one-HP targets (reactors, legacy naval bases) are still destroyed by any nuclear hit, so they roll no damage.
Still one HP per hit: naval guns, torpedoes, mines, artillery, fighters and SAMs.
The rule applies equally to every command, including the computer.
The combat log and dice panel show the damage die next to the to-hit roll. In multiplayer the defending side makes the roll and the attacker is told the result.
v214 — Fog of war restored, steady labels
A country you have not taken no longer shows you its installations. v212 revealed them when a capital fell. That is removed: SAM sites, airbases, silos, reactors and factories stay hidden until your own sensors find them.
Blind fire keeps every country takeable. If hidden installations still hold a country and no enemy city is left to target there, select a silo, submarine or air base, click the country, then click the same spot again. The shot goes to the installation nearest the click. The launch report and SITREP do not name it. Hits and losses are reported as usual.
The message log says when a country has not fallen because enemy forces still hold it.
Labels no longer blink. HELD BY and unit captions were erased and repainted each time their layer refreshed. They now stay on screen.
Unchanged: an enemy outpost whose city is labelled HELD BY is shown, and naval ports are always on the map.
v213 — Lost home territory and small countries
Combat rules, ranges, hit points and limits are unchanged.
Cities that could not be destroyed. In four-player games, silos and submarines decided what was yours from its position on the map. When another command took a country inside your own quadrant, both refused every shot at its cities. They now go by the current owner, as bombers already did.
Air drops to retake a coastal city. At some coastal cities whose marker lies just off the drawn coastline, troops landed but did not take the city back. They now do.
Outposts in small countries. The marker was shrunk to fit inside the country, down to nothing. It is now about 20 pixels wide at every zoom, on a dark badge in its command's colour.
City and outpost at the same place. The outpost marker stands beside the city with a short line. The dot selects the city; the marker selects the outpost.
Labelled garrisons. An enemy outpost whose city the map labels HELD BY is now shown and can be fired on. Other outposts still need sensor coverage.
Small-country ownership. A conquered country too small to show its colour also gets a coloured ring at its capital.
Close zoom. A click no longer selects a multiplayer unit more than 20 pixels away.
Clicking land you already control now says so.
v212 — Every country can be taken
The conquest rules are unchanged: destroy the capital and clear every opposing fixed installation, or occupy every surviving city and clear every opposing fixed installation.
Why some countries stayed locked
After a capital fell, silos, SAM sites, airbases and reactors hidden by fog still blocked the conquest, but could not be seen or fired on. With no city left, clicking the country did nothing. In automated full conquests of v211, 5 to 37 countries per command could never be taken.
Corrections
(Replaced in v218 by blind fire.) Claims reveal what blocks them. A command that destroys a capital, or occupies every surviving city, sees the hostile fixed installations left in that country. Its message log gives the count. They are revealed only to that command and only in that country. Ships, submarines and aircraft stay hidden.
The land can be fired on again. With no city left, clicking the country selects the nearest revealed installation; click again to fire.
Ruined countries can be claimed or retaken. When no city survives, the last opposing command to destroy something there takes the country once it is clear. Any command can also land an AIR DROP there, or on the ruined city's marker, and take it once opposing installations are gone. An outpost holding a ruined country does not use one of the three outpost slots, the same as a city garrison.
Split countries. Spain (all modes), Vietnam and the Philippines (four-player) have cities in two commands' zones. They now go to the command whose cities are the only ones surviving or occupied.
Territories without a city. Fifteen small atlas areas now change hands with an adjoining or nearest country. This is a game rule only, not a statement about sovereignty.
Claims are sent with country ownership, so they survive a host change.
v211 — Missile stock fix and performance audit
No game rules, units, graphics or panels were removed or redesigned.
Missiles would not fire
At match start two timers raced: one handed out the warhead stockpile 120 ms after start, the other installed the chosen command's silos 50 ms after the first map draw finished. When that draw took longer than about 70 ms, which the v203 atlas made normal, the whole stockpile went to placeholder silos that were then discarded. Every silo in the command loadout showed `[0 WH]` and refused to fire. Only the five built-in Soviet map silos kept stock. The stockpile now waits for the real silos, however slow the PC is. This affected 2-player, 4-player, solo and network games.
Causes of the slowdown, and the corrections
Cause	Correction
18 endless CSS animations (depot pulses, radar sweeps, target ring) inside the map SVG forced a repaint of the whole map on every frame, even when idle	`map-fx211.js` draws them on their own small canvas
Each map layer was present three times for wrapping, although the copies were off screen at FIT	`strategic-map.js` keeps a copy only while part of it is inside the camera
About 1,100 invisible source captions were laid out on every camera move	They are kept as data only; `map-labels.js` caches them per layer and paints the visible labels on a canvas with the same font, colours and positions
Every missile and bomber made SVG geometry queries on every frame, forcing layout	Plain arithmetic along the same curve at the same speed
Radar rings (10 times a second), submarines, status text and quadrant panels were rebuilt when nothing had changed	Rebuilt only on change
A moving submarine rebuilt all submarine icons on every frame	Only its position is updated
The message and combat logs forced layout for each line; the terminal log grew without limit	One scroll per frame; the terminal keeps its latest 600 lines
The first ship order built the navigation grid in one block; routes retested the full coastline	Prepared in small slices, mostly in the menu; exact small-cell coastline index
Close-zoom dragging redrew the detailed coast every frame	A picture larger than the window is moved and redrawn only when its edge is reached
Other corrections
The map no longer changes width about six seconds after loading, which moved targets from under the cursor.
The hover ring always ends on the object a click would select.
Radar sweep lines turn around their radar. They previously turned around an unrelated point.
A stray target ring no longer shows in the map corners when nothing is selected.
Two timers wrote the same clock; one was removed.
Measured
Headless Chrome on a two-core Linux machine without a graphics card, 1920 x 1040, both builds run back to back. These are comparisons, not Windows frame rates.
	v210	v211
Idle map	27-33 FPS, 90-93% main thread	60 FPS, 25-28%
About 9 missiles in flight	21-25 FPS	49-57 FPS
Median delay from click to screen, rapid clicking during a battle	280-400 ms	144-168 ms
70 cities destroyed	8-13 FPS	31-39 FPS
Slowest of 60 test ship and submarine routes	993 ms	105 ms
Verified
114 automated checks (`npm test`), including the 110 from v210. One of those, which required submarines to be redrawn every second, now requires no redraw without a change; test stand-ins were extended for the new canvases. 93,000 coastline points and 60 routes give the same answers as v210. Missiles were fired with mouse clicks from all four quadrants and both 2-player sides, and in a turn-based game. Two browsers played 2-player and 4-player network games through a local relay with matching results. Not verified here: the compiled Windows program, a real graphics card, and public internet relays.
v210 — Cached terrain renderer and gameplay responsiveness
The detailed atlas introduced in v203 has 4,274 individual shapes and 280,130
vertices. It now lives outside the foreground SVG, in a hidden source atlas.
A cached canvas draws the geography separately; units, missiles, labels, fog
and hit markers remain in the interactive SVG. At wide views, the renderer
reuses one raster world tile as the camera pans. At deep zoom it draws visible
vector shapes, with exact underlying coast/ownership geometry unchanged. Theme
and country ownership changes invalidate the cache. If the canvas fails,
the original SVG is restored. Repeated exact coast queries are memoized to
reduce route-planning pauses without rounding coordinates.
Under Settings, enable Show performance readout to see FPS, longest frame
in the last reporting window, and terrain paint/tile counts. Turn it off
when finished. Real Windows frame rate has not been measured here.
v209 — Gameplay performance and country selection
Click an existing enemy city icon, an orange country name, or the land inside a country at any zoom to select an eligible city. Land clicks select the nearest surviving eligible city within that country; country labels prefer the capital. Click again to fire as before. Friendly and destroyed targets remain ineligible, naval targeting restrictions are unchanged, and PAN ON remains navigation-only.
Wide views use lighter rendered outlines (84,122 of 280,130 vertices at the lowest detail tier); exact geometry remains available for ownership, navigation, placement and fine zoom. Country lookup is spatially indexed. Steady screen mode also omits expensive static-symbol and fallout blur filters; cinematic mode retains the glow effects. Label refreshes are batched and repeated static fleet, artillery and remote layer draws are suppressed. Windows frame rate must be checked on the target machine.
v208 — Responsive lobby and steady gameplay
The boot state is now inactive: saved speed no longer starts a simulation in the menu. The tactical display is not laid out or painted behind the lobby. Atlas and label processing resumes when the lobby closes. Room cards and their Computer/Join buttons retain identity across room updates. Unchanged static SAM, reactor and depot groups are no longer redrawn on every periodic tick; fog and explicit damage and selection redraws remain live. All peers must use protocol 219.
v207 — Compact outposts (marker sizing replaced in v218)
Established outposts use a small hollow building glyph. Its screen size decreases when zooming in and its footprint fits inside the enclosing atlas polygon, including coastlines and holes. At a boundary with no safe footprint, the marker may be too small to see. Map label layout reserves space for visible outpost glyphs. Right-click the location for orders and HP. The former permanent radius circle and duplicate occupation flag are removed; construction range, HP, fog and ownership rules are unchanged. All players must use protocol 219.
v206 — Clean return to menu and performance
A first-paint guard hides incomplete or legacy game layouts until the modern theme and game initialization finish. Confirming MAIN MENU or START OVER uses a dark transition while the existing reload resets the session. Multiplayer retains its 600 ms leave notification delay. Panel settings and normal startup behavior remain unchanged.
Fire-control targeting now projects all candidates with a single camera matrix and applies ownership and visibility checks only to nearby candidates. Hover work is coalesced to animation frames; unchanged cities retain their SVG nodes, map-label refreshes ignore ordinary pointer movement, garrison lookups reuse a single snapshot in the aircraft renderer, and offscreen wrapped atlas copies stay hidden until needed. No atlas data or simulation rules were removed.
v205 — Island targeting
Click an existing city marker or its visible label. At detailed zoom (3× or higher), clicking land selects a nearby eligible city in the same country. An orange country label selects its eligible capital, or another existing city if the capital is unavailable. Existing friendly-fire, visibility, ammunition, and turn restrictions still apply. Uninhabited terrain is not itself a city target.
v204 — Steady map and clean markers
Capital cities have ordinary city markers and retain their capital tooltip. Orange country names remain. Atlas parts below one screen pixel are visually suppressed until zoomed in; every polygon remains available for geography, movement and country ownership. Label and hit layers no longer reorder each other. Screen effects default to steady after upgrading.
v203 — Complete detailed world atlas
Replaced the partial map with every polygon component from the Natural Earth 1:10m Admin-0 country dataset: 258 geographic features, 4,274 polygons and 20 interior rings. No source island component is discarded. The source data is generalized and not a street-level map. Existing game coordinates, cities, units, zoom, and ownership mechanics are retained. Hawaii's eight major islands and the rest of its mapped chain are now land, with Honolulu and Pearl Harbor unchanged. Added 58 geographic labels (including Hawaii) for newly represented regions; these are map labels, not additional city targets. Additional overseas territories are grouped with their existing game owner where appropriate. A GLOBE camera shows Antarctica and the full polar extent; normal FIT retains the original playable map. Polar-only areas are geographic display, outside the existing combat grid. The indexed coastline supports accurate island and water detection with a wider fallback berth search for constrained harbors.
v202 — Small-country map detail
Added actual Natural Earth 1:10m Admin-0 country outlines for 43 previously dot-only countries and territories. There are 524 supplemental polygon outlines. All 202 named map countries and territories now have shapes; the original larger-country geometry is preserved. Small-country boundaries are available offline and use the v201 conquest colors. The map zoom limit is now 512x (Ctrl+wheel, MAP +, or pinch). Beginning at 3x, city and capital markers stay compact in screen space; at 8x they become hollow so the terrain underneath remains visible. Small-country labels move beside their positions at close zoom. FIT restores the ordinary full-world view.
Map data: Natural Earth, public-domain 1:10m Admin-0 Countries, via the geo-countries dataset (https://github.com/datasets/geo-countries). The dataset uses generalized de facto borders, not street-level or survey geometry. Only the previously missing geographic entries were added; this is not a redesign of the game map.
v201 — Country conquest
A country changes to the conquering command's color when that command destroys the designated capital and clears every opposing fixed installation, or occupies every surviving city with live garrisons and clears every opposing fixed installation. Hidden installations still count. Friendly assets are retained; mobile ships and aircraft passing through do not count as fixed installations. Capital markers use ordinary city colors and retain a capital tooltip. A country is retained until another command meets the capture conditions; the ownership ledger resets each new game. Country ownership is synchronized by the host. City garrisons no longer consume the three ordinary outpost slots; existing cargo stock and flight limits still apply. In v201, countries without a separate polygon received a colored map ring; v219 supplies those polygons. Country labels retain their orange color.
v200 — Country label color fix
Country labels have explicit orange fill in the screen-space overlay. The legacy reactor-only country text is removed; geographic labels wrap only through the overlay, not a second SVG copy. Unit names retain their faction colors and dark inherited text receives a contrast fallback.
v199 — Worldwide map geography
Orange country labels cover 195 states, Taiwan and Kosovo, plus five mapped territories. Every entry has a featured playable city. 103 new cities append to the existing 172 city IDs. City labels remain fixed-size and are collision-filtered as the map zooms. Added-city population values are fictional gameplay weights, not demographic statistics. The simplified map geometry is unchanged; many small islands and city-states may be represented by their city dot only.
v198 — Smaller artillery icons
The detailed cannon silhouette is now scaled to 0.42 rather than 0.88, approximately 52% smaller in both dimensions. The same icon renderer is used for friendly and enemy artillery. Artillery hit zones, range, ammunition, resupply, HP and all other combat and placement rules are unchanged. The screen-space labels from v197 are retained. Players need matching protocol 219.
v197 — Readable map labels at every zoom
Map labels now render in screen pixels rather than map units. Unit and city text is 12 px, compact HP and coordinate labels 10 px, and hovered/selected labels 13 px. A collision pass tries nearby positions and omits labels that cannot fit; zooming, panning, or hovering reveals details without changing the underlying unit and hit zones. City HP is not duplicated when the name already contains HP. Hidden radar contacts retain their existing fog rules; wrapped worlds use the same collision pass. All players need protocol 219.
v196 — Aircraft origin and identification
Computer aircraft require a registered live, operational, owned airbase on controlled land or a live carrier. A forward land airbase needs a surviving forward outpost; the old unlisted bomber-base fallback no longer creates aircraft. Returning bombers are labeled RTB rather than looking like new strikes from a city. Hostile bomber tracks hide immediately outside live sensor coverage and do not reveal the entire flight path. Other aircraft show their patrol/return status. All players need protocol 219.
v195 — Persistent fighter launch and repeated patrols
Right-click an airbase or carrier and choose Launch fighter patrol once. Click a patrol waypoint (or visible enemy aircraft), then click the map again to launch. Fighter mode stays selected for subsequent waypoint/confirmation pairs; it does not switch to bombers. Escape or another order exits fighter mode. Fighters fly repeated curved outbound and inbound legs between the assigned waypoint and their live base, fly over the base without landing and turn outward again. The previous 18-second station timer is removed. Recall, fuel or ammunition exhaustion, or loss of the original base still triggers recovery. Redirecting sets a new waypoint without changing fuel, ammo, HP or the recovery base. All players need protocol 219.
v194 — Artillery resupply and cannon icons
Eight salvos per battery, unchanged. After the final salvo the battery automatically enters a 30-second resupply cooldown with a visible countdown. Right-click Resupply ammunition to begin early. A nearby operational factory with a free production cycle shortens real-time resupply to 15 seconds; the cycle is consumed. In turn-based games, resupply completes on that command’s next round instead of by wall-clock time; automatic resupply after the final shot is free, early manual resupply uses one move action. No firing during resupply. Destroyed batteries cannot refill. Updated compact original towed cannon icons show wheels, carriage, barrel and heading.
v193 — Conventional land artillery
Right-click empty controlled land, choose Place artillery, and click a clear land location. Two initial homeland batteries, four active maximum; replacements and forward deployments use factory artillery kits. Each battery has 3 HP and eight abstract salvos; a successful conventional hit removes one HP from a city or eligible installation, without nuclear fallout. Select the battery (or right-click Bombard target), select an eligible enemy target inside the dashed range ring, and click again to fire. Resupply now follows the v194 rules above. In turn mode firing consumes one naval/conventional action, deployment one deploy action, and early manual resupply one move. Multiplayer protocol 219.
v192 — Fighter flight orders
Right-click an operational airbase or carrier, choose Launch fighter patrol, click a patrol center or detected aircraft, then click the map again to launch. The v195 repeated base-to-waypoint arc patrol supersedes the earlier circular patrol. Left-click a friendly airborne fighter or right-click and choose Redirect / patrol, then click a new center. Redirection preserves fuel, HP and ammunition, and spends one move in turn mode. Returning fighters cannot be redirected. All players must use protocol 219.
v191 — Aircraft durability and compact HP labels
Bombers have 4 HP, cargo aircraft have 3 HP, and existing fighter, spy plane and AWACS durability is unchanged. SAM misses expend ammunition without damage, while successful SAM and fighter hits remove one bomber HP. In-flight health is displayed on the bomber; a surviving bomber returns to base with its remaining HP, re-arms and repairs one HP per production cycle while grounded. Fully repaired aircraft launch before damaged ones. In network play the defending command resolves outbound bomber damage; return-leg interception is supported in classic solo mode, not yet across separate network clients. City HP badges now match the compact map labels rather than inheriting the large target-name font size.
v190 — Rearming, durability and combat log
Submarines rearm automatically when idle within the friendly operational depot zone. In real time a submarine with an empty missile or torpedo magazine returns to a reachable depot; in turn games issue the movement order yourself and rearming on arrival is automatic. The rearm timer remains 30 seconds. Existing warhead inventory limits still apply; the completion report gives actual missiles and torpedoes loaded. Surface ships also automatically rearm while idle at a working depot. Destroyed or critically damaged facilities cannot supply rearming. The Combat Log dock retains the last 150 relevant events and displays attack and defense rolls, misses and remaining HP. City infrastructure has 3 HP for conventional attacks; nuclear hits still destroy cities outright. Reactors and legacy naval bases display 1 HP (existing instant-destruction behavior), silos have 5 HP and operational air bases, docks and factories retain 6 HP.
v189 — Placement and force status
The initial finite SAM, fixed radar and mobile radar allocations are available throughout a match until used, not just during the first minute or preparation. Previously deployed units (including losses) count toward the allocation; replacement kits still require factory production. Forward installations still require a same-area operational local factory and local kit or free cycle. Standard placement taps are handled directly before targeting, while drags remain navigation only. The Force Status, SITREP and command summary docks are restored; command button groups remain hidden, and a compact notification shows refused orders even when the terminal is hidden. The default right column is 340px; existing saved widths are respected. All players need v219.
v188 — Map-first orders and local forward construction
Right-click a friendly unit to see its orders; overlapping units offer a picker. Right-drag and middle-drag still pan, left-click targeting is unchanged. Right-click empty map or use ORDERS in the header for global commands and construction. The right-hand docked panels are hidden by default once; restore, float or detach them through PANELS. Forward outposts and occupied cities require a functioning local factory inside their control ring. Manufacture a local SAM/radar/mobile kit before deploying it; an airstrip or reactor uses a free production cycle at the local factory. Home construction rules are unchanged. Destroyed or critically damaged factories cannot supply construction. Multiplayer now requires v219 (protocol 219).
v187 — Battleship rearm, bombardment and varied AI deployment
Battleships carry 1,500 shells (100 per abstract salvo), five mines and their existing SAM magazine. Select REARM FLEET or the ship’s REARM button to return to a reachable operational depot. Cities have three conventional infrastructure HP; coastal SAMs, radars, mobile radars, airstrips and established outposts use existing HP. Conventional city disablement creates no nuclear fallout or direct population loss. AI command loadouts choose varied, separated controlled-land locations and shuffled friendly depots; fixed geographic sites are unchanged. All participants need v219 (protocol 219).
v186 — Naval combat and mines
Torpedoes use water-only shot clearance rather than ship-navigation clearance. The selected sub faces its target automatically when stationary. Submarine torpedoes can damage enemy subs, carriers and battleships; fog, ammo, land and range limits still apply. Select a battleship and use LAY MINE (or FLEET) to deploy a single-use owner-only mine marker at the ship position. Five mines per ship, ten active per player as of v187; mines cause one HP damage only to hostile naval craft. Reload at a live depot. Mine deployment costs one naval action in turn-based play. All players need v219 (protocol 219).
v185 — Manual factory placement
Human commands start with zero factories. Use + BUILD FACTORY in Production Orders and click clear controlled land. No aircraft loss, stock lookup or periodic update creates human factories. Computer factions retain automated factory construction.
v184 — Forward outpost construction
Historical behavior, superseded by v188: a completed, live forward outpost supplied one fixed radar, mobile radar or SAM construction per production cycle (round or real-time minute), inside its existing controlled land ring. Factory kits remain an alternative and are required at home after preparation. Existing unit caps, turn authorization and terrain rules are unchanged. Production Orders shows outpost construction availability.
v183 — Visible Production Orders dock
Production Orders is visible near the top of the right-hand command column when gameplay begins. The list scrolls within the dock and does not cover the map. A permanent PRODUCTION header button restores a hidden panel. Existing v182 layouts migrate to Docked once; subsequent manual layout changes are saved.
v182 — Dockable Production Orders
The popup is removed. Production Orders is a single live panel accessible using PRODUCTION or PANELS; choose Docked, Floating, Extra monitor, or Hidden. The v182 hidden-by-default layout has been superseded by v183; no production cycle opens a popup. Previously saved layout preferences for other panels are retained.
v181 — Production startup guard
Production orders stay hidden during the main menu, lobby, and original connection screen. The automatic production window waits for a fully initialized match and eligible production cycle. The existing manual Production button and normal in-game production rules remain unchanged.
v180 — Dock column widths and Russia map color
Drag the divider between the map and either docked sidebar to resize the entire column.
Use the dock header − / + buttons for 32-pixel steps or ↺ to reset that column.
Command buttons reflow to fit the chosen width. Widths save automatically; the map retains usable space when the window shrinks. Hidden and detached docks release their width. Floating-panel sizing, opacity, and font settings remain independent.
Russian mainland and islands use the same red palette across the international date line in classic and quadrant map modes. This is visual only; faction ownership and network protocol 219 are unchanged.
v179 — Production orders and factories
Production choices update each round or 60-second real-time cycle. In v182 use the dockable Production Orders panel; LOCATE zooms to the chosen facility.
Human commands start without factories; computer factions start with one. Build up to three live factories on controlled clear land; outside setup, a live airbase or factory is required. Factories have six HP; critical factories cannot produce, destroyed factories lose their stock.
One kit (SAM, fixed radar, or mobile radar) or repair per factory per cycle; one stored kit per factory. In setup, defensive deployments remain free within active-unit caps; thereafter they require a matching manufactured kit. Real-time setup is the first 60 seconds. Replacing destroyed defenses does not erase loss records.
Factories and their damage are synchronized with multiplayer snapshots; computer commands in the local/multiplayer simulation can produce and deploy defenses at factories. Protocol 187; everyone must upgrade.
Airbase and dock rules are unchanged, including healthy dock multi-deployment. Manufacturing follows existing logistics rules; map deployment spends a turn action.
v178 — Dark startup and compact controls
Native main window starts hidden, uses a dark background, and is revealed when the local game loads. A 15-second fallback prevents an indefinitely hidden window. No artificial startup delay or extra splash window.
Compact button spacing, readable action labels, stronger hover/pressed/focus feedback, and responsive header. Same command IDs, handlers and network protocol 175.
v177 — C.I.N.D.E.R. rebrand
Counter-ICBM Nuclear Deterrence & Engagement Response. AI: SOLOMON. The game and installer use the new brand; original gameplay and protocol 175 are retained. Internal storage keys, the app identifier and relay namespace remain unchanged to preserve settings and multiplayer interoperability.
v176 — Modern command console
Slate navy panels, aqua accents, brighter neutral text, modern cartography and matching native/floating panels. Faction and weapon colors, fog, gameplay and dock behavior are unchanged. Network protocol remains 175: v175 and v176 can play together.
v175 — close naval combat
Original Soviet submarine contacts now participate in clearance checks in every mode. Close torpedo clicks prioritize the friendly source, then the enemy contact, then the locked target. FLEET lists visible in-range naval contacts for direct lock.
v174 — submarine combat spacing
Short water-only clearance manoeuvres separate crowded submarine contacts without changing ammunition or launch rules. FLEET offers SELECT / FIRE and MOVE separately; nearby friendly sub labels use compact IDs.
v173 — submarine waterways and fighter recovery
Submarines use finer navigation on the actual map polygons, allowing narrow connected waterways with a smaller submerged clearance; surface ships keep their existing clearance. Land remains impassable, and vessel separation remains enforced.
Land fighters patrol a station for 12 seconds, then return automatically. Carrier fighters complete their existing curved circuit, do not reacquire targets on the inbound leg, and land on the live carrier. RTB/RECALL FIGHTERS recalls all airborne friendly fighters. Aircraft return to inventory on landing. Cargo stock readout reflects three cargo aircraft per surviving airbase; the independent three-outpost command cap remains. Damaged installations allow one production or repair each round, without a second-round cooldown.
v172 — dock deployment and fleet positioning
Healthy docks can deploy multiple vessels in the same round or real-time cycle. The separate live fleet caps (4 subs, 2 battleships, 2 carriers), action budget during combat, and water berth checks still apply. Damaged docks retain the limited production cycle; critical or destroyed docks cannot deploy.
During turn-based preparation, naval units can reposition within their own command's waters before marking deployment ready. This does not spend combat actions or permit attacking. A move away from a depot cancels rearming without restoring ammo.
Shorter vessel separation (18 map units, enough for the compact hull art), expanded berth search, more forgiving water clicks and automatic rerouting if a destination becomes occupied.
v171 — naval movement
Select a submarine, battleship or carrier, choose MOVE NAVAL, then click water. FLEET lets you select any live friendly vessel by name even if symbols overlap. The order stays locked to that vessel; invalid clicks can be retried.
Routes avoid both land and other vessels; nearby occupied water destinations shift to a free position. Moving obstructions can trigger a reroute without consuming another action. Hull separation, fog, ammo, and turn rules remain unchanged.
v170 — solo turn mode and logistics
Single Player: choose real time or turn based; select preparation time and actions, then your command. The local host engine manages computer commanders without networking.
Airbases and docks have six HP. The logistics dock shows available aircraft and production/repair buttons. Airbases have one production per round (or 60 seconds); healthy docks can deploy up to the fleet caps, while damaged docks allow one choice per round or 60-second cycle. Critical facilities can recover aircraft and repair but cannot deploy. Destroyed docks cannot deploy or rearm.
Airbase stock starts at six bombers, three cargo, four fighters, one AWACS, one spy plane. Cargo is recovered after the successful drop and return time. No stock is restored for aircraft lost before recovery.
v169 — sunk fleet cleanup
Sunk submarines, carriers and battleships disappear in local and remote views, including their hit zones and selection rings. Surviving damaged ships stay visible subject to fog of war. Destruction records, ammunition, deployment limits and scoring remain intact.
v168 — destroyed aircraft and city capture
Destroyed aircraft disappear from the map rather than remaining as frozen icons.
Select an operational airbase, then CAPTURE CITY. Amber rings indicate eligible enemy cities; select one to send airborne troops. After the landing, the city is marked HELD BY the occupying command. Losing the garrison releases the city. The existing three-outpost limit and turn rules are unchanged.
v167 — compact fleet-defense battleships
Battleships are 48% of their old icon size. Gun shells (1,500 in v187) and shipboard SAM ammo (6) are independent magazines, refilled at friendly depots. The ship keeps 5 HP.
Automatically engage detected hostile surface ships within the existing naval gun range, with a five-second shared manual/automatic gun cooldown. The floating SAM uses the existing SAM range and cooldown, can intercept inbound missiles and bombers, and engages hostile reconnaissance aircraft and fighters. The computer fleet uses the same rules. Automatic fire does not consume player actions, is disabled during turn preparation, and never attacks friendly units. Gunfire does not attack submarines.
All players need protocol 219 (v219).
v166 — curved carrier patrols and landing
Carrier fighters fly one rounded outbound and inbound circuit, then land at the actual moving carrier. For each leg a half-ellipse creates a smooth arc; the opposing arcs create a loop instead of retracing a straight line.
A landed fighter disappears from the airborne layer and frees its sortie slot. Start another sortie using FIGHTER; no automatic relaunch or extra ammo is granted while airborne.
Contact pursuit interrupts the curve, then the fighter resumes the appropriate leg if the contact is lost or destroyed. The original fuel, ammunition, recovery diversion and turn limits remain. Computer carriers use the same movement. See v175 for land-based patrol recovery. All multiplayer players need v175.
v164 — compact fighter and carrier graphics
Fighters are scaled to 48% and carriers to 55% of the previous icon size. Carriers have a clean tapered flight deck, minimal runway markings, and offset island. Unit labels are closer without scaling the font.
Artwork only: combat, ship movement, range, hit points, and click handling are unchanged. That graphics-only release retained protocol 163; current v175 uses protocol 175.
v163 — fighter engagement and detailed silhouettes
Fighter jets use a new swept-wing silhouette with cockpit and twin-engine details. Carriers have a tapered flight deck, runway markings, island and parked aircraft. Battleships show a shaped hull, bridge and gun turrets. Original faction colors and shared local/remote artwork are retained.
Select a friendly airbase or carrier, press FIGHTER, then click a detected enemy scout or patrol area. Fighters pursue detected moving reconnaissance aircraft and automatically engage nearby AWACS and spy planes. Their short-range sensor detects reconnaissance aircraft only; other fog-of-war rules remain unchanged.
Each detected in-range engagement removes one HP, with a 2.5-second shot cooldown, two shots per sortie, tracer and hit flash. A surviving target retains its damage. Fighters return after firing both shots or expending fuel. The shot rule is a game balance choice rather than a real-world weapon model.
v162 — carrier fighter operations
Select a friendly aircraft carrier, press FIGHTER and click a patrol location. Fighters take off from its current position; no land airbase is required. Without a selected base, the closest operational airbase or carrier is used.
Fighters return to their original moving carrier, or divert to the nearest available friendly airbase or carrier if it is destroyed. The existing fighter cap, combat mechanics and turn authorization remain unchanged.
v161 — unit hit points
Spy planes and fighters: 2 HP; AWACS and submarines: 3 HP; carriers and other ships: 4 HP; battleships: 5 HP. Each successful hit removes 1 HP, including missile and SAM hits. At 0 HP normal destruction and scoring occur.
Fighter patrols engage detected enemy spy planes and AWACS. Bombers remain vulnerable to SAMs; cargo and ships retain their existing attack rules.
Map labels show remaining/max HP. Units retain damage while resupplying; no automatic repair is added. Multiplayer target owners (or the host for computers) commit damage and synchronize remaining HP. Stale snapshots cannot restore HP.
v160 — aircraft and city occupation
The shared computer scheduler now rotates bomber sorties, AWACS, spy aircraft,
fighter patrols and airborne city occupations alongside its missile and naval
actions. The same scheduler runs in solo Classic and Quad, and on a multiplayer host.
Aircraft use finite airframes and bomber ammunition. Surviving bombers return to
a live friendly airbase before rearming. Scouts/fighters return when their
sortie fuel expires, or, for fighters, their two shots are spent.
AI carriers may launch scouting and fighter flights. Available ships may move
toward detected naval contacts or return to friendly depots when out of ammunition.
Use FIGHTER in the deploy panel or quickbar, select a live airbase or carrier first if desired,
then click a patrol location. Four fighter airframes maximum (lost aircraft count
toward that limit). Fighters can engage visible nearby reconnaissance aircraft. Aircraft reconnaissance/visibility is radar-gated.
Select a live airbase, click AIR DROP, then click an intact enemy city. The existing
cargo aircraft and parachute animation establish an outpost; a landing within
five map units of the city establishes a colored HELD marker. The city remains
held while its garrison and the city survive. Destroying the garrison releases
the city to its original command. A held city grants local construction permission.
No population transfer or automatic score bonus is applied. The original outpost
limit of three is retained.
The host counts computer sorties and naval movement against its turn action budget.
Human fighter/cargo orders require authorization in turn-based mode.
Tests use an emulated DOM and game clock, plus the existing relay mock suite. Native
Windows WebView2 and real internet multiplayer have not been tested for this version.
v159 naval combat (retained)
Select your submarine, a visible enemy submarine, then click to fire a conventional torpedo. Silo nuclear strikes against enemy submarines are still legal. Nuclear submarine strikes against submarines are blocked. Submarines can also torpedo enemy surface ships.
PLACE BATTLESHIP or PLACE CARRIER, then click a friendly anchor depot. Each type is limited to two deployments per command; ships use separate offshore berths and the same water-only routing as subs.
Select a ship, then click empty water to move or an enemy surface ship and click again to attack. Battleships fire conventional gun rounds; carriers send aircraft sorties. Weapon ammo: 6 torpedoes/sub, 8 gun shots/battleship, 6 sorties/carrier. Click a friendly depot to rearm. Ships and torpedoes do not spend nuclear warheads. Each conventional shot costs one turn action. Naval contacts need radar/sonar as applicable.
Conventional hits sink ships that remain close to the last aim point. Carrier sorties are abstract one-way combat animations, not independently controlled aircraft. The carrier is a mobile reconnaissance source, not a substitute for a land airbase. Computer opponents in hosted games receive ships where there are free berths and may fire when targets are in range.
The new messages and ship types require network build 159 on all players. Automated tests do not replace a real Windows/Internet playtest.
v158 map camera
The full-world FIT camera is locked vertically at y=0. Horizontal scrolling and wrap are unchanged. Zoom in to pan vertically again; zooming out to FIT recenters vertically. The north/south buttons are disabled at FIT.
v157 compact placement icons
Ground installation artwork is 35% smaller in each dimension: SAMs, radars (including mobile), airstrips, silos, reactors and airborne outposts. Radar coverage, selection radii, build permissions and gameplay are unchanged. The current network protocol is 159.
v156 airborne outposts and territorial construction
Select an operational owned airbase (or allow the nearest live one), click AIR DROP in the map toolbar or Deploy Units, then click opposing land. No operational owned airbase means no transport launch. The selected base is checked again when a turn action is confirmed.
A new original cargo-plane symbol flies from its airbase, five miniature parachute graphics descend, then a fixed outpost and dashed construction boundary appear. Normal installations are not permitted during flight or parachute descent.
Build fixed/mobile radar, SAM/AA, airbases, and reactors on your own game territory or on land within an operational outpost's 24-unit radius. Classic follows its existing game-territory split, including Soviet land across the date line; quadrant mode follows independent command territories. Submarines still use friendly anchors.
Each command has a maximum of three outpost missions (including lost missions), with one transport airborne at a time. In turn mode an airdrop is one scout action, available during the command's combat turn rather than preparation.
Transport/outpost state is part of the owner unit snapshots; other players see contacts subject to radar fog, and normal targeting can destroy them. Computer commanders may target them but do not initiate their own air drops. Cargo planes do not yet participate in automatic SAM interception. Loss of an outpost revokes construction authority; existing installations remain under their owner's control.
Deployment validation is in the placement functions themselves; moving SAM/mobile radar cannot bypass controlled-land validation. Player-built airbases in forward areas are valid launchers. Player-built reactors are now included in unit snapshots.
Automated tests exercise the actual placement functions, all flight/drop/outpost transitions, live-airbase requirements, turn gating, limits, destruction, resets, and owner snapshot state. A real Windows WebView2 render and live internet session have not been tested. Multiplayer uses protocol 219 (v219 required).
v155 submarine movement and map contacts
Select a submarine and use MOVE SUB in the map toolbar, then click water. This cancels the locked target, not the selected submarine. Invalid destinations leave movement mode active; Esc cancels.
A water-only destination too close to the shore may adjust slightly offshore. Land destinations and occupied positions remain prohibited. The finer, wrap-aware route planner checks coastline edges and keeps the complete submarine hull in water. The submarine silhouette is 25% smaller to match the tighter coastline clearance.
Duplicate SAM and reactor red-dot indicators are removed, leaving their actual icons and the existing live reconnaissance fog.
Multiplayer uses protocol 219; v219 is required.
v154 cartography and explosion visuals
Original and wrapped map pieces use the same explicit color palette, including the Russian antimeridian polygons. Quadrant colors remain geographic in four-command games.
The compact original mushroom cloud has glowing billowing lobes, a shaded rising column and a fading dust base. Its maximum width is about one-third of the former expanded cloud. Blast and fallout calculations, scores and game rules are unchanged.
These visuals are retained in v157.
v153 map navigation and scoring
Drag with the left, right or middle mouse button; short left-clicks still select, place and fire. The wheel scrolls vertically, Shift+wheel scrolls horizontally, Ctrl+wheel zooms at the cursor, and arrow buttons/keys pan the map. PAN ON makes left drags navigation-only. FIT resets the view. With WRAP ON the full-width world can scroll continuously; vertical panning is locked at FIT and available when zoomed.
Interrupted drags recover automatically. Repeated layer reordering, stationary submarine checks and automatic reload searches are reduced to keep the map responsive.
The header shows your command's live points and rank. The same score feeds the force-status scoreboard, status command and final results. Existing quadrant destruction values are retained (120–450 points); the losing command loses 70% of the asset value. Friendly destruction is penalized; every deduction stops at zero, with no score debt. Misses and partially damaged silos do not earn points. Classic now uses the same rule as quadrant play rather than the old survival/miscellaneous bonuses.
At full extinction or stalemate the highest score wins, including computer commands; equal highest scores are a tie. The host sends the final standings to every client. All multiplayer players must use protocol 219 (v219 required).
v151 submarine fixes (retained)
Explicit transparent SVG paint, bright hull outlines and invisible click targets in both map themes.
Entire submarine footprint must be in water, with a 24-unit center separation; this uses the source map polygons, not a browser hit test.
Deploy at an anchor; safe berths are selected outside its marker. Local and classic computer submarines stop before land or a blocked route, and return to separate water berths to reload.
Multiplayer collision checks use the most recently received positions; remote updates can be delayed.
v150 readability and deployment
Clean Segoe UI typography and a legible terminal font in all main and native docks. Font scaling and transparency remain available.
Missile and queued/armed aim lines take the shorter horizontal route on the stylized map; travel times, damage rules and stockpiles are unchanged.
New submarines deploy in free water berths beside the selected anchor (one berth per submarine). If no berth is free, use another depot or move a sub. Computer-quadrant starting boats also use spaced berths.
Use the same current build in multiplayer for consistent flight geometry.
v149 continuous strategic map
Drag left/right across the date line indefinitely; vertical bounds stay fixed. WRAP ON/OFF restores a fixed camera if desired.
Strategic Vector or Classic C.I.N.D.E.R. map theme in Settings, plus grid, geographic labels, sensor range rings and city label toggles. The theme and controls are saved locally.
All map copies reference the same live SVG layers. Sensor fog and gameplay state remain authoritative; clicks are normalized back to the original map.
Quadrant boundaries now follow the actual map as it moves; existing coordinates, combat, flight timing and range calculations are unchanged. This is a camera and display upgrade, not a new geographic projection or geodesic simulation.
v148 installer reliability (packaging only)
The current version uses protocol 219; all players must use v219. The Windows NSIS installer now embeds the offline Evergreen WebView2 installer with visible progress when needed. The build PC still needs internet to fetch dependencies and the offline redistributable; the resulting installer does not require a WebView2 download on the player's PC. The large setup file is expected. No signing certificate is included.
Build once on Windows 10/11 (x64)
Install the developer prerequisites (players do not need these):
Visual Studio Build Tools — Desktop development with C++, MSVC x64, Windows SDK: https://visualstudio.microsoft.com/visual-cpp-build-tools/
Rust MSVC toolchain: https://rustup.rs/
Node.js LTS: https://nodejs.org/
WebView2 Runtime for running and testing the game: https://developer.microsoft.com/microsoft-edge/webview2/
Restart PowerShell, extract this source ZIP, then open PowerShell inside the extracted CINDER-Desktop-v219 folder. Run:
```powershell
rustup default stable-x86_64-pc-windows-msvc
powershell -NoProfile -ExecutionPolicy Bypass -File .\Build-Windows.ps1
```
The execution policy applies only to this PowerShell process. Build only trusted source.
A successful build creates a new timestamped folder under release, containing:
CINDER_2.19.0_x64-setup.exe — normal offline setup, recommended; much larger than v147.
CINDER.exe — direct executable; requires WebView2 already installed.
CINDER-v219-Portable-x64.zip — game EXE plus user guides and diagnostics, no CINDER setup.
SHA256SUMS.txt — checksums to confirm transferred files match the originals.
INSTALL-README.txt, PLAYER-README.txt, Diagnose-Install.ps1.
The script logs the build in build-logs, checks the expected PE artifacts, and publishes only after success. It does not distribute old or partially generated installers after a failed bundling step. If only setup bundling fails, try the same build command with -ExeOnly appended to produce the portable ZIP without the offline installer. This portable release still requires the installed WebView2 Runtime.
Optional trusted Windows code signing
Obtain a legitimate code-signing certificate and install/access it in the Windows CurrentUser Personal certificate store. Use your provider's RFC 3161 timestamp URL. Then run:
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Build-Windows.ps1 -CertificateThumbprint "YOUR_40_HEX_THUMBPRINT" -TimestampUrl "https://YOUR_PROVIDER_TIMESTAMP_URL"
```
The script uses Tauri's certificate signing configuration and verifies Authenticode on both outputs before publishing. Provider or hardware-token/cloud-signing setups may require additional configuration; follow your provider's instructions. Signing cannot be performed without your actual certificate and does not guarantee SmartScreen reputation. Never distribute private keys or tokens.
Release testing on a second Windows PC
Compare hashes; install from Downloads on a clean supported Windows x64 machine.
Test offline with WebView2 missing where feasible (use a clean test VM, do not remove the runtime from an existing PC).
Test the portable EXE on a machine with WebView2 installed.
If setup hangs, use the read-only Diagnose-Install.ps1 beside the setup and send the reviewed report.
Test v187 multiplayer and player chat.
Do not distribute the source ZIP to players. Existing missile, sensor, fog, panel, chat and turn rules are unchanged.
v147 fixes
Combat damage shows the firing quadrant: NORTHCOM, EASTCOM, SOUTHCOM or OCEANCOM. Classic nation labels are retained.
Remote SSBNs use outlined submarine symbols; local SSBNs use explicit paint and no layer-wide tint filter. Coverage stays transparent and fog rules are unchanged.
v146 multiplayer player chat
Chat in the existing lobby or click CHAT in the game header to open a movable panel.
Select ALL CHAT or DIRECT — player / faction. Send with Enter or SEND.
Use PANELS > PLAYER CHAT to dock, float, hide, or detach to another monitor. The same font and transparency controls apply.
Only connected human players appear in the recipient list; offline games need no relay and no chat connection.
Chat history is temporary and shared across your own lobby and game; messages do not cost turn actions. New messages show in unread counts without switching your selected recipient.
Direct messages are routed only to sender and recipient in the game UI, but are not end-to-end encrypted. The host and relay infrastructure can access messages; do not send sensitive information.
All players need network protocol 219 (v219 required). All players should use v219.
v145 inventory and population statistics
Historical v145/v146 changes; use the current protocol 219.
In the fictional game economy a command's initial missile inventory is distributed between its operational silos and loaded submarines. Silo launches consume their own assigned inventory. Destroyed silos and subs lose remaining assigned ammunition, and reloads/new subs transfer ammunition from surviving silo inventory rather than creating it. Bombers retain their separate ammunition/airframe rules.
Each report shows remaining stock, silo stock, submarine loads, missiles fired and missiles lost. Initial = remaining + fired + lost. Remote totals come from the owning player's game (the host for computer commands). Location fog is unchanged; visible forces are distinguished from inventory reports.
Population losses are bounded by regional starting population. Direct losses, fallout losses and infrastructure crisis losses reconcile to total casualties. Regional supply metrics are game abstractions, not real-world forecasts. World supply uses a starting-population-weighted average, not the sum of regional percentages. National rows are hidden in four-command games.
Infrastructure crisis is applied once per completed turn round, or every 15 seconds of real-time play when capacity/contamination reaches the fictional crisis threshold. The host determines the population board online. Real-time stalemate waits for an ongoing crisis; turn mode still permits stalemate when no legal moves remain.
Classic solo USSR uses an offline computer opponent with USA units, rather than treating the player's built-in silo inventory as the AI's stock.
Existing map controls, fog, dock styling, five-hit silo durability, action and salvo rules are preserved. Existing points/kill scoring is not redesigned.
The source checks exercise inventory conservation, hit-loss accounting, reload conservation, region population cap, one crisis update per round, and mocked relay/turn regressions. This package is not a compiled EXE and has not been tested in Windows WebView2 or on live internet relays.
v144 Force Status layout correction
The faction names and numerical values in both quadrant grids now have content-sized columns with spacing. Narrow docks scroll horizontally rather than overlapping text. Native floating windows preserve horizontal scroll as the live statistics update. This is a presentation-only change; the v143 map and existing gameplay are unchanged.
v143 map color correction
The Soviet-era map geometry for Russia's far northeastern tip on the
left (western) edge, the mainland and detached Russian island polygons
is explicitly colored red on every redraw. The world geography, faction
ownership rules, placement, fog and networking have not been changed.
v142 offline hosting (same lobby)
Select Internet / LAN Multiplayer, choose Classic or 4-player Quadrant War
and the battle format, then click HOST ROOM as usual. If Windows reports no
network, the room opens immediately without loading MQTT. If connected but
all public relays fail, the same room opens locally after the connection
attempt. The room code reads LOCAL ONLY; online clients cannot join it.
Choose your faction, set every other faction to COMPUTER, press READY,
then START GAME. Quad mode has four total commands (one human, three AI).
The turn-based preparation, dice and clockwise turn rules remain available.
To force a local room even while connected, select OFFLINE under the existing
Relay Settings. To retry Internet, use AUTOMATIC and HOST ROOM again before
starting. JOIN always requires a live remote room, never creates a local one.
v141 multiplayer relay diagnostics
Open Internet / LAN Multiplayer, then Relay Settings / Connection Test. The
default is still the original three public relays. Test Selected Relays checks
MQTT connection and subscription acknowledgement. Failed connections show
the specific endpoint and a sanitized reason. Wait up to 20 seconds.
Public relays are shared test services, not guaranteed production infrastructure.
If your network blocks the public relay ports, try an authorized alternate
network (for example your home network). Do not disable security software.
Alternatively, the optional Private Relay mode connects to flespi over
secure WebSockets on standard HTTPS port 443. It requires an account:
https://flespi.com/mqtt-broker
Create restricted MQTT ACL tokens under the SAME account, authorized only
to publish and subscribe to woprjoshua/v96/#. Use separate revocable tokens
for each player; never use the master/account administration token. Enter
the token locally in the masked box before hosting or joining. All players
using this mode need v141 and tokens for the same account. Tokens are not
saved or sent to other players. Check the provider's current usage limits.
This endpoint still requires the network to allow it.
Public mode remains compatible with build 135 games; use the same game version
for best results.
v140 drag-to-pan map
Scroll up to zoom into the area of interest, then hold the left mouse button and drag the map in any direction within world bounds. A six-pixel movement separates a pan from a short click; dragging does not select, place, move a unit or fire, even while a weapon is armed. Right and middle drag, two-finger gestures and FIT remain available. At FIT the full world is already visible, so zoom in before panning.
v139 steady map
Combat screen effects now default to Steady map. Full-screen blue/amber flashes, whole-screen shake and animated screen tint are suppressed; localized explosions, sounds, radar sweeps and the fog rules continue normally. Display Settings → Combat screen effects restores the cinematic effects if desired; this setting is remembered.
v138 fog of war fix
All enemy unit graphics and their separate hit markers are bound to their actual game object and evaluated before insertion. A single recon controller keeps visibility synchronized with living sensor coverage, including late-created multiplayer or world reactor layers. No change to sensor ranges or deployment rules.
v137 aircraft visibility fix
AWACS and spy planes have light silhouettes, white outlines and readable labels, including pastel faction colors in quadrant mode. SVG colors are set directly rather than relying on runtime style injection or a group color filter.
v136 radar coverage fix
Submarine, AWACS and spy-plane coverage now uses transparent dashed SVG outlines in a separate layer behind the map symbols. The submarine radar range and detection logic are unchanged.
Customize the command center
Start a game and click PANELS in the original top header.
Docked uses the original location and graphics.
Floating opens a draggable, resizable panel over the original map.
Extra monitor opens a separate native desktop window. Drag it to another monitor; its controls act on the original running game, not a second simulation.
Hidden removes the panel from view until you need it.
Each panel has its own TRANSPARENCY ON/OFF, opacity (10–100%) and FONT scale (75–175%). Turning transparency off retains the selected opacity; the default is fully opaque. Font scaling adjusts panel content, not the map.
A native window can be pinned above other windows, docked or hidden from its own toolbar.
If all panels from a side column are removed, the map expands into that space.
MAP ONLY hides managed panels; RESTORE v133 puts them all back and resets their opacity and font scale.
FULL SCREEN toggles desktop fullscreen. Window positions, sizes, visibility, font scale, transparency and opacity are saved locally. If a monitor is unplugged, a native window whose saved position is outside all remaining monitors centers instead.
Turn control is only meaningful during a turn-based match; quadrant score panels are only meaningful in quad mode. Existing map placement, quickbar, zoom and F/C/G controls remain.
Native buttons, roster selections and terminal submissions are forwarded to the original game through restricted local IPC. The main game remains the only state authority. Native windows close when the game is no longer active; they can be reopened from the Panels menu. Multiplayer uses network build 135. Versions v135–v143 use network build 135. In Classic 2-player hosting, claim your side, click COMPUTER on the other side, then READY and START GAME. This works in real-time and turn-based rooms. The host runs the computer. EXIT GAME in the menu and in-game header closes the whole desktop application after a second confirmation click; MENU still returns to the lobby.
Protection and distribution
Tauri bundles frontend assets into the native release app.
The existing compiled WebAssembly combat, fallout and AI rules are used directly. The desktop edition no longer carries their readable JavaScript fallback. It reports an engine load failure instead.
Native Rust manages detached windows and their local communication. Release builds strip symbols and enable link-time optimization.
No remote executable scripts are required for multiplayer: the same MQTT browser library is bundled locally by the build, and the CSP limits outbound relay connections.
The standalone HTML source and the build project are not the products you send to customers.
This is not piracy-proof. The frontend still renders through WebView2, and assets and compiled modules may be extracted or reverse-engineered.
License activation, authenticated dedicated multiplayer servers, signing and the full native Rust simulation migration are not implemented in this shell. A signing certificate and a license service would be separate release work. Do not ship an unsigned test build as a commercial release; Windows SmartScreen may warn.
Validation status
Source-level checks run here:
All game and desktop JavaScript parses.
JSON configurations parse.
Original map SVG and image data remain byte-identical.
6,840 representative calls to the original v133 and desktop compiled-engine wrappers returned identical results.
Panel hide/float/dock/opacity/transparency/font/reset logic passed a mocked-DOM test.
Classic AI slot handling, target selection, warhead consumption and turn salvos checked with isolated logic tests.
v133 turn/readiness/fog/force-cap code remains present.
Not yet tested here: actual Rust compilation, Windows WebView2 native transparency/resize behavior, full live browser interaction, installer execution, and public internet multiplayer. This environment has Node but no Rust/MSVC compiler, Windows WebView2 or working test browser. Build and play-test on Windows first. Native transparency can vary with Windows/WebView2; use the in-game floating mode if native opacity is not supported properly on a machine.
The original v133 HTML is unchanged in your saved files. This project is a separate edition.
