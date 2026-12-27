==============================================================================
                         C.I.N.D.E.R. — SOLOMON
                     DESKTOP v224 | PLAYER README
                        ICKULUS Software, LLC
==============================================================================

Counter-ICBM Nuclear Deterrence & Engagement Response (C.I.N.D.E.R.) is an original Cold War-themed strategy simulation. Command your
forces in a real-time or turn-based match, deploy units, manage detection and
defense systems, and monitor the consequences of the conflict.

This guide is for PLAYERS, not developers. You do not need to compile the game,
install Node.js or Rust, run npm start, or set up a localhost server.

CONTENTS
  1. Installing and starting the game
  2. Quick start: solo or multiplayer
  3. Hosting and joining an internet game
  4. Turn-based play
  5. Map navigation and basic controls
  6. Deploying and operating units
  7. Sensors and fog of war
  8. Floating panels and multiple monitors
  9. Statistics, ammunition and game endings
 10. Keyboard shortcuts
 11. Troubleshooting and exiting the game
 12. Multiplayer player chat


1. INSTALLING AND STARTING THE GAME
==============================================================================

WINDOWS INSTALLER

  The setup EXE and the portable ZIP both include everything the game needs.
  See INSTALL-README.txt for integrity checks and installation diagnostics.

  1. Locate the v224 Windows setup executable, normally named
     CINDER_2.24.0_x64-setup.exe. The exact filename may vary.
  2. Double-click the setup executable.
  3. Follow the installation prompts.
  4. Launch C.I.N.D.E.R. from the Windows Start menu or desktop shortcut, if one
     was created.
  5. Confirm that the main menu displays SOLOMON v224 Desktop.

If you received the portable ZIP instead, extract the whole ZIP, then run
CINDER.exe from the extracted folder. Keep the WebView2 folder beside it.

The game uses Microsoft WebView2, which most Windows 10 and 11 PCs already have.
If yours does not, the game installs its own included copy when you click OK.
You do not need to download anything.

For developers distributing the installer: the build normally copies its
products to release\. The original NSIS setup file can also be found under
src-tauri\target\release\bundle\nsis\ in the build project. Players need
the installer, not the source project or its build tools.

An unsigned build may show a Windows reputation warning. Verify that the file
came from your trusted distributor before running it; do not disable security
software. Use an installer that was successfully built and tested on Windows.


2. QUICK START: SOLO OR MULTIPLAYER
==============================================================================

At the main menu, enter a CALLSIGN (your displayed player name), then select
GAME MODE:

  2 PLAYER CLASSIC — USA / NATO vs USSR / WARSAW PACT
      Two opposing sides.

  4 PLAYER QUADRANT WAR — four independent regional commands
      NORTHCOM  (NW / Northwest)  — Blue
      EASTCOM   (NE / Northeast)  — Red
      SOUTHCOM  (SW / Southwest)  — Yellow
      OCEANCOM  (SE / Southeast)  — Purple

QUICK SOLO GAME (REAL TIME)

  1. Select your game mode.
  2. Click SINGLE PLAYER.
  3. Choose PLAY AS your preferred side or command.
  4. The computer controls the opponent in Classic or the three other
     commands in Quadrant War.

SOLO WITH YOUR OWN MATCH SETTINGS (NO INTERNET REQUIRED)

Use the SAME hosting lobby as online play, including for a turn-based solo game
or when you want to configure the computer slots yourself:

  1. Select the game mode and click INTERNET / LAN MULTIPLAYER.
  2. Choose REAL TIME or TURN BASED under HOST BATTLE FORMAT.
  3. For turn-based play, set the preparation minutes and actions per turn.
  4. Open RELAY SETTINGS / CONNECTION TEST.
  5. Select OFFLINE — COMPUTER OPPONENTS ONLY.
  6. Click HOST ROOM. The room code will read LOCAL ONLY.
  7. Click JOIN SLOT on your preferred side.
  8. Click COMPUTER on every other empty slot.
  9. Click READY, then START GAME.

Classic has two slots: one human and one computer for solo play. Quadrant War
has four slots: one human and three computers for solo play. It does not
require four human players.

AUTOMATIC connection mode can also fall back to the local room if the computer
is offline or the public relays are unavailable. Choose OFFLINE explicitly to
skip the internet connection checks. Remote players cannot join LOCAL ONLY.


3. HOSTING AND JOINING AN INTERNET GAME
==============================================================================

IMPORTANT: All players must run v224 (network protocol 224). Internet multiplayer
requires working internet access on the participating computers. No IP address,
manual Node server, or router port forwarding is normally necessary.

HOST INSTRUCTIONS

  1. Enter your callsign and choose Classic or Quadrant War.
  2. Click INTERNET / LAN MULTIPLAYER.
  3. Select REAL TIME or TURN BASED and configure the match.
  4. Leave the connection method set to AUTOMATIC — INTERNET OR OFFLINE.
  5. Click HOST ROOM and wait for a room code.
  6. Copy or send the displayed room code to your friends.
     If it says LOCAL ONLY, the room cannot accept internet clients.
  7. Click JOIN SLOT on the side you want to command.
  8. Wait for the other human players to join.
  9. If any slots will be controlled by the computer, click COMPUTER on those
     empty slots. REMOVE COMPUTER releases an AI slot for a human player.
 10. Every human must claim a distinct slot and click READY.
 11. Click START GAME once all required slots are filled and ready.

A four-command game can run with two humans plus two computers, three humans
plus one computer, or any other valid mix of humans and computers. Every slot
must be filled. Computers are ready automatically.

JOINING PLAYER INSTRUCTIONS

  1. Open C.I.N.D.E.R. v224 on your own computer.
  2. Enter your callsign and click INTERNET / LAN MULTIPLAYER.
  3. Ensure the connection method is not OFFLINE.
  4. Enter the host's code in ROOM CODE and click JOIN (not HOST ROOM).
  5. Wait for TEAM / QUADRANT PICKER to appear. If necessary, scroll the lobby.
  6. Click JOIN SLOT on an available side and then click READY.
  7. Wait for the match to start.

The host's application runs the computer opponents. Keep it open and running
throughout the match. The lobby is not a persistent dedicated server. If the
host exits or loses the connection, the match may be interrupted.

LEAVE ROOM returns you to the main menu. If a join attempt fails, use LEAVE
ROOM when available, or return to the menu/restart the application and retry.

OPTIONAL PRIVATE RELAY

If public relays are unavailable, the administrator may configure PRIVATE RELAY
using the existing relay settings. All participants must be able to reach the
same relay account and use their own restricted MQTT access tokens. Do not
share master/admin tokens, and do not enter unrelated account passwords. This
option is not needed for ordinary automatic hosting or offline play.


