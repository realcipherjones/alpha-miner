# KII Star Map & Mercenary Fleet Combat — Master Design & Architecture Spec
**"Play to Trade"™ // Genesis Star Map Campaign**

---

## 1. High-Level Vision & Ecosystem Loop

Inspired by *Freelancer* (2003), *Battle Beasts*, and 1st Edition AD&D (Gary Gygax's bounded accuracy & anti-"Monty Haul" attrition rules), this game serves as both:
1. **The Primary Furnace (Sink) for KII** mined in **Alpha Miner** (`dwarf-kii-platformer`).
2. **The Genesis Campaign** that procedurally generates and shapes the canonical Star Map for the larger *Freelancer*-style interplanetary universe (where individual planets dock into dedicated games and modded survival/RP servers like *Rust*, *7 Days to Die*, *Valheim*, *ARK*, and *GTA 6 RP*).

### Core "Play to Trade"™ Loop
1. **Mine KII in Alpha Miner:** Players earn KII through skill-based gameplay in Alpha Miner (proof-of-play faucet, never sold as an ICO/investment).
2. **Hire Mercenary Fleets (`1 KII = 1 Ship`):** Players bring KII into the Star Map command center to roll Mercenary Ships (`1 KII` per hull).
3. **Scout, Conquer & Hold Star Systems:** Players probe and attack NPC-held **PvE Systems** or Player-held **PvP Systems**.
4. **Salvage, Auto-Upgrade & Trade:** Winning battles yields **Scrap** from destroyed hulls, automatically upgrading surviving ships (`C → B → A → S`) or rebuilding whole ships. Players can trade rare high-class hulls and leftover scraps peer-to-peer ("Play to Trade"™).

---

## 2. Factions, Affinities & Ship Visuals

Combat revolves around a strict 3-way **Rock-Paper-Scissors** affinity triangle where every ship's weapons and armor match its faction tech:

```
☀️ PHOTONIC  ---> beats --->  ☄️ KINETIC
☄️ KINETIC   ---> beats --->  🕳️ VOID
🕳️ VOID      ---> beats --->  ☀️ PHOTONIC
```

### Faction Lore & Sprite Assets (In Workspace Root)

| Affinity | Origin Species / Lore | Weapon & Defense Physics | Sprite Files (`C → B → A → S`) |
| :--- | :--- | :--- | :--- |
| ☀️ **Photonic** | **Golden Goddess of Healing Ruins** | **Solar Starburst Lance & Prism Shields:** Vaporizes incoming solid Kinetic slugs mid-flight. | • `photonic_goddess_class_c.jpg`<br>• `photonic_goddess_class_b.jpg`<br>• `photonic_goddess_class_a.jpg`<br>• `photonic_goddess_class_s.jpg` |
| ☄️ **Kinetic** | **Alpha Miner Dwarves** | **Spinal Mass-Driver & Forged Anvil Prow:** Uncharged solid tungsten mass punches straight through Void fields. | • `kinetic_dwarf_class_c.jpg`<br>• `kinetic_dwarf_class_b.jpg`<br>• `kinetic_dwarf_class_a.jpg`<br>• `kinetic_dwarf_class_s.jpg` |
| 🕳️ **Void** | **Chobols (Boss Rob & Crew from *Warped*)** | **Spell-Link D20 Singularity & Positron Jaws:** Gravity wells and dark matter bend, swallow, and annihilate Photonic light beams. | • `void_chobol_class_c.jpg`<br>• `void_chobol_class_b.jpg`<br>• `void_chobol_class_a.jpg`<br>• `void_chobol_class_s.jpg` |

### Visual Silhouette Evolution by Class (`C → B → A → S`)
* **Class C (Corvette / Base):** 2 rear thrusters, single primary nose emitter/barrel, base hull plating.
* **Class B (+15% Frigate):** 3 rear thrusters, twin barrels / reinforced emitter prongs, added side/dorsal sponsons.
* **Class A (+10% Heavy Cruiser):** 4 rear thrusters, triple weapon battery / sub-halos, upper & lower armored sponsons, glowing rune/energy trim.
* **Class S (+5% Dreadnought Flagship):** 4–5 overdrive thrusters, full flagship superstructure (dragon-skull mandible jaws / rune-carved anvil-axe prow / seraphim astrolabe halo), energy shield matrix.

---

## 3. Ship Classes, Mercenary Rolls & Bounded Gygax Math

### Mercenary Purchase Roll (`1 KII = 1 Ship`)
When a player spends `1 KII` to recruit a mercenary ship, its **Affinity** (`Photonic`, `Kinetic`, `Void`) and initial **Class** are rolled:
* **Class C:** `70%`
* **Class B:** `20%`
* **Class A:** `8%`
* **Class S:** `2%`

*(Players may also choose or trade specific affinities prior to launching an attack.)*

### Cumulative Class Scaling (`C → B → A → S`)
To prevent "Monty Haul" runaway power creep and ensure tactical counter-play always beats raw wallet size, classes scale **cumulatively** (compounded), with base `Class C` starting at **`100%` Hull** and **`80%` Raw Attack** per round:

| Ship Class | Cumulative Step | Total Multiplier | Starting Hull (`%`) | Raw Attack / Round (`%`) |
| :--- | :--- | :--- | :--- | :--- |
| **Class C** *(Base)* | Base | `1.0000x` | **`100.00%`** | **`80.00%`** |
| **Class B** *(Frigate)* | `+15%` over C | `1.1500x` | **`115.00%`** | **`92.00%`** |
| **Class A** *(Cruiser)* | `+10%` over B | `1.2650x` | **`126.50%`** | **`101.20%`** |
| **Class S** *(Dreadnought)* | `+5%` over A | `1.32825x` | **`132.83%`** | **`106.26%`** |

### Favored Affinity Advantage (`+25% Attack` / `-20% Damage Taken`)
* **Favored Matchup (`Photonic → Kinetic`, `Kinetic → Void`, `Void → Photonic`):**
  * Attacker deals **`+25%` (`1.25x`)** damage to its favored target (`80% × 1.25 = 100.0%` — an exact 1-round kill on a matching-tier hull!).
* **Unfavored Matchup (`Kinetic → Photonic`, `Void → Kinetic`, `Photonic → Void`):**
  * Target's armor resists `20%`, so attacker deals **`-20%` (`0.80x`)** damage (`80% × 0.80 = 64.0%`).
* **Neutral / Mirror Matchup (Same Affinity):**
  * `1.00x` damage (`80.0%` on Class C, leaving a mirror target wounded at `20.0%` hull after Round 1).
* **Combined Effective Combat Trade:** $\frac{1.25}{0.80} = \mathbf{1.5625\times}$ (`+56.25%` effective advantage), ensuring a `Class C` counter (`1.5625`) beats a `Class S` non-counter (`1.3283`), and `500 Class S` counter-defenders (`1,037.7` effective power) defeat `1,000 Class C` attackers.

---

## 4. Concurrent Volley Combat, Smart Targeting & Fog of War

### Long-Range Sensor Fog of War
* When viewing an occupied system, the player **only sees the total number of defending ships** (e.g., `500 Defenders`), **never their Classes or Affinities**.

### Concurrent Round-by-Round Execution ("The Malthael Rule")
1. **100% Concurrent Volleys:** Within each round, all living ships on both sides lock their best target and fire **simultaneously** before casualties are removed at the end of the round.
2. **Mutual Kills:** Because rounds resolve concurrently, a ship can both **score a kill** in Round $N$ and **be destroyed** in Round $N$.
3. **Wounded Ships Keep Full Firepower:** Ships that survive a round with reduced hull (`%`) lose **only** the hull percentage they took—they suffer zero penalty to their Attack (`%`) in subsequent rounds until their hull reaches `0%`.
4. **Smart Fire Allocation (No Wasted Overkill):**
   * Each ship aims at its theoretical best target (`Favored → Neutral → Unfavored`).
   * **Fleetmate Target Awareness:** If a ship (or group of ships) already has a **sure kill** allocated on a target for the current round (`allocatedDamage >= target.currentHull`), fleetmates know it and automatically target the **next best living enemy hull** instead of wasting overkill shots on a doomed ship.
   * *Recon consequence:* If an attacker sends 10 scouts into 500 defenders, only the ~10 defenders needed to secure lethal damage on those 10 scouts will fire—so the attacker's combat log only reveals those 10 defenders, not all 500!
5. **Dynamic Re-Targeting Across Rounds:** At the start of Round 2+, all surviving ships re-evaluate the battlefield and lock onto their new theoretical best living target.
6. **Deterministic Target-Lock Tie-Breakers (For Cross-AI Test Battles):**
   To ensure identical battle resolution across all AI agents (Argon, Claude Code, Codex) and game servers:
   * **Shooter Allocation Order (per side):** Living ships lock targets in order of `Class S → Class A → Class B → Class C` (tie-break by Affinity `Photonic → Kinetic → Void`, then hull ID `#1, #2...`).
   * **Target Selection Priority:**
     1. **Filter Out "Sure Kills":** Exclude any enemy ship where `pendingDamageThisRound >= enemy.currentHull`. (If all enemies already have lethal damage allocated this round, remaining ships hold fire rather than wasting overkill.)
     2. **Best Affinity Multiplier:** Choose from living un-killed targets in order: **Favored (`1.25x`)** $\rightarrow$ **Neutral (`1.00x`)** $\rightarrow$ **Unfavored (`0.80x`)**.
     3. **Class & Wounded Tie-Breaker:** Within the chosen Affinity group, target the **highest Class (`S → A → B → C`)** first (so `S` naturally 1-shots `S`, `A` 1-shots `A`, `B` 1-shots `B`, `C` 1-shots `C`), breaking ties by lowest remaining `currentHull` (to finish off wounded ships) and then lowest hull ID `#1, #2...`.
   * **O(1) 12-Bucket Priority Queue Implementation:** At the start of each round, living targets on each side are partitioned into **12 queues** (`3 Affinities × 4 Classes`), each sorted once by `(currentHull, id)` with a head pointer `head[aff][cls]`. Each shooter checks at most 12 bucket heads in `Favored (S→A→B→C) → Neutral (S→A→B→C) → Unfavored (S→A→B→C)` order, adds to `target.pendingDmg`, and increments `head[aff][cls]++` the instant `target.pendingDmg >= target.currentHull - 0.001`. This yields 100% identical results in $O(1)$ time per shot (under `1 ms` for thousands of ships).
   * **End-of-Round Damage Application:** Once both sides have locked all shots for Round $N$, subtract `pendingDamageThisRound` from each ship's `currentHull` simultaneously. Any ship with `currentHull <= 0.001%` (floating-point epsilon) is marked **Destroyed in Round $N$**.
7. **Mutual Wipe (`0 vs 0` Draw):**
   * If a battle ends with all ships on both sides dying concurrently in the final volley:
     * **In a PvP System:** The system **recycles** (becomes unoccupied).
     * **In a PvE System:** The system enters the **24-hour Respawn Queue** and becomes selectable again once its NPC defenders respawn.

### Partial Reconnaissance via Combat Logs
* An attacker's post-battle Combat Log **only records telemetry from the ships their fleet actually hit and the enemy ships that hit them**.
* Sending a 10-ship scout probe reveals a 10-ship sample of the defender's front-line interceptors.

### Camera Presentation & 4-Act Graphical Battle Sequence (Excalibur.js Now → Unity Later)
To support massive multi-thousand-ship battles at a locked 60 FPS while still showcasing the detailed 2D ship sprites:

1. **Act 1 — Lead Ship & Vanguard Warp-In (Close Zoom):**
   * The camera starts zoomed in tight on the **Lead Flagship** (highest-class hull) as it warps onto the field in full sprite detail.
   * The rest of the fleet begins warping in behind it in formation.
2. **Act 2 — Macro Zoom-Out (Triggered After First 10 Ships):**
   * Once the first **10 ships** have warped in, the camera smoothly zooms way out into deep-space macro view (`camera.zoomOverTime`) as the remaining hundreds or thousands of ships drop out of warp as a dense fleet swarm.
3. **Act 3 — Concurrent Round Light Show (Color-Coded by Damage Type):**
   * Each combat round triggers a synchronized storm of small flashes, strobes, and explosions across the macro swarm, driven directly by the round's damage types and kills:
     * ☀️ **Photonic Damage:** **White / Golden-Yellow** flashes (`#ffffff` / `#fef08a`).
     * 🕳️ **Void Damage:** **Purple / Positron Violet** flashes (`#a855f7` / `#d946ef`).
     * ☄️ **Kinetic Damage & Hull Explosions:** **Fiery Orange / Almost-Red** fireballs and blast pops (`#f97316` / `#ef4444`).
4. **Act 4 — Victory Zoom-In & Tiered "Smoldering" Damage States:**
   * At the end of the fight, the camera zooms back in on the **Winner's actual surviving fleet** (up close in full sprite detail).
   * Wounded surviving ships display layered **"Smoldering" animations** scaled to the percentage of hull they lost during the battle:
     * **`100%` Hull (Pristine):** Clean sprite, steady thruster plumes.
     * **`65% – 99%` Hull (Light Scorch):** Intermittent hull sparks and thin wisps of smoke.
     * **`30% – 64%` Hull (Battle-Scarred):** Steady dark smoke plumes and small flickering orange hull fires.
     * **`1% – 29%` Hull (Critical Smolder):** Heavy smoke clouds, multiple roaring orange-red hull fires, arcing electrical shorts, and sputtering thrusters.
   * Post-battle salvage & auto-upgrades (`C → B → A → S`) are always executed **post-fight** (after the final round concludes), never between rounds.

---

## 5. Post-Battle Scrap & Auto-Upgrade Processor

### Winner-Takes-All Salvage Rates
Only the **winner** of a battle sweeps the debris field for Scrap. Every ship destroyed in the battle (both Attacker and Defender wrecks) contributes to the salvage pool:
* **If Aggressor Wins:** **`15% – 25%`** of destroyed ships are salvaged.
* **If Defender Wins:** **`22% – 32%`** of destroyed ships are salvaged *(Home-Turf Salvage Bonus)*.
* **Unspent Bay Scraps Lost on Defeat:** Any unmatched scraps sitting in a garrison's hangar bay are permanently destroyed if that garrison is wiped out.

### NPC Wreck vs. Player Wreck Scrap Value (2x PvP Rule)
* **Salvaged NPC Hull:** Yields **`1 Scrap`** (`0.5` of an upgrade or rebuild — requires `2:1`).
* **Salvaged Player Hull:** Yields **`2 Scraps`** (`1.0` full upgrade or rebuild — upgrades/rebuilds at **`1:1`**!).
* *Anti-Exploit Math:* Even at max Defender salvage (`32%`) and `2x` Player Scrap (`2 × 0.32 = 0.64 < 1.0`), every battle remains net-deflationary, burning at least `36%–50%+` of all hulls involved and preventing alt-feeding loops.

### Strict Auto-Processing Order (Per `[Affinity + Class]` Bucket)
1. **Priority 1 — Upgrade Existing Working Ships (`C → B → A → S`):**
   * `2 Matching Scraps` *(or `1 Salvaged Player Hull`)* + `1 Matching Working Ship` ➡️ **Upgrades that ship by +1 Class**.
   * Processed from `C → B → A → S` so promoted ships can chain-upgrade if higher-tier scrap is also present.
2. **Priority 2 — Rebuild Whole Ships (`2 Scraps = 1 Ship`):**
   * Once no matching working ships remain in that tier (or for `Class S` scraps, since `S` is max rank), every remaining pair of `2 Matching Scraps` *(or `1 Salvaged Player Hull`)* combines into **`1 Working Ship`** of that exact `[Affinity + Class]`.
3. **Priority 3 — Leftover Odd Scrap:**
   * At most `1 leftover Scrap` per bucket remains in the winner's salvage bay, ready for the next battle or peer-to-peer player trading.

---

## 6. Procedural Star Map & The Base-28 "Jesus Lizard" Generator

### Base-28 4-Character System ID (`614,656` Total Capacity)
* In honor of *The Jesus Lizard*, internal system IDs are 4-character codes generated using **Base-28**:
  * Alphabet: `a–z` (26 lowercase) + `A` + `Z` (2 uppercase) = **28 symbols**.
  * Total Unique Combinations: $28^4 = \mathbf{614,656}$ total systems.
* Split into `1 PvE + 1 PvP` pairs = **`307,328 PvE Systems`** and **`307,328 PvP Systems`**.

### Hidden ID + Permanent Oxford Dictionary Name
* Players **never see** the raw 4-character code (e.g., `hgZl`).
* When a code is minted in the database, it is permanently paired with a unique random word from the **Oxford Dictionary** (e.g., **"Biscuit System"**, **"Anvil System"**). Neither the Base-28 code nor the dictionary word can ever be reused.

### On-Demand Spawning & Active Queue Rotation (`PvE` vs. `PvP`)
The galaxy never spawns empty dead systems ahead of time. Currently active systems always float to the top of the rotation:

1. **When a Player Selects `PvE`:**
   * **Active PvE List:** Displays all known **PvE Systems** currently occupied by NPCs (ready to attack).
   * **Respawn Queue List:** Also displays the queue of conquered/cleared PvE systems currently on their **24-hour NPC respawn timer** (once defenders respawn, the system moves back to the Active PvE list).
   * **Frontier Spawn Trigger:** If **no** active (unattacked/occupied) PvE systems exist right now, the database immediately generates a new unique Base-28 `PvE System` + Oxford word **AND** simultaneously generates a new unique Base-28 `PvP System` + Oxford word.
2. **When a Player Selects `PvP`:**
   * Displays **only Active (Player-Occupied) PvP Systems**, **plus 1 Unoccupied PvP System** if all listed systems are full/occupied (never exposing a long list of empty PvP systems).
   * If a PvP battle ends in a `0 vs 0` mutual wipe, the PvP system recycles into the unoccupied pool.
   * If no unoccupied PvP system exists in the database and a player wants to spawn a fresh PvP system to camp, they must conquer the **PvE Frontier**, which births a new twin **PvP System**.
3. **24-Hour Computer Counter-Attack:**
   * Every 24 hours, the Computer launches an NPC attack wave against occupied systems (testing garrisons daily and feeding `22%–32%` Defender Scrap to well-defended systems, while resetting neglected ones).

---

## 7. Database Schema Blueprint (SQLite / PostgreSQL)

```sql
CREATE TABLE star_systems (
  hex_id CHAR(4) PRIMARY KEY,            -- Base-28 code (e.g. 'hgZl'), hidden from UI
  system_name VARCHAR(64) UNIQUE NOT NULL, -- Oxford Dictionary word (e.g. 'Biscuit')
  zone_type VARCHAR(3) NOT NULL CHECK (zone_type IN ('PVE', 'PVP')),
  pair_sequence INT NOT NULL,            -- Links the PvE #N and PvP #N twin spawn
  owner_ign VARCHAR(16) NULL,            -- NULL if NPC-occupied or unclaimed
  garrison_json TEXT NOT NULL,           -- JSON of defending hulls { affinity, shipClass, hp }
  scrap_bay_json TEXT NOT NULL,          -- Unspent odd scraps (wiped on garrison defeat)
  last_attacked_at TIMESTAMP NULL,
  next_npc_wave_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
