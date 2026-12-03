# Travel GPS & Navmesh Guide

**Guild Ledger: Forever** includes a built-in **Multimodal Travel GPS** powered by an offline terrain navmesh (`GuildLedger_Nav`). Instead of pointing you in a straight line through mountains or oceans, it calculates real walking paths and combines them with Azeroth's full transport network.

---

## How Multimodal Routing Works

Whenever you set a destination, the router automatically evaluates and combines the fastest travel steps:

- **Offline Navmesh Walking:** Follows actual roads, bridges, passes, and pier decks across **Eastern Kingdoms** and **Kalimdor**.
- **Flight Masters:** Incorporates your character's discovered flight paths and automatically highlights your planned destination on the Taxi Map.
- **Boats & Zeppelins:** Calculates live schedules and boarding piers for cross-continent travel (e.g., Menethil Harbor, Theramore, Booty Bay, Ratchet, Orgrimmar, Undercity, Grom'gol).
- **Deeprun Tram:** Routes between Stormwind and Ironforge with live arrival countdowns and track detection.
- **Hearthstone & Class Teleports:** Automatically considers your Hearthstone bind location and Mage/Druid/Shaman teleports when they save travel time (configurable in Settings).

---

## Starting a GPS Route

You can start navigation in four ways:

1. **World Map Pin:** Drop a standard map pin anywhere on the World Map — Auto-GPS calculates your route automatically.
2. **Slash Command (`/way`):**
   ```text
   /way 45.2 63.8 Quest Target
   ```
   Starts GPS routing directly to the coordinates in your current zone.
3. **"I Need Help" Auto-GPS:** Clicking **Assist** on a guildmate's quest help request (or clicking their live `~Xm` ETA badge) automatically routes you straight to their location.
4. **Dungeon & Party Routes:** Open the World Map and click the circular **Party Routes** button in the top-left corner to view your group's planned routes to the dungeon entrance.

---

## Map & HUD Visuals

### World Map & Minimap
- **Live Route Lines:** Your planned walking path is drawn on both the **World Map** and **Minimap**, updating dynamically as you move.
- **Flight Master Pins:**
  - **Green pins:** Flight Masters your character has already discovered.
  - **Amber pins:** Undiscovered Flight Masters, making it easy to spot and unlock missing flight points while leveling.
  - Both categories can be toggled independently in **Settings → Map & Party**.
- **Taxi Map Destination Highlight:** Talking to a Flight Master pulses a green GPS highlight over your planned flight destination.
- **Top-Left Map Buttons:** Quick circular shortcuts on the World Map for the **Live Transit Timetable** and **Party Member Routes**.

### World Map Party Routes
- Draws each party member's calculated route to the dungeon entrance in their **class color** (with automatic shade shifts when two party members share the same class).
- Cross-continent party members include dashed transit bridges across oceans so you can see who is taking a boat, zeppelin, or flight.

### 3D Navigation Arrow HUD
- A clean, lightweight 3D arrow points along your next waypoint with live distance and ETA.
- **Draggable:** Drag the arrow anywhere on your screen; reset it back to top-center anytime in **Settings → GPS & Travel**.

---

## Deeprun Tram Live Tracker

Inside the Deeprun Tram (Stormwind ↔ Ironforge), Guild Ledger provides dedicated real-time platform assistance:

- **Minimap Track Rails (`1` & `2`):** Draws Track 1 and Track 2 directly on your Minimap with circular `1` / `2` badges — **green** for the track where the next train is arriving, **red** for the opposite track.
- **Platform Status Pill:** Attached directly beneath the tram countdown timer bar, showing which track you are currently standing on and warning you if the next train is arriving on the other platform.

---

## Customization

Open `/glf` → **Settings** to toggle every travel feature individually:

- **Settings → GPS & Travel:** Enable/disable GPS, Auto-Pin, `/way` command, Hearthstone & Teleports, World Map / Minimap route lines, Taxi Highlight, Deeprun Tram Minimap Tracks, Tram Platform Pill, Auto-GPS on *I Need Help*, and 3D Arrow position reset.
- **Settings → Map & Party:** Toggle World Map pins, Dungeons, Discovered (Green) Flight Masters, Undiscovered (Amber) Flight Masters, Party Member Routes, and top-left Map Buttons.

---

## Sub-Addons & Memory Usage

The navigation engine is split into 3 lightweight companion folders packaged automatically with Guild Ledger:

| Sub-Addon | Purpose |
| :--- | :--- |
| `GuildLedger_Nav` | Core pathfinding engine |
| `GuildLedger_Nav_EK` | Eastern Kingdoms navmesh (Load-on-Demand) |
| `GuildLedger_Nav_Kalimdor` | Kalimdor navmesh (Load-on-Demand) |

Continent data loads **only when needed**, keeping memory usage and load times minimal.