4. TURN-BASED PLAY
==============================================================================

To select turn-based play, use HOST ROOM even if you will play alone.
The host can set:

    Preparation time:  1 to 30 minutes (default: 5)
    Actions per turn:  1 to 12        (default: 5)

PHASE 1 — INITIATIVE

After START GAME, each human clicks ROLL D20 in the TURN CONTROL panel.
The computer commands roll automatically. The highest roll goes first, with
high ties resolved by the game. In Quadrant War, subsequent turns proceed
clockwise: NORTHCOM -> EASTCOM -> OCEANCOM -> SOUTHCOM -> repeat, beginning
at the command that won initiative.

PHASE 2 — PREPARATION

All commands can prepare simultaneously. During the countdown, use the PLACE
buttons to deploy your starting units. Offensive actions are locked.

  - Each human must successfully place at least one unit before the
    DEPLOYMENT READY button is enabled.
  - Click DEPLOYMENT READY when finished.
  - Click RESUME DEPLOYMENT if you need to make additional placements before
    play begins.
  - Combat starts only after the preparation timer has elapsed AND all
    deployments are marked ready. The first player cannot fire early.

PHASE 3 — ACTIVE TURNS

The TURN CONTROL panel shows the round, whose turn it is, and the remaining
actions. Wait until it says YOUR TURN before issuing turn-controlled orders.
Select and perform actions using the map or command buttons.

Missile launch rules:
  - The first launch from a silo consumes one action.
  - That same silo may fire up to five missiles total during the turn,
    subject to its available ammunition.
  - The first launch from a sub consumes one action.
  - That same sub may fire up to two missiles total during the turn,
    subject to its loaded ammunition.
  - Each additional launcher consumes a separate action the first time it
    fires. Limits refresh at the next turn for that command; ammunition
    itself does not regenerate automatically.
  - Other turn-controlled deployment, movement, sortie and reload orders
    also consume actions.

Read the status messages if an action is refused. Wait for the host to confirm
an action before clicking again. The action counter is the controlling limit.

Click END TURN when you are finished. The game allows outstanding combat to
resolve and then passes control. Automatic defensive activity continues
during resolution. In real-time mode there is no turn order or action budget.

If a turn-control button is missing, open PANELS and restore TURN CONTROL to
Docked or Floating. It only appears during a turn-based match.


5. MAP NAVIGATION AND BASIC CONTROLS
==============================================================================

v151 SUBMARINES (RETAINED)
  Click a friendly anchor to deploy; the game finds a separate offshore berth.
  The whole hull must clear the shore. A move to land or an occupied
  destination is rejected. A boat stops if its route becomes obstructed.
  Reloading uses safe offshore berths; one boat can reload per anchor.

v175 MAP
  Russian coastline colors now match across the date line. Nuclear impacts
  use compact, layered mushroom clouds; the combat and fallout rules are unchanged.
  Command text uses a cleaner typeface; dock font sliders still work.
  Select your own silo or sub as before. Missile tracks and aim guides use
  the shorter horizontal route across the map, including the world seam.
  New subs deploy in separate free water berths beside the clicked anchor.
  If the area is full, move a boat or select another depot.

  Drag horizontally past either world edge to continue around the globe.
  WRAP ON/OFF near FIT toggles continuous horizontal scrolling. Vertical
  motion is locked at FIT and unlocks when zoomed in. Wheel scrolls vertically when zoomed,
  Shift+wheel scrolls horizontally and Ctrl+wheel zooms around the cursor.
  Use the arrow buttons or keyboard arrows to pan; north/south are disabled at FIT. PAN ON makes
  left-drag navigation-only; switch it OFF for unit selection and firing.
  If a drag is interrupted, press again to resume. FIT resets the camera.
  Open SETTINGS > Map theme to switch between Strategic Vector and
  Classic C.I.N.D.E.R. You can also show or hide grid lines, geographic
  labels, sensor range rings, and extra city labels at close zoom.
  Quadrant guides travel with the map. Repeated views of units are not
  extra units: select, place and fire as usual. The game's existing
  combat distances, flight paths and radar rules are unchanged.


  - Ctrl+mouse wheel: zoom in/out around the pointer.
  - Left-click: select a unit, target, or placement point.
  - Hold the left mouse button and drag: pan the zoomed map.
    A short click is not a drag; a drag does not issue a combat or placement
    command. With wrap enabled you can pan horizontally at FIT; zoom in for vertical panning and
    more precise selection. In fixed mode, zoom in before panning.
  - Right/middle mouse drag: alternative map panning.
  - MAP + / MAP -: zoom controls.
  - FIT: reset to the full-world view.
  - ESC: cancel current selection, placement, or queued fire controls.

SELECT / TARGET / EXECUTE

The game's fire-control interface uses three short left clicks:

  1. Select a friendly operational launcher (silo, sub or air base).
  2. Select an available opposing target on the map.
  3. Click the map again to confirm the selected command.

Check the selected source and target indicators before confirming. The source
normally stays selected after execution. ESC clears the current selection.
Alternatively, use the matching LAUNCH, SUB LAUNCH or BOMBERS control.

The first launch can trigger a temporary DEFCON launch lock. During that
period the interface shows the countdown and may queue eligible shots until
the lock ends. ESC clears queued shots. Do not keep clicking if the terminal
reports a refused action, lost contact or depleted ammunition.

The map quickbar provides frequently used controls. The command sidebar also
contains the full groups of offense, deployment, sensors and system controls.


6. DEPLOYING AND OPERATING UNITS
==============================================================================

Click the relevant PLACE button, then the desired valid map location. The
mode/status line explains what the next click will do. Scroll or zoom in for
precise placement. Press ESC if you want to cancel placement.

UNIT                  CONTROL / BASIC USE
--------------------  -------------------------------------------------------
Fixed radar           PLACE RADAR, then friendly land.
SAM / AA              PLACE SAM/AA, then friendly land. Batteries engage
                      detected threats automatically, subject to ammunition.
Air base / airstrip   PLACE AIRSTRIP, then friendly land.
Submarine             PLACE SUB, then a friendly anchor-marked refill depot.
Mobile radar          MOBILE RADAR +, then friendly land.
Reactor               Where the reactor placement control is available,
                      select it and choose valid land. Reactors are vulnerable
                      infrastructure, not missile launchers.
Existing silos        Starting installations include assigned warheads.
                      Select a silo to view its available inventory.

Fixed deployments require controlled territory in classic and four-command
play. Your starting territory allows normal construction, but installations
in opposing territory require a living airborne outpost. SAMs and mobile
radar must remain on controlled land when moving. Existing unit caps apply.

COMPACT PLACEMENT SYMBOLS (v157)
Ground installations are 35% smaller visually; range rings and click areas are unchanged.

NAVAL COMBAT (v167)
  - Select your sub, select an enemy submarine, click again: TORPEDO.
    Silo nukes can still target enemy subs. Sub nukes cannot.
  - Deploy battleships/carriers at friendly anchors. 2 of each are available.
  - Select a ship then click water to move, or select an enemy surface ship
    and click to fire a conventional round/carrier aircraft sortie.
  - Each sub has 6 torpedoes, battleships have 1,500 shells (100 per salvo), carriers 6 sorties.
    Select a friendly anchor for reload. No nuclear stockpile is consumed.
    Naval attacks consume one turn action; deploy during preparation or your turn
    using the same ready rules as other units. all players must use v219.

AIRBORNE OUTPOSTS (v156)
  1. Select your operational airbase on the map (optional: otherwise the
     nearest available base is used).
  2. Press AIR DROP for an outpost, or CAPTURE CITY to select an enemy city
     highlighted with an amber ring, in the map toolbar or Deploy Units dock.
  3. AIR DROP: click any land, with or without a city. It never takes a city.
     CAPTURE CITY: click the highlighted city. Watch the cargo aircraft travel to the destination,
     followed by five parachute graphics descending.
  4. Wait until OUTPOST appears with a dashed boundary. Within that boundary
     on land, construct a local factory first, then use its production to build
     radar, mobile radar, SAM/AA, airbases or reactors.
  - No airbase means NO transport launch. No outpost means NO construction
    in enemy territory. The boundary covers a local area, not the quadrant.
  - Three missions per command, including losses; one mission in flight.
    In turn-based mode an air drop costs one action during your combat turn,
    not during preparation. It does not spend bomber ammunition.
  - Transports and outposts are targetable when detected. Losing the outpost
    blocks new building there; existing installations remain operational.
    Computer commanders can attack outposts but do not create their own.
    Automatic SAM interception of cargo aircraft is not included yet.
  - Submarine deployment still requires a friendly refill-depot anchor.

Movement:
  - Select a submarine, battleship or carrier, press MOVE NAVAL on the map toolbar, then click water.
    This clears the current target and cannot fire a missile. ESC cancels.
    A near-shore water click may adjust slightly offshore; land is refused.
    Submarines stay separated and navigate across the date line.
  - Without MOVE NAVAL, a selected launcher can still target and fire as before.
  - Military sites use their own map icons; duplicate SAM/reactor dots are gone.
  - Select a friendly SAM, use MOVE SAM, then choose valid land.
  - Click MOVE RADAR, select an MR marker, then choose a friendly land
    destination.
  - Aircraft: select the airplane and click a new destination.

REFILL AND RECOVERY

  - Anchors mark submarine refill depots. Select a friendly submarine and use
    REARM FLEET, or direct it to an available friendly anchor. Wait for its
    reload to finish. Reloading is subject to surviving missile inventory.
  - Bombers return to their air bases and become available again when the
    return flight completes. Lost aircraft do not perform a return flight.
  - AWACS and spy planes can land: select the airborne aircraft and click a
    friendly operational air base. A landed aircraft releases its inventory
    slot for a later sortie; a shot-down airframe is permanently lost.

DEFAULT FORCE LIMITS (PLAYER-DEPLOYED INVENTORY)

    Fixed radars             5
    Mobile ground radars     4
    Submarines               4 (up to 20 loaded missiles each)
    Airstrips                8 (six bomber airframes per new airstrip)
    SAM batteries            8 (six interceptors per new battery)
    AWACS                    6 airframes
    Spy planes               3 airframes
    Extra built reactors     3
    Satellite / ELINT / SOSUS 1 toggle/system each

These caps include applicable starting, deployed and lost or committed units.
Built-in map installations and computer starting forces can differ from the
player deployment limits. Watch FORCE STATUS to see the available inventory.
A silo's per-turn salvo cap is separate from its total stored warheads.


7. SENSORS AND FOG OF WAR
==============================================================================

Enemy units and installations may not be visible or selectable without current
sensor contact. This is intentional. A contact can disappear again when its
sensor coverage is lost. Your own units and the neutral map remain visible.

The SENSOR NETWORK control group, or SENSORS on the map quickbar, opens the
additional reconnaissance options. Toggle systems are optional and can be
switched OFF at any time.

  FIXED RADAR
      Stationary coverage. The game displays a coverage circle. Radar can
      establish tracks and trigger automatic defense where available.

  MOBILE RADAR
      Deploy using MOBILE RADAR +. Reposition using MOVE RADAR. It provides
      detection coverage from its current location.

  SUBMARINE RADAR
      A submarine carries a mobile detection circle that follows it as it
      moves. The circle is a game display, not an obstacle.

  AWACS — Airborne Warning and Control System
      Provides airborne radar coverage. Select an air base first to choose
      its takeoff location. Click AWACS (or press W), then choose the orbit
      point on the map. If no air base is selected, the nearest live base is
      used. Click the airplane to reposition or return it to a base.

  SPY PLANE
      Reconnaissance aircraft, not a missile-interception aircraft. Select an
      air base, click SPY PLANE and then choose the destination. Move or land
      it in the same way as AWACS.

  SATELLITE
      Gives a launch-detection notice. It does not create a precise radar
      track and does not automatically intercept missiles by itself.

  ELINT — Electronic Intelligence
      Optional passive reconnaissance. With ELINT ON, the game can identify
      radar and SAM contacts in the vicinity of your active mobile scouts.
      It can be left OFF if you do not wish to use it.

  SOSUS — Sound Surveillance System
      Optional underwater listening mechanic. With SOSUS ON, the game can
      reveal enemy submarines near friendly listening units and stations.
      It does not replace air-defense radar.

Aircraft can be lost during play. Returning to a base ends their airborne
coverage. Enemy contacts that are no longer covered can become hidden again.
The force and warhead reports may contain aggregate figures even when the
actual enemy locations are not visible. Visible force counts are not complete
enemy reconnaissance inventories.


8. FLOATING PANELS AND MULTIPLE MONITORS
==============================================================================

You can customize the command center without changing the game itself.

Click PANELS in the top header while a game is active. Each listed panel has
its own display mode and appearance settings.

DOCKED
    Returns the panel to its normal location in the interface.

FLOATING
    Opens a movable, resizable panel over the original map. Drag its title
    bar to reposition it. Drag the resize corner to adjust its dimensions.
    Use ⧉ on a section header as a shortcut where available.

EXTRA MONITOR
    Opens that section as a separate native Windows window. Move it to a
    second or third monitor and resize it like any desktop window. It displays
    the same ongoing game, not a separate copy. Supported buttons and controls
    operate the original game.

HIDDEN
    Removes the panel until you need it again. Open PANELS and choose another
    mode to restore it. Hiding a panel does not stop its game systems.

INDIVIDUAL APPEARANCE SETTINGS

  - TRANSPARENCY ON/OFF — toggle panel transparency. OFF is fully opaque.
  - OPACITY — adjust how much the map or desktop shows through (10–100%).
    Turn transparency ON to apply reduced opacity.
  - FONT — scale text and panel contents (75–175%). Map zoom is separate.
  - 2ND SCREEN — send a floating panel to a separate native window.
  - PIN / UNPIN — keep a native panel above other windows, or release it.
  - DOCK — restore normal in-game position.
  - HIDE — remove the selected panel from view.

SUGGESTED SINGLE-MONITOR LAYOUT

Use Docked or Floating for your preferred panels. Hide the ones you do not
currently need to give the map more room. Keep TURN CONTROL available if
playing turn-based. The FORCE STATUS, WEAPONS CONTROL, and FALLOUT EFFECTS
sections can be opened when needed.

SUGGESTED TWO-MONITOR LAYOUT

Keep the main map and preferred controls on your primary monitor. Use Extra
monitor for the fallout board, faction stats, combat damage, and terminal.
Organize these windows on the second monitor.

PANEL RECOVERY

  - MAP ONLY hides the managed panels for a larger map.
  - RESTORE v133 resets the panel layout, visibility, fonts and opacity.
    This is only a layout reset, not a downgrade of the game.
  - FULL SCREEN toggles the desktop application's fullscreen mode.
  - SETTINGS contains monitor presets, map width, global font scale,
    screen effects, map fit and other display preferences.

Your panel positions and appearance settings are saved locally. Narrow
stat tables can be scrolled sideways. If a native window's transparency does
not work correctly on your system, use Floating instead.


9. STATISTICS, AMMUNITION AND GAME ENDINGS
==============================================================================

FORCE STATUS / QUAD COMMAND STATUS

Read your current unit limits, availability and ammunition. PTS is the
game's scoring value; KILL and LOSS are game event counters. The visible
enemy force figures depend on reconnaissance and are not a complete count
of every enemy unit.

MISSILE INVENTORY (introduced in v145)

Each command's starting missile inventory is assigned to its silos and loaded
submarines. Firing expends inventory. Destroyed platforms lose their remaining
assigned ammunition. A successful hit rolls a D6 and
removes that many of the silo's 5 HP, so a roll of 5 or 6 destroys it at once. Reloading transfers existing stock into a submarine rather
than generating new missiles.

The faction board reports:
  WARHEADS REMAINING   Total missile stock currently surviving.
  SILO STOCK           Stock available in surviving operational silos.
  SUB LOADED           Remaining missiles loaded into live submarines.
  WARHEADS FIRED       Missile inventory already expended.
  WARHEADS LOST        Stock lost through destruction.

  Starting inventory = remaining + fired + lost.
  Remaining inventory = silo stock + loaded submarine stock.

Bomber airframes, SAM ammunition and defensive interceptor stocks are separate.

POPULATION AND INFRASTRUCTURE

  REMAINING             Surviving population in the simulated region.
  CASUALTIES            Total direct, fallout and crisis losses.
  DIRECT LOSSES         Immediate losses from simulated impacts.
  FALLOUT LOSSES        Additional simulated radiation-related losses.
  CRISIS LOSSES         Additional losses from infrastructure collapse.
  POPULATION IMPACTS    Recorded population-damaging impact events.
  WATER CONTAMINATED    Higher is worse. Starts at 0%.
  FOOD CONTAMINATED     Higher is worse. Starts at 0%.
  MEDICAL CAPACITY      Lower is worse. Starts at 100%.
  POWER CAPACITY        Lower is worse. Starts at 100%.
  TRANSPORT CAPACITY    Lower is worse. Starts at 100%.

The global supply board is a population-weighted average across regions.
Regional statistics are separate; USA/USSR national rows are not needed in
four-command play. Infrastructure crisis is a fictional gameplay mechanic.
It is evaluated each completed turn-based round, or at 15-second intervals
in real-time play. It is not a real-world consequence or mortality forecast.

END OF GAME

There is no fixed 40-turn survival ending. The intended ending conditions are:
  FULL EXTINCTION — simulated world population is exhausted.
  STALEMATE — population survives, but no player has legal actions and no
              unresolved combat remains. An ongoing real-time crisis can
              delay stalemate while the simulation continues.

The top bar displays your command’s points and current rank. The highest
final points total wins, including computer players; equal highest totals
are a tie. Confirmed enemy asset destruction awards points according to the
existing quadrant values (120–450); losses subtract 70% of that value.
Friendly destruction is penalized. Score deductions stop at zero (no debt).
Misses and damage to a surviving silo
award no points. All modes now use the same scoring rules. The end screen
shows the winner and all final scores. Check the fallout board, inventories
and force status throughout play.


10. KEYBOARD SHORTCUTS
==============================================================================

    L       Launch using the selected source and target
    I       Intercept an inbound track
    W       AWACS deployment
    N       Negotiate (hotline)
    S       Print situation/status report
    F       Toggle floating fallout panel (legacy whole-panel control)
    C       Toggle floating command/sidebar panel (legacy whole-panel control)
    G       Toggle map/full-panel docking (legacy whole-panel control)
    ESC     Cancel selection or active placement mode / queued fire

Ctrl+mouse wheel zooms the map. Hold left mouse and drag to pan.

Use PANELS for independent control of individual docks. Keyboard shortcuts
are not intended to interfere with typing a callsign, room code or terminal
command. Click outside the text box before using game hotkeys.


11. TROUBLESHOOTING AND EXITING THE GAME
==============================================================================

"COULD NOT REACH ANY MULTIPLAYER RELAY"
    Internet hosting uses shared relay services. They can be temporarily
    unavailable or blocked by a network. Open RELAY SETTINGS / CONNECTION
    TEST and select TEST SELECTED RELAYS. Wait for the results (up to about
    20 seconds). Use an authorized alternate network if necessary. If you
    only want to play against computers, choose OFFLINE and HOST ROOM.
    Do not disable antivirus or firewall protections.

"LOCAL ONLY" ROOM CODE
    This is an offline computer match. It cannot accept remote players.
    To host online, return to the lobby, select AUTOMATIC, ensure you have
    internet access, and open a new room.

"ROOM NOT FOUND" OR "VERSION MISMATCH"
    Check the room code and confirm everybody is running v175. The host
    must have an active online lobby. Do not try to join an offline room.

START GAME IS GREYED OUT
    Every slot must be filled by a human or computer, and every human must
    click READY. A turn-based match subsequently also requires initiative
    rolls, successful starting deployments, and DEPLOYMENT READY confirmation.

I CANNOT FIRE
    Make sure it is your turn, preparation is complete, the selected source
    is operational and loaded, and you have a valid target. Review the launch
    lock countdown, the turn action limit and the terminal message. Zoom in to
    distinguish adjacent map symbols. A hidden or destroyed target cannot be
    selected.

I CANNOT PLACE A UNIT
    Check that the placement mode is active, the location is legal for that
    unit, and your deployment limit is not reached. Submarines must begin at
    a friendly anchor. Use the status message for the specific reason.

I CANNOT SEE ENEMY UNITS
    Fog of war is active. Contacts require detection coverage. Check that
    the relevant optional sensor is ON and the sensing units are still alive.

I CANNOT FIND A PANEL OR THE MAP IS TOO SMALL
    Open PANELS. Choose Docked, Floating or Extra monitor to restore
    individual panels. Use RESTORE v133 if the layout has become confusing.
    Use FIT to recover the full map. If a panel opens off-screen, restore
    the layout or use Floating instead of Extra monitor.

RETURN TO THE MENU
    Click MENU in the in-game header and confirm when prompted. This leaves
    the current match and returns you to the lobby; progress is not preserved
    as a resumable saved game.

EXIT THE APPLICATION
    Click EXIT GAME in the header or main menu and click again to confirm.
    Leaving an active internet game may interrupt the other participants,
    especially if you are the host.

SUPPORT
    When reporting a problem, include your game version, mode (Classic or
    Quadrant War), real-time or turn-based format, whether the game was
    offline or online, and the exact status message. For layout problems,
    include the monitor resolution and a screenshot if possible. Never
    include a private relay token in a support message or screenshot.


12. MULTIPLAYER PLAYER CHAT
==============================================================================

  1. Join or host an internet multiplayer room as usual.
  2. In the lobby, find PLAYER CHAT below the team picker.
  3. During play, click CHAT in the game header to open the floating dock.
  4. Choose ALL CHAT to message all human players in the room, or DIRECT
     followed by a player's callsign and faction for a one-on-one message.
  5. Type your message and press Enter or SEND. Up to 400 characters per
     message are allowed. Messages are available during preparation and
     other players' turns and do not use actions.
  6. The CHAT button and channel selector show new-message counts.
     Choose the indicated channel to read the conversation. Incoming
     messages never switch the recipient while you are composing.
  7. In PANELS, locate PLAYER CHAT. Select Docked, Floating, Extra monitor,
     or Hidden. Its own transparency, opacity and font controls work
     like the other command panels.

Chat is only for human players. Computers are not chat recipients.
Offline rooms remain playable without a network; chat is disabled when
no other humans are connected. Chat history is temporary, not saved
to disk when you exit the game.

Direct messages are visible only to the sender and intended player in
the game interface, but they are not end-to-end encrypted. The host and
relay infrastructure may access message content. Do not send confidential
information. For consistent flight paths and radar tracking, all players should use v175.

==============================================================================
                    Copyright © ICKULUS Software, LLC
                  C.I.N.D.E.R. — Desktop v175 Player Guide
==============================================================================


V160 — AIR OPERATIONS AND CAPTURING CITIES
-----------------------------------------
Select one of your airbases or aircraft carriers, press FIGHTER, then click a patrol location.
Fighters automatically engage detected nearby spy planes and AWACS, return when their sortie is
over or two shots are used, and count against a four-airframe
limit. Enemy planes appear only when detected by your sensors.

Select a live airbase, press CAPTURE CITY in the toolbar or Deploy Units dock,
then click an amber-ringed enemy city. Wait for the cargo plane and parachutes
to finish. A named HELD BY marker shows the occupying faction. AIR DROP lands
on open land only and does not occupy cities (v216).
The city remains held only while both city and garrison survive. The outpost
allows building nearby installations; an opponent can destroy the outpost to
restore original control. Capture does not move population or award bonus
points; ordinary scoring is unchanged. Maximum three outposts.
Computer opponents can deploy aircraft and airborne troops as well as launch
missiles. Your multiplayer group must use v175.

V161 — UNIT DURABILITY
----------------------
Spy plane / fighter: 2 HP. AWACS / sub: 3 HP. Carrier / other ship: 4 HP. Battleship: 5 HP.
Missile and bomber strikes that hit roll a D6 and remove that many HP (v215).
All other successful attacks remove one HP. Units are only destroyed at zero HP.
Damage persists through rearming, and current/max HP is shown on the map.
all players must use v219.

V162 — CARRIER FIGHTER LAUNCHES
Select a friendly carrier, press FIGHTER, then select a patrol location.
No airbase on land is needed. Fighters return to their moving carrier,
or divert to another live friendly airbase or carrier when necessary.


V163 — FIGHTER ENGAGEMENT AND NEW NAVAL ART
------------------------------------------
Choose an airbase or carrier, press FIGHTER, then click a detected spy plane,
AWACS or a patrol location. Fighters track detected moving reconnaissance
aircraft and engage them at close range, even outside fixed radar coverage.
They have two shots per sortie, one HP per shot and a 2.5-second cooldown.
Watch for ENGAGING, the firing trail and impact flash; then RTB when empty.
Enemy units outside detection remain hidden. Carriers show flight decks and
battleships show gun turrets; all players use the same silhouettes.

V164 — COMPACT ICONS
Fighter and carrier symbols are reduced in size. Carrier deck art and label offsets have been refined. Combat, detection, movement and HP remain unchanged. Previously compatible with v163; v176 retains the v175 multiplayer protocol.

V166 — CARRIER FIGHTER CIRCUIT AND LANDING
Select a friendly carrier, press FIGHTER, then click a patrol waypoint.
The fighter follows a curved outbound leg, arcs back on the opposite side,
and lands at the live carrier position. LANDING indicates final approach.
Selecting the deck itself creates a short default patrol. It intercepts
detected scouts along the route, and resumes if ammunition and fuel remain.
After landing, manually use FIGHTER again for another sortie. The game
never automatically relaunches or reloads an airborne fighter. The existing
fuel/ammunition allowance, diversion on carrier loss, and land-based patrols
are unchanged. All multiplayer participants must use v175.

V167 — FLEET DEFENSE BATTLESHIPS
Battleships automatically fire conventional guns at detected enemy surface ships and SAMs at hostile air contacts. They can intercept incoming missiles and bombers. Select one to see the gun range and SAM range. The two magazines are shown separately: 16-IN SHELLS 1500 / SAM 6 / MINE 5 when full. Return to a friendly depot to rearm all three. Automatic engagements do not spend turn actions and are disabled during deployment. Submarine combat and HP are unchanged. All multiplayer players must use v175.


V170 — SOLO TURN-BASED PLAY / LOGISTICS
--------------------------------------
Choose SINGLE PLAYER, then TURN BASED under Battle Format. Set preparation
minutes and actions per turn, then click your command. The game creates an
offline battle automatically, with the other command(s) controlled by the
computer. Roll D20, deploy your units, then confirm DEPLOYMENT READY.
No commander can attack until the preparation time is over and everyone is ready.
Complete your actions and use END TURN. Computer opponents take their turns
automatically in clockwise order. Real-time Solo remains available.

LOGISTICS: press LOGISTICS on the map toolbar or open the Logistics Command
dock from the dock menu. Airbases begin with 6 bombers, 3 cargo planes,
4 fighters, 1 AWACS and 1 spy plane. Returning aircraft are reusable;
lost aircraft can be replaced. Cargo aircraft recover after a successful
airdrop and return delay. The cargo return is accounted for in inventory
rather than shown as a separate flight. Three live outposts remain the
simultaneous command limit. Aircraft and fleet deployment limits still apply.

Every airbase and naval dock has 6 HP. At 3–4 HP, unit production must wait
an extra cycle between builds. At 1–2 HP, aircraft can recover but no new
launches or deployments are allowed. At 0 HP, the base cannot operate.
Select a replacement aircraft, vessel, or REPAIR +1 HP once each round
(or once per 60-second production cycle in real time). In turn mode naval
deployment also uses a normal deployment action. Aircraft production and
repair are separate support orders. Preparation allows initial naval
placement without production charge. Destroyed installations cannot be
repaired. Destroyed docks cannot supply or deploy ships; surviving ships
can use other operational friendly docks. Computer commands follow the same
HP and production rules. All players must use v175 for multiplayer.

NAVAL MOVEMENT (v175)
  FLEET: choose a friendly vessel by name, then click water.
  MOVE NAVAL: locks the current vessel for a destination click, even near other icons.
  A nearby occupied water destination snaps to clear water when possible.
  Routes avoid other ships and land. Esc cancels.

V172 DOCKS AND NAVAL MOVEMENT
  A healthy dock can deploy multiple vessels up to the fleet limits.
  Damaged docks retain production restrictions. During preparation, move
  vessels inside your command waters before marking ready. To interrupt
  rearming, move away from the dock; no ammunition is added.

V175 NAVIGATION AND FIGHTER RECOVERY
  Submarines can navigate narrow connected water channels; land remains
  blocked. Fighters at land patrol stations return after 12 seconds.
  Carrier fighters finish the curved patrol circuit and land. Press RTB
  or RECALL FIGHTERS to return all friendly fighters immediately.

V175 SUBMARINE FIRE SELECTION
FLEET lists your live vessels. Choose SELECT / FIRE on the exact submarine, then click an enemy target and click again to fire. MOVE remains a separate command. Crowded friendly submarines show compact S1, S2, etc. labels. Existing overlapping hulls attempt a short safe clearance manoeuvre.

V175 CLOSE NAVAL COMBAT
Click your sub first, the enemy sub second, and the locked contact again to fire. FLEET also lists visible nearby enemy ships/subs when a naval source is selected: LOCK TARGET selects an exact contact. Water and ammunition rules are unchanged.

V176 — Modern command-console colors. Network protocol 175 is unchanged: v175–v178 are compatible.

V177 — C.I.N.D.E.R. branding and SOLOMON command AI. Gameplay and network protocol 175 are unchanged.

V178 — Dark startup and compact command buttons. Gameplay is unchanged.

V179 — PRODUCTION ORDERS & FACTORIES
All players must run v219 (network protocol 219).
Production choices refresh each round or 60-second real-time cycle.
Open PRODUCTION ORDERS via PRODUCTION or PANELS. Select a dock, airbase
or factory's product, or repair. LOCATE zooms to the facility; HIDE closes
the panel. In v182 no production cycle opens it automatically.
Build up to three operational factories on controlled land. Human players
start with zero factories; press + BUILD FACTORY and click clear controlled
land to construct one. Computer factions may build automatically. Each
factory has six HP and can
manufacture one SAM, fixed radar or mobile radar kit, or repair once per cycle.
One kit may be stored per factory; destroyed factories lose their kits. During
preparation (first 60 seconds in real-time mode), deployments are free within
active-unit limits; after preparation, select a kit or deploy the corresponding
unit on the map. A successful deployment consumes the kit; invalid clicks do not.


V180 — DOCK WIDTHS & MAP COLORS
Drag the divider beside either docked column to change its entire width.
Use the dock header minus / plus buttons to adjust in 32-pixel steps;
use the reset arrow to restore the default width. Widths save automatically.
Command buttons reflow to fit the chosen width.
Hide or detach a column to give its space back to the map. Floating windows
retain their existing individual resize, font and transparency controls.
Russia is red across the date line in both classic and quadrant map views.
Network protocol 219 is required; all players must use v219.

V181 — PRODUCTION ORDERS
Production orders appear only once a match has started and production is
available. The main menu and lobby remain clear. Use PRODUCTION to reopen
the orders during a match. Network protocol 219 is required.

V182 — DOCKABLE PRODUCTION ORDERS
The automatic production popup has been removed. Select PRODUCTION to
show the docked orders, or PANELS > PRODUCTION ORDERS to choose Docked,
Floating, Extra monitor, or Hidden. Use dock font and opacity controls
as usual. Production cycles still update live; they never open the panel.

V183 — VISIBLE PRODUCTION ORDERS
Through v187, Production Orders started docked near the top of the right-hand column. In v188 it starts hidden and can be reopened.
Its list scrolls independently. PRODUCTION in the top header restores it
if hidden; PANELS > PRODUCTION ORDERS changes its display mode. The v182
layout migrates to Docked once; later choices are saved. No auto popups.

V184 — FORWARD OUTPOST CONSTRUCTION
Historical v184 behavior (replaced by v188): outposts supplied a construction
allotment. In v188, build a local factory first and use local kits or its
production cycle. Production Orders shows whether the factory is online.
No construction in uncontrolled territory or from a destroyed outpost.

V185 — MANUAL FACTORY PLACEMENT
Human players begin with zero factories. Use + BUILD FACTORY in Production
Orders, then click clear controlled land. Scout losses and periodic refreshes
never create factories. Computer factions retain automatic construction.

V186 — TORPEDOES AND SEA MINES
Select your sub, select a visible hostile naval target, then click again to
fire. FLEET also lists in-range contacts with a direct FIRE button. Torpedoes
can hit subs, battleships and carriers; water, range and ammo rules apply.
Select a battleship and press LAY MINE. Each carries five mines; each command
may have ten active as of v187. Mines trigger only on enemy naval craft and remove one HP.
Return to a live friendly depot to reload. Each mine costs one combat action
in turn mode. All multiplayer participants must use v219.

V187 — BATTLESHIPS AND AI DEPLOYMENT
Battleships carry 1,500 shells, five mines and their existing SAM stocks.
Each game salvo consumes 100 shells. Select your vessel and REARM FLEET,
or use REARM on its FLEET row. It returns to a live operational depot.
Select a battleship, then an eligible visible coastal city, SAM, radar,
mobile radar, airstrip or established outpost and click again to fire.
City infrastructure has three HP; conventional city disablement adds no
nuclear fallout or direct population loss. AI deployments vary each match.
All multiplayer participants must run v219.

V188 — CONTEXT ORDERS AND LOCAL CONSTRUCTION
Right-click your unit to open its commands. If icons overlap, select the exact unit from the list. Right-click empty map or use ORDERS for construction and general commands. Right-drag still pans; left-click select, target, fire still works. Restore any hidden sidebar panel with PANELS (docked, floating or second monitor). Once an outpost is established or a city occupied, right-click the outpost and choose Build local factory, then click clear land inside its control ring. Right-click the factory to manufacture and deploy a local SAM, fixed radar or mobile radar kit. Airfields and reactors use a free local factory production cycle. A homeland kit cannot build in an occupied area and vice versa. Destroyed or critical factories or lost outposts prevent further forward construction.

V189 — PLACEMENT AND FORCE STATUS
Initial SAM, fixed radar and mobile radar allocations no longer expire. Place in your home command until the finite initial stock is used; use factory kits for replacements. Forward installations still need a local factory. Right-click empty map for build orders, then left-click the intended deployment point. Refused orders show a message at the top of the map. Force Status and SITREP are visible by default; command buttons remain in right-click menus. Use PANELS to change the layout. Initial stock rows and factory kit counts show remaining construction availability separately from ammunition.


V190 — AUTOMATIC REARM AND COMBAT LOG
Park near a friendly operational anchor to automatically reload after 30 seconds.
In real-time play empty submarines attempt to return to an available depot.
In turn-based play order the movement yourself; arrival/rearming is automatic.
Missiles are limited by the surviving warhead reserve, torpedoes refill to six.
Surface ships reload automatically while parked within depot coverage.
Open the COMBAT LOG dock to see attacks, defense rolls, hits, misses and HP.
City conventional infrastructure has 3 HP; nuclear city hits still destroy immediately.
Reactors and legacy naval bases have 1 HP, silos have 5 and airbases/docks/factories have 6.


V191 — AIRCRAFT DURABILITY AND COMPACT HP
Bombers have 4 HP and cargo planes have 3 HP. Fighters can intercept enemy
bombers on their outbound strike. SAM shots spend ammo on hit or miss.
Surviving bombers rearm at the base and repair 1 HP per production cycle.
Airbases launch fully healthy bombers first. Damaged ones retain their HP.
In multiplayer, the defending command resolves outbound damage; return-leg
interception remains limited to classic solo mode. City HP text is now compact.

V192 — FIGHTER ORDERS
Right-click an airbase or carrier > Launch fighter patrol. Click a patrol center
or visible enemy aircraft, then click the map once more to launch. Fighters
follow the repeated base-to-waypoint patrol described in V195 below,
engage aircraft, and recover as needed. Left-click your airborne fighter (or right-click > Redirect /
patrol) and click a new center to redirect without launching another aircraft.
Fuel, HP and ammunition are preserved. Redirect uses a move in turn-based play.

V193 — LAND ARTILLERY
Right-click empty controlled land > Place artillery, then click a clear land
location. Two initial batteries; four active maximum, additional kits made
at factories. Select a battery, select a visible enemy city or installation
inside the range ring, then click to fire. Each salvo removes one HP, and
zero city HP disables its infrastructure without nuclear fallout. Nuclear
strikes still destroy cities on a successful hit. Battery HP: 3; salvos: 8.
Resupply now follows the v194 rules below. Forward placement requires a local factory kit.

V194 — ARTILLERY RESUPPLY
Eight salvos per battery. Automatic resupply begins when ammunition reaches
zero (30 seconds; 15 seconds with a nearby available operational factory).
Right-click Resupply ammunition to begin early. In turn mode, completion
occurs at the start of your next round; manual resupply costs one move,
automatic resupply is included in the final shot. Firing is blocked during
resupply; the amber countdown appears beside the battery.

V195 — CONTINUOUS FIGHTER PATROL
Right-click an airbase/carrier > Launch fighter patrol once. Select a waypoint
and click again to launch; repeat those two clicks to launch each additional
fighter. Escape or another order exits fighter mode. Jets repeatedly fly
outward and back on curved routes, passing over the base without landing.
They recover only on recall, fuel or ammunition exhaustion, or base loss.
Right-click a fighter > Redirect / patrol to change the waypoint.

V196 — AIRCRAFT ORIGIN AND IDENTIFICATION
Computer aircraft use actual controlled airbases or live carriers. Returning
bombers read BOMBER · RTB. Enemy aircraft and their bases remain subject to
live sensor coverage, and hostile bomber trails do not disclose the route.

V197 — MAP LABELS
Text remains a compact screen size at all zoom levels. Labels try nearby
positions and hide when no clear space exists; hover or select to prioritize
a contact. Unit icons and gameplay are unchanged.

V198 — SMALLER ARTILLERY ICONS
Artillery cannon symbols are approximately half their previous size.
Selection, range and combat mechanics are unchanged.


v199 WORLD MAP: Orange country names and at least one playable city per listed country. Zoom in to reveal crowded labels; map label settings still control the display.

COUNTRY CONQUEST (v218)
Destroy the game capital and all hostile fixed installations in a country, or occupy all surviving cities and clear all hostile fixed installations. The country changes to your command color. Capitals use ordinary city colors and have a hover tooltip. Hidden hostile installations still prevent conquest, and they stay hidden until your own sensors find them. The message log tells you when a country has not fallen because of them. Scout it, or fire blind: once no enemy city is left to target there, select a silo, submarine or air base, click the country, then click the same spot again. The shot goes to the hidden installation nearest your click. If no city survives, you can also take the country with an AIR DROP on its land or on the ruined city, once hostile installations there are destroyed. Use the combat log to see the ownership announcement. Moving ships and aircraft do not count as fixed installations.

SMALL-COUNTRY MAP DETAIL (v218)
Ctrl + mouse wheel, MAP + or pinch zoom up to 512x. At 3x and above, city and capital markers stay compact; at 8x the city dots become hollow to reveal country borders. Use FIT to return to the full map. The new geographic outlines are included offline.

COMPLETE WORLD ATLAS (v203)
All 4,274 polygon components from the 1:10m source are drawn, including Hawaii and previously omitted islands. Use GLOBE to view the full polar extent and Antarctica, and FIT to return to the normal playable map. Additional geographical labels do not add new city targets.

STEADY MAP (v204)
Country names remain orange. City and capital markers use the normal city
colors, with capital information retained in the tooltip. All mapped islands
and territories remain in the atlas. Subpixel island outlines are drawn when
zoomed sufficiently; the GLOBE and FIT buttons still work.
The upgrade starts with steady combat screen effects. Cinematic effects can
still be enabled in Settings if desired.

ISLAND TARGET SELECTION (v205)
Select a launcher, then click the city's marker or its displayed white name.
At 3x zoom or higher, clicking land chooses a nearby eligible city in the
same country. An orange country name chooses its eligible capital or another
existing city. The target-lock ring identifies the selected location. Click
again to fire. Friendly, destroyed or unavailable cities cannot be selected.
Empty islands without an eligible nearby city are not independent targets.

MENU AND PERFORMANCE (v218)
Confirm MENU to return to the fully styled CINDER lobby. A dark loading
screen covers the reset so the earlier layout cannot flash. The map uses
less redraw work during hover, panning and ordinary play; the world atlas,
zoom, ownership and rules remain the same.

COMPACT OUTPOSTS (v218)
Outpost markers keep the same size at every zoom, including in very small
countries. An outpost at a city is drawn beside it with a short line: click the
city dot to target the city, or the marker to target the outpost. An enemy
outpost whose city is labelled HELD BY can always be seen and fired on.

NEW IN v224
ONLY SILOS AND REACTORS ARE PRESET. This now applies to every side: the USA, the
USSR and all four 4-player commands. You place everything else yourself.
- Radar, SAMs and airstrips: right-click the map, choose one, click the spot.
- Subs and ships: right-click one of your anchor depots.
- Build an airstrip early. Bombers, fighters, AWACS and air drops need one.
Computer opponents deploy their own forces when the war starts. The old extra Soviet
radars, SAM sites, naval bases and subs are gone from every game.
ALL PLAYERS IN A NETWORK GAME NEED v224.

NEW IN v223
USSR STARTS CLEAR: when you play the USSR, no radars, SAM sites, naval bases, air
bases or submarines are placed for you. Put them where you want them: 5 radars,
8 SAM batteries, 8 airstrips and 4 submarines. Your missile silos are still there,
because silos cannot be built during a game. Aircraft need an airstrip first.
Right-click the map for radar, SAMs and airstrips. Right-click an anchor depot for subs.
ALL PLAYERS IN A NETWORK GAME NEED v223.

NEW IN v222
USSR AND EASTCOM SUBMARINES: a player on this side used to see four submarines
already at sea that could not be moved or fired. They were leftovers that no one
controlled, and they are gone. Right-click a friendly anchor depot to place
your own four, the same as every other side. Move them with FLEET or MOVE.

NEW IN v221
TRAINING MISSION: the first button on the main menu. Nine short steps teach you to
move the map, place a radar, fire, land troops and take a country. SOLOMON holds
its fire until you finish. You can then fight on from there.

COUNTRY STATUS: click any country. The card lists what is left before it is yours
and what to do next. Enemy forces you have not scouted are not named. ESC closes it.

SAVED GAMES (solo only): press SAVE in the top bar. The game also saves itself every
minute and when you leave. Continue from SINGLE PLAYER on the main menu. You can
keep 8 saved games. Bombers in the air return to base; missiles in flight are lost.

SOLOMON DIFFICULTY (solo only):
  EASY    slower, and does not single you out.
  NORMAL  the same opponent as before.
  HARD    attacks more often, keeps radar planes up, finishes countries it has
          weakened, guards its largest capital and rebuilds cities.

MAP LABELS: zoomed out, the map names only large countries and the biggest cities,
and shows HP only for damaged units. Zoom in for every label. To always show them
all, open SETTINGS and clear "Fewer labels when zoomed out".

WATCH THE WAR: when a game ends, replay it on the map with a timeline of who took
what. COPY SUMMARY copies the timeline so you can paste it to friends.

FLIGHT PATHS (v219)
AWACS, spy planes and bombers fly the shortest way to where you send them. If that
is across the edge of the map, such as Alaska to Siberia, they leave one side and
come back on the other. Bombers fly directly instead of looping far to the north.

TINY ISLANDS AND REBUILT CITIES (v218)
Destroying the city on a tiny island country no longer takes the island. Land an
AIR DROP (or CAPTURE CITY while the city stands) and clear any enemy installations.
An outpost within 5 map units of a destroyed city in the same country rebuilds it
under its old name after 60 seconds, or in the next round of a turn-based match,
if the outpost survives. The city has 3 HP and the outpost becomes its garrison.
Right-click the outpost to see the time left. Computer commands do not rebuild.

SMALL ISLANDS (v217)
Zoom in until the island fills part of the map, then place factories, airstrips,
SAMs, radars, artillery and reactors as usual. Unit symbols stay small, so several
fit on one island. A click just off the shore uses the nearest land. If a factory
or battery says another unit is too close, zoom in further.

Right-click an outpost for HP and construction orders. The former range ring is visual only and is
removed; the actual construction radius has not changed.

RESPONSIVE LOBBY (v218)
The simulation stays idle until you begin a match. Fill all slots with humans
or computers, select READY, and START GAME. No changes to readiness rules.

GAMEPLAY PERFORMANCE AND COUNTRY SELECTION (v218)
  Click an enemy city, orange country label, or country land at any zoom.
  Land selects an eligible city in that country; country labels prefer the
  capital. Confirm the highlighted target, then click again to fire.
  PAN ON is navigation-only; turn PAN OFF to select targets. Full map
  detail returns as you zoom in. Steady screen effects reduce map glow and
  fallout blur; Cinematic restores them. Game ownership and visibility rules apply.

CACHED TERRAIN AND PERFORMANCE (v218)
  The detailed map is rendered in a cached background, independently
  of moving units. Settings > Show performance readout displays FPS,
  longest frame, terrain paints and tile builds; disable when finished.

MISSILE FIX AND SMOOTHER PLAY (v211)
  Silos that showed [0 WH] at the start of a match and would not fire are
  fixed for every command, in 2-player and 4-player games. All players in
  a network game need v219.
  The map, buttons and target selection respond faster, most noticeably
  when several missiles are in flight. Rules, units and graphics are
  unchanged, except that radar sweep lines now turn around their radar.
  If a silo or city is covered by a floating panel such as COMBAT LOG,
  drag the panel aside; clicks on a panel do not reach the map.
09
