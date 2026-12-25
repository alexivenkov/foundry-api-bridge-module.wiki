# WebSocket API

The module connects to your server as a WebSocket **client**. Your server sends commands, Foundry executes them and returns results.

## Connection

The module is the WebSocket **client**. It opens two outgoing connections, authenticated with the API key from the module settings, and keeps them open for as long as the world is open on the GM's client:

| Channel | Default URL | Serves |
|---|---|---|
| MCP | `wss://foundry-mcp.com/ws` | AI assistants over MCP (`https://foundry-mcp.com/mcp` and the code-mode endpoint `https://foundry-mcp.com/mcp/code`) |
| API | `wss://api.foundry-mcp.com/v1/connect` | The public REST API at `api.foundry-mcp.com` |

- Protocol: JSON text frames, one message per frame.
- Reconnect: the delay doubles from the configured base (5 s) up to a 60 s ceiling with up to 1 s of jitter. By default the module keeps trying while the world is open (**Max Reconnect Attempts** = 0).
- Close codes (since 8.15.0): two application close codes from the server change that schedule. `4001` (reason `Missing API key` / `Invalid API key`) means the key was rejected after the upgrade: the module stops reconnecting, shows a permanent red notification and waits for the GM to fix the key and reload the world. `4002` (reason `replaced by a newer connection with the same API key`) means another Foundry client took over the key: the module waits 120 s (plus jitter) before reconnecting, without counting the wait as a backoff attempt, and shows a yellow notification. Every other code (`1000`, `1005`, `1006`, …) keeps the exponential backoff above. A server that closes without a code is treated like a network drop.
- API key format: the module normalizes the key from the settings before connecting (all whitespace and invisible characters removed, anywhere in the string) and refuses to connect when the result does not look like a key: no `pk_` prefix, characters outside `A-Za-z0-9_-+/=`, or a length outside 20..64. The server's `4001` remains the final check.
- Heartbeat: the module sends `{ "type": "ping", "ts": <ms> }` every 25 s (the first one a second after connecting) and expects `{ "type": "pong" }`. Once a server has answered a ping, an unanswered one (10 s) closes the socket and the module reconnects at once. Ping and pong frames never reach the command router.
- Legacy aliases: `roll-ability`, `roll-skill`, `roll-save`, `roll-attack`, `roll-damage`, `roll-perception`, `use-item` and `activate-item` are aliases of the `dnd5e/*` commands and require the D&D 5e system.

## Message Format

### Command (Server → Foundry)

```typescript
interface Command {
  id: string;      // Unique identifier for correlation
  type: CommandType;
  params: object;
}
```

### Response (Foundry → Server)

```typescript
interface CommandResponse {
  id: string;      // Same as command ID
  success: boolean;
  data?: object;   // Result on success
  error?: string;  // Error message on failure
}
```

### Event (Foundry → Server, since 8.19.0)

Sent only on a channel that subscribed with `subscribe-events`; see [Events](#events).

```typescript
interface EventMessage {
  type: 'event';
  event: string;   // e.g. "token-moved"; the catalogue is get-event-types
  data: object;    // small payload: ids, names, changed keys
  ts: number;      // epoch ms
  seq: number;     // per channel, from 1; a gap means events were dropped
}
```

An event has **no `id`**: it answers no command. A server that never subscribes receives none.

---

## Commands Reference

### Dice Rolling

#### roll-dice

Execute arbitrary dice formula. Formulas longer than 200 characters or rolling more than 1000 dice are rejected before evaluation (`Roll formula asks for too many dice (N > 1000)`).

**Params:**
```typescript
interface RollDiceParams {
  formula: string;      // "1d20+5", "2d6", "4d6kh3"
  showInChat?: boolean; // Display in Foundry chat (default: false)
  flavor?: string;      // Chat message flavor text
}
```

**Result:**
```typescript
interface RollResult {
  total: number;
  formula: string;
  dice: DiceResult[];
  isCritical?: boolean;
  isFumble?: boolean;
  mode?: 'advantage' | 'normal' | 'disadvantage';  // What dnd5e applied to a d20 roll (module 8.14+)
  kept?: number;                                    // The d20 result that stayed after kh/kl
}

interface DiceResult {
  type: string;     // "d20", "d6"
  count: number;
  results: number[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "roll-dice", "params": { "formula": "1d20+5", "showInChat": true } }

// Response
{ "id": "1", "success": true, "data": { "total": 18, "formula": "1d20+5", "dice": [{ "type": "d20", "count": 1, "results": [13] }] } }
```

---

#### dnd5e/roll-skill

Roll a D&D 5e skill check.

> **Naming (v8.6.0+):** This is the canonical, system-namespaced command (`<system>/<command>`). The legacy `roll-skill` name still works as a **deprecated alias** that routes to the same handler, so existing integrations are unaffected — new integrations should prefer `dnd5e/roll-skill`.

**Params:**
```typescript
interface RollSkillParams {
  actorId: string;
  skill: SkillKey;       // See skill keys table
  advantage?: boolean;     // Roll 2d20kh (module 8.13+)
  disadvantage?: boolean;  // Roll 2d20kl; both flags at once → validation error
  showInChat?: boolean;
}
```

**Skill Keys:**

| Key | Skill | Key | Skill |
|-----|-------|-----|-------|
| `acr` | Acrobatics | `med` | Medicine |
| `ani` | Animal Handling | `nat` | Nature |
| `arc` | Arcana | `prc` | Perception |
| `ath` | Athletics | `prf` | Performance |
| `dec` | Deception | `per` | Persuasion |
| `his` | History | `rel` | Religion |
| `ins` | Insight | `slt` | Sleight of Hand |
| `itm` | Intimidation | `ste` | Stealth |
| `inv` | Investigation | `sur` | Survival |

**Example:**
```json
// Canonical name (v8.6.0+); the legacy "roll-skill" is still accepted as a deprecated alias
{ "id": "2", "type": "dnd5e/roll-skill", "params": { "actorId": "abc123", "skill": "ste" } }
{ "id": "3", "type": "dnd5e/roll-skill", "params": { "actorId": "abc123", "skill": "ste", "disadvantage": true } }
```

---

#### dnd5e/roll-save

Roll a D&D 5e saving throw.

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `roll-save` still works as a **deprecated alias** routing to the same handler.

**Params:**
```typescript
interface RollSaveParams {
  actorId: string;
  ability: AbilityKey;   // "str", "dex", "con", "int", "wis", "cha"
  advantage?: boolean;     // Roll 2d20kh (module 8.13+)
  disadvantage?: boolean;  // Roll 2d20kl; both flags at once → validation error
  showInChat?: boolean;
}
```

---

#### dnd5e/roll-ability

Roll a D&D 5e ability check.

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `roll-ability` still works as a **deprecated alias** routing to the same handler.

**Params:**
```typescript
interface RollAbilityParams {
  actorId: string;
  ability: AbilityKey;
  advantage?: boolean;     // Roll 2d20kh (module 8.13+)
  disadvantage?: boolean;  // Roll 2d20kl; both flags at once → validation error
  showInChat?: boolean;
}
```

---

#### dnd5e/roll-attack

Roll an attack with a weapon/spell.

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `roll-attack` still works as a **deprecated alias** routing to the same handler.

**Params:**
```typescript
interface RollAttackParams {
  actorId: string;
  itemId: string;        // Weapon/spell item ID
  advantage?: boolean;
  disadvantage?: boolean;
  showInChat?: boolean;
}
```

With Midi-QOL active the flags are also passed as `midiOptions.advantage/disadvantage` and `midiOptions.workflowOptions.advantage/disadvantage` (module 8.14+): Midi rebuilds `advantage` from its own tracker, which only reads those. The result's `mode` and `kept` show what was applied.

---

#### dnd5e/roll-damage

Roll damage for a weapon/spell.

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `roll-damage` still works as a **deprecated alias** routing to the same handler.

**Params:**
```typescript
interface RollDamageParams {
  actorId: string;
  itemId: string;
  critical?: boolean;    // Double dice
  showInChat?: boolean;
}
```

---

#### dnd5e/roll-perception

Roll the actor's Perception (`prc`) skill check. Returns the standard `RollResult`. The bare `roll-perception` is a legacy alias.

**Params:**
```typescript
interface RollPerceptionParams {
  actorId: string;
  advantage?: boolean;     // Roll 2d20kh (module 8.13+)
  disadvantage?: boolean;  // Roll 2d20kl; both flags at once → validation error
  showInChat?: boolean;
}
```

**Example:**
```json
{ "id": "1", "type": "dnd5e/roll-perception", "params": { "actorId": "abc123", "showInChat": true } }
```

---

#### Changes to existing commands (8.19.0)

**roll-dice** gains optional params (all validated strictly; an unknown `visibility` is a validation error, an empty or null `tokenId` / `actorId` / `sceneId` reads as absent):

```typescript
type ChatVisibility = 'public' | 'gm' | 'blind' | 'self';  // public: everyone; gm: the GMs; blind: like gm, the author does not see the content; self: only the GM running the module
type RollDataValues = Record<string, unknown>;             // values for @path references

interface RollDiceParams {
  // ...existing params
  visibility?: ChatVisibility;  // Who sees the posted roll; the GM's own roll mode when omitted. Matters only with showInChat
  actorId?: string;             // The actor who rolls: its roll data feeds @path references and it speaks the posted roll
  tokenId?: string;             // A token's actor instead; a token id wins over an actor id
  sceneId?: string;             // The token's scene; the active scene when omitted
  alias?: string;               // Name the posted roll is spoken under; without an actor or token it names no actor or token at all
  data?: RollDataValues;        // Values for @path references, layered over the actor's roll data (a top-level key replaces the actor's key of the same name)
}
```

Unresolved `@` references: when an actor, a token or `data` is given, a reference the roll data does not set is refused (`Roll formula references data that is not set: @abilities.str.mod`) instead of rolling as 0. Without any of them the core rolls an unset reference as 0, as before. The result is unchanged.

DAE's `dae.eval(` marker: DAE wraps Foundry's formula substitution and runs the text inside `dae.eval(…)` as JavaScript. While **Allow Script Macros** is off, every command whose params contain `dae.eval(` anywhere — a formula here, in `validate-roll-formula`, `simulate-roll` or `roll-on-table`, or an inline roll in chat or journal text — is refused with `Script macros are disabled: params.<path> makes DAE run JavaScript. …`.

---

#### validate-roll-formula

Checks whether a formula can be parsed and evaluated, without rolling it and without posting anything. A formula over 200 characters or asking for more than 1000 dice is reported as `valid: false` rather than refused. Roll data comes from `actorId` / `tokenId` (a token id wins) and is layered with `data`.

**Params:**
```typescript
interface ValidateRollFormulaParams {
  formula: string;
  actorId?: string;
  tokenId?: string;
  sceneId?: string;          // The token's scene; the active scene when omitted
  data?: RollDataValues;     // Layered over the actor's roll data
}
```

**Result:**
```typescript
interface ValidateRollFormulaResult {
  formula: string;                  // As checked, trimmed
  valid: boolean;                   // Parses and evaluates (roll data substituted when given) within 200 characters / 1000 dice
  reason: string | null;            // Why it is not valid; null when it is
  unresolvedReferences: string[];   // @path references the roll data does not set; all of them when no roll data is given
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "validate-roll-formula", "params": { "formula": "1d20 + @abilities.str.mod", "actorId": "abc123" } }

// Response
{ "id": "1", "success": true, "data": { "formula": "1d20 + @abilities.str.mod", "valid": true, "reason": null, "unresolvedReferences": [] } }
```

---

#### simulate-roll

Rolls a formula many times to get its distribution. Nothing is posted to the chat. Every `@` reference must be set by the actor, the token or `data`; an unset one is an error (`Roll formula references data that is not set: ...`). A simulation asking for more than 100000 dice in all is refused (`Simulation asks for too many dice (N > 100000); lower the iterations`).

**Params:**
```typescript
interface SimulateRollParams {
  formula: string;
  iterations?: number;       // 1-1000, default 100
  actorId?: string;
  tokenId?: string;          // Wins over actorId
  sceneId?: string;          // The token's scene; the active scene when omitted
  data?: RollDataValues;
}
```

**Result:**
```typescript
interface SimulateRollResult {
  formula: string;      // As given, trimmed
  iterations: number;
  totals: number[];     // The total of every roll, in the order rolled
  min: number;
  max: number;
  mean: number;         // Rounded to two decimals
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "simulate-roll", "params": { "formula": "2d6+3", "iterations": 5 } }

// Response
{ "id": "2", "success": true, "data": { "formula": "2d6+3", "iterations": 5, "totals": [9, 12, 7, 10, 15], "min": 7, "max": 15, "mean": 10.6 } }
```

---

---

### World Info

#### dnd5e/filter-compendium-actors

Specification-based search over **Actor compendium packs** (bestiaries) with the `filter-actors` filter surface. D&D 5e worlds only (`Operation … is not supported by game system '<world>'` otherwise). World-only filters (`folder`, `hasPlayerOwner`, `currentHp`) are intentionally absent.

**Params:**
```typescript
interface FilterCompendiumActorsParams {
  packIds?: string[];          // Explicit Actor packs (unknown/wrong-type pack → error); omitted → all Actor packs
  name?: string;               // Substring, case-insensitive
  type?: string[];             // "character" | "npc" | "vehicle" | "group"
  creatureType?: string[];     // 14 D&D creature types, e.g. ["undead"]
  size?: string[];             // "tiny" | "sm" | "med" | "lg" | "huge" | "grg"
  disposition?: string[];      // "hostile" | "neutral" | "friendly" | "secret"
  cr?: { min?: number; max?: number };       // Bounds must be legal CRs (0, 0.125, 0.25, 0.5, 1..30)
  level?: { min?: number; max?: number };    // Character levels
  maxHp?: { min?: number; max?: number };
  ac?: { min?: number; max?: number };
  abilities?: { str?: {min?: number; max?: number}; /* dex, con, int, wis, cha */ };
  limit?: number;              // 1..200, default 50
  offset?: number;
}
```

**Result:**
```typescript
interface FilterCompendiumActorsResult {
  results: { id: string; name: string; packId: string; uuid: string }[];
  total: number;
  hasMore: boolean;
}
```

**Example:**
```json
{ "id": "1", "type": "dnd5e/filter-compendium-actors",
  "params": { "creatureType": ["undead"], "cr": { "min": 5, "max": 10 } } }
```

---

#### dnd5e/filter-compendium-items

The `filter-items` surface over **Item compendium packs**: `type` (13 D&D item types), `rarity`, `spellSchool`, `requiresAttunement`, `identified`, `hasActivities`, `isContainer`, `weight`/`price`/`spellLevel` ranges, plus `packIds`/`name`/`limit`/`offset` as above (the world-only `folder` filter is absent). Result shape matches `dnd5e/filter-compendium-actors` — entries carry `packId` and `uuid` for follow-up `get-compendium-document` / import calls.

```json
{ "id": "1", "type": "dnd5e/filter-compendium-items",
  "params": { "type": ["spell"], "spellLevel": { "min": 1, "max": 3 }, "spellSchool": ["evocation"] } }
```

---

#### get-world-info

Get information about the current Foundry world, system, version, entity counts, and available compendiums.

**Params:**
```typescript
// No parameters required
interface GetWorldInfoParams {}
```

**Result:**
```typescript
interface WorldInfoResult {
  world: WorldInfoData;
  counts: WorldCounts;
  compendiumMeta: CompendiumMetaSummary[];
}

interface WorldInfoData {
  id: string;
  title: string;
  system: string;            // e.g., "dnd5e"
  systemVersion: string;     // e.g., "4.3.0"
  foundryVersion: string;    // e.g., "13.331"
}

interface WorldCounts {
  journals: number;
  actors: number;
  items: number;
  scenes: number;
}

interface CompendiumMetaSummary {
  id: string;                // e.g., "dnd5e.monsters"
  label: string;             // e.g., "Monsters (SRD)"
  type: string;              // "Actor", "Item", "JournalEntry", etc.
  system: string;
  count: number;             // Number of entries in the compendium
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-world-info", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "world": {
      "id": "my-campaign",
      "title": "Curse of Strahd",
      "system": "dnd5e",
      "systemVersion": "4.3.0",
      "foundryVersion": "13.331"
    },
    "counts": { "journals": 42, "actors": 85, "items": 120, "scenes": 15 },
    "compendiumMeta": [
      { "id": "dnd5e.monsters", "label": "Monsters (SRD)", "type": "Actor", "system": "dnd5e", "count": 325 },
      { "id": "dnd5e.items", "label": "Items (SRD)", "type": "Item", "system": "dnd5e", "count": 680 }
    ]
  }
}
```

---

#### Changes to existing commands (8.19.0)

**`get-world-info`** result gained six fields; `world`, `counts` and `compendiumMeta` are unchanged.

```typescript
interface WorldInfoResult {
  // ...existing fields...
  modules: WorldModuleSummary[];       // Active modules only
  activeScene: WorldActiveScene | null;
  users: WorldUserSummary[];
  paused: boolean | null;              // Null while the game is still loading
  worldTime: number | null;            // Seconds; null while the game is still loading
}

interface WorldModuleSummary {
  id: string;
  title: string;
  version: string;
}

interface WorldActiveScene {
  id: string;
  name: string;
}

interface WorldUserSummary {
  id: string;
  name: string;
  isGM: boolean;
  active: boolean;                     // Connected right now
}
```

**Example (added fields only):**
```json
{
  "modules": [{ "id": "midi-qol", "title": "Midi QOL", "version": "13.0.5" }],
  "activeScene": { "id": "scn123", "name": "Tavern" },
  "users": [{ "id": "usr1", "name": "Gamemaster", "isGM": true, "active": true }],
  "paused": false,
  "worldTime": 43200
}
```

---

---

### Actor Management

#### get-actors

Get a summary list of all actors in the world.

**Params:**
```typescript
// No parameters required
interface GetActorsParams {}
```

**Result:**
```typescript
type GetActorsResult = ActorSummary[];

interface ActorSummary {
  id: string;
  name: string;
  type: string;    // "character", "npc", "vehicle", etc.
  img: string;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-actors", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    { "id": "actor-1", "name": "Aragorn", "type": "character", "img": "portraits/aragorn.png" },
    { "id": "actor-2", "name": "Goblin", "type": "npc", "img": "tokens/goblin.png" }
  ]
}
```

---

#### get-actor

Get detailed information about a single actor, including system data and items.

**Params:**
```typescript
interface GetActorParams {
  actorId: string;
}
```

**Result:**
```typescript
interface ActorDetailResult {
  id: string;
  name: string;
  type: string;
  img: string;
  system: Record<string, unknown>;  // Full system data (abilities, HP, AC, etc.)
  items: ItemSummary[];
}

interface ItemSummary {
  id: string;
  name: string;
  type: string;
  img: string;
  system: Record<string, unknown>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-actor", "params": { "actorId": "actor-1" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "actor-1",
    "name": "Aragorn",
    "type": "character",
    "img": "portraits/aragorn.png",
    "system": {
      "abilities": { "str": { "value": 18 }, "dex": { "value": 14 } },
      "attributes": { "hp": { "value": 85, "max": 85 }, "ac": { "value": 18 } }
    },
    "items": [
      { "id": "item-1", "name": "Longsword", "type": "weapon", "img": "icons/sword.png", "system": {} }
    ]
  }
}
```

---

#### filter-actors

Search for actors with structured D&D 5e-aware filters. All filters combined with AND, multiple values within array filters with OR. Returns minimal `{ id, name }` summaries — use `get-actor` for details.

**Params:**
```typescript
interface FilterActorsParams {
  // String filters
  name?: string;                          // substring, case-insensitive, trimmed
  type?: string[];                        // strict enum: 'character' | 'npc' | 'vehicle' | 'group'
  creatureType?: string[];                // 14 SRD types: 'aberration', 'beast', 'celestial', 'construct',
                                          // 'dragon', 'elemental', 'fey', 'fiend', 'giant', 'humanoid',
                                          // 'monstrosity', 'ooze', 'plant', 'undead'
  size?: string[];                        // strict codes: 'tiny' | 'sm' | 'med' | 'lg' | 'huge' | 'grg'
  disposition?: string[];                 // 'hostile' | 'neutral' | 'friendly' | 'secret'

  // Boolean
  hasPlayerOwner?: boolean;

  // Numeric range filters (inclusive bounds, both fields optional)
  cr?: { min?: number; max?: number };    // strict D&D values: 0, 0.125, 0.25, 0.5, 1, 2, ..., 30
  level?: { min?: number; max?: number }; // integer ≥ 0 (PC level)
  maxHp?: { min?: number; max?: number };
  currentHp?: { min?: number; max?: number };
  ac?: { min?: number; max?: number };
  abilities?: {
    str?: { min?: number; max?: number };
    dex?: { min?: number; max?: number };
    con?: { min?: number; max?: number };
    int?: { min?: number; max?: number };
    wis?: { min?: number; max?: number };
    cha?: { min?: number; max?: number };
  };

  // Folder
  folder?: {
    id?: string;
    name?: string;
    recursive?: boolean;     // default false
  };

  // Pagination
  limit?: number;            // 1-200, default 50
  offset?: number;           // ≥ 0, default 0
}
```

**Result:**
```typescript
interface FilterActorsResult {
  results: Array<{ id: string; name: string }>;
  total: number;             // total count after filtering, before pagination
  hasMore: boolean;          // total > offset + results.length
}
```

**Behavior notes:**
- All filters combine via AND. Within array filters, values combine via OR.
- "Silent exclude": if an actor lacks the field being filtered (e.g. PC has no CR, vehicle has no abilities), it's excluded from results without error.
- Sorting: name ASC, id as tiebreaker. Stable across pages.
- No filters → returns full list paginated (use `get-actors` for the simpler full-list contract).
- Strict validation: invalid CR values, out-of-range limits, unknown enum values produce errors with descriptive messages.
- World actors only (compendium search is a separate concern).
- Pathfinder 1e (since 8.20.0): `cr` is read from `details.cr.total` (compendium data: `details.cr.base`), `ac` from `attributes.ac.normal.total`, `level` from `details.level.value`. pf1's CR 1/3 and 1/6 (stored as 0.3375 and 0.1625) fall inside a range such as 0.25–0.5.

**Examples:**
```json
// Find CR 1/4 monsters in the "Goblins" folder
{
  "id": "1",
  "type": "filter-actors",
  "params": {
    "type": ["npc"],
    "cr": { "min": 0.25, "max": 0.25 },
    "folder": { "name": "Goblins", "recursive": true }
  }
}

// Find tough hostile dragons (CR 15+, AC 18+)
{
  "id": "2",
  "type": "filter-actors",
  "params": {
    "creatureType": ["dragon"],
    "disposition": ["hostile"],
    "cr": { "min": 15 },
    "ac": { "min": 18 }
  }
}

// Find PCs by name fragment
{
  "id": "3",
  "type": "filter-actors",
  "params": {
    "type": ["character"],
    "name": "fro"
  }
}

// Response (minimal entries — call get-actor for details)
{
  "id": "3",
  "success": true,
  "data": {
    "results": [
      { "id": "actor-frodo", "name": "Frodo Baggins" }
    ],
    "total": 1,
    "hasMore": false
  }
}

// Pagination through a large set
{
  "id": "4",
  "type": "filter-actors",
  "params": {
    "type": ["npc"],
    "limit": 50,
    "offset": 100
  }
}
```

---

#### create-actor

Create a new actor in the world.

**Params:**
```typescript
interface CreateActorParams {
  name: string;
  type: string;           // "character", "npc", "vehicle", etc.
  folder?: string;        // Folder ID
  img?: string;           // Portrait image path
  system?: object;        // System-specific data (abilities, hp, etc.)
}
```

**Result:**
```typescript
interface ActorResult {
  id: string;
  uuid: string;
  name: string;
  type: string;
  img: string;
  folder: string | null;
}
```

**Example:**
```json
// Command - create NPC
{
  "id": "1",
  "type": "create-actor",
  "params": {
    "name": "Goblin Archer",
    "type": "npc",
    "system": {
      "abilities": { "str": { "value": 8 }, "dex": { "value": 14 } },
      "attributes": { "hp": { "value": 7, "max": 7 } }
    }
  }
}

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "actor-xyz",
    "uuid": "Actor.actor-xyz",
    "name": "Goblin Archer",
    "type": "npc",
    "img": "icons/svg/mystery-man.svg",
    "folder": null
  }
}
```

---

#### create-actor-from-compendium

Import actor from a compendium pack.

**Params:**
```typescript
interface CreateActorFromCompendiumParams {
  packId: string;         // Compendium ID, e.g., "dnd5e.monsters"
  actorId: string;        // Actor ID within compendium
  name?: string;          // Override name
  folder?: string;        // Target folder ID
}
```

**Result:** `ActorResult`

**Example:**
```json
// Command - import Goblin from SRD
{
  "id": "1",
  "type": "create-actor-from-compendium",
  "params": {
    "packId": "dnd5e.monsters",
    "actorId": "goblin-id-in-compendium",
    "name": "Sneaky Goblin"
  }
}
```

---

#### update-actor

Update actor properties.

**Params:**
```typescript
interface UpdateActorParams {
  actorId?: string;       // World actor. Either this or tokenId is required.
  tokenId?: string;       // One token's actor instead (module 8.14+): the synthetic actor of an unlinked token
  sceneId?: string;       // Scene the token is on; defaults to the active scene
  name?: string;
  img?: string;
  folder?: string;
  system?: object;        // Partial update of system data
}
```

**Result:** `ActorResult`, with `tokenId` echoed when a token was addressed.

**Example:**
```json
// Command - update HP
{
  "id": "1",
  "type": "update-actor",
  "params": {
    "actorId": "abc123",
    "system": {
      "attributes": { "hp": { "value": 25 } }
    }
  }
}
```

---

#### dnd5e/apply-damage

Apply damage through dnd5e's `Actor5e#applyDamage` (module 8.14+): temp HP absorbs it first, and resistances, immunities and vulnerabilities apply when a damage type is given. The bare `apply-damage` is an alias.

**Params:**
```typescript
interface ApplyDamageParams {
  actorId?: string;       // World actor. Either this or tokenId is required.
  tokenId?: string;       // One token's actor: an unlinked token takes the hit alone
  sceneId?: string;       // Defaults to the active scene
  amount: number;         // Before resistances
  type?: string;          // dnd5e damage type: "slashing", "fire", …
}
```

**Result:**
```typescript
interface HitPointsChangeResult {
  actorId: string;
  tokenId?: string;
  hpBefore: number;
  hpAfter: number;
  tempBefore: number;
  tempAfter: number;
  maxHp: number;
}
```

**Example:**
```json
{ "id": "1", "type": "apply-damage", "params": { "tokenId": "goblin-3", "amount": 7, "type": "slashing" } }
```

---

#### dnd5e/apply-healing

Heal through `Actor5e#applyDamage` with the `healing` type (module 8.14+). The bare `apply-healing` is an alias.

**Params:** `{ actorId?: string, tokenId?: string, sceneId?: string, amount: number }`

**Result:** `HitPointsChangeResult` (see `dnd5e/apply-damage`).

---

#### delete-actor

Delete actor from the world.

**Params:**
```typescript
interface DeleteActorParams {
  actorId: string;
}
```

**Result:** `DeleteResult`

---

### Chat Messages

#### send-chat-message

Send a message to Foundry VTT chat. Supports in-character, out-of-character, and emote styles. Can optionally whisper to specific users.

**Params:**
```typescript
interface SendChatMessageParams {
  content: string;          // Message text (HTML supported)
  speaker?: string;         // Speaker alias override
  actorId?: string;         // Actor ID — sets speaker to actor's name
  flavor?: string;          // Flavor text shown above the message
  whisperTo?: string[];     // User IDs to whisper to
  type?: 'ic' | 'ooc' | 'emote';  // Message style (default: standard)
}
```

**Result:**
```typescript
interface SendChatMessageResult {
  messageId: string;
  sent: boolean;
}
```

**Example:**
```json
// Command - in-character speech
{
  "id": "1",
  "type": "send-chat-message",
  "params": {
    "content": "You shall not pass!",
    "actorId": "gandalf-actor-id",
    "type": "ic"
  }
}

// Response
{ "id": "1", "success": true, "data": { "messageId": "msg-001", "sent": true } }

// Command - whisper to player
{
  "id": "2",
  "type": "send-chat-message",
  "params": {
    "content": "You notice a hidden trap in the floor.",
    "whisperTo": ["player-user-id"],
    "flavor": "Perception DC 15"
  }
}
```

---

#### get-chat-messages

Retrieve chat messages with filtering and pagination. Returns messages from most recent, with configurable limit.

**Params:**
```typescript
interface GetChatMessagesParams {
  limit?: number;           // Number of messages to return (default: 20, max: 100)
  since?: string;           // Message ID — return messages after this one
  before?: string;          // Message ID — return messages before this one
  includeRolls?: boolean;   // Include roll formula/total summaries (default: false)
  authorId?: string;        // Filter by author user ID
  actorId?: string;         // Filter by speaker actor ID
  type?: 'ic' | 'ooc' | 'emote' | 'roll';  // Filter by message style
  search?: string;          // Full-text search in message content
}
```

**Result:**
```typescript
interface GetChatMessagesResult {
  messages: ChatMessageData[];
  total: number;            // Total messages in chat log
  hasMore: boolean;         // More messages available beyond limit
}

interface ChatMessageData {
  id: string;
  timestamp: number;
  author: {
    userId: string;
    name: string;
  };
  speaker: ChatMessageSpeaker;
  content: string;          // HTML stripped to plain text
  flavor: string | null;
  style: 'other' | 'ooc' | 'ic' | 'emote';
  isRoll: boolean;
  rolls?: ChatMessageRollSummary[];   // Only when includeRolls: true
  whisper: string[];
  isWhisper: boolean;
}

interface ChatMessageSpeaker {
  alias: string;
  actorId: string | null;
  tokenId: string | null;
}

interface ChatMessageRollSummary {
  formula: string;
  total: number;
}
```

**Example:**
```json
// Command - get last 10 messages with rolls
{
  "id": "1",
  "type": "get-chat-messages",
  "params": { "limit": 10, "includeRolls": true }
}

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "messages": [
      {
        "id": "msg-100",
        "timestamp": 1713200000,
        "author": { "userId": "gm-user", "name": "Game Master" },
        "speaker": { "alias": "GM", "actorId": null, "tokenId": null },
        "content": "Roll for initiative!",
        "flavor": null,
        "style": "ooc",
        "isRoll": false,
        "whisper": [],
        "isWhisper": false
      }
    ],
    "total": 250,
    "hasMore": true
  }
}

// Command - search for messages mentioning "dragon"
{ "id": "2", "type": "get-chat-messages", "params": { "search": "dragon", "limit": 5 } }
```

---

#### update-chat-message

Update the content or flavor of an existing chat message.

**Params:**
```typescript
interface UpdateChatMessageParams {
  messageId: string;
  content?: string;         // New message content
  flavor?: string;          // New flavor text
}
```

**Result:**
```typescript
interface SendChatMessageResult {
  messageId: string;
  sent: boolean;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "update-chat-message", "params": { "messageId": "msg-100", "content": "Updated text" } }

// Response
{ "id": "1", "success": true, "data": { "messageId": "msg-100", "sent": true } }
```

---

#### delete-chat-message

Delete a single chat message by ID.

**Params:**
```typescript
interface DeleteChatMessageParams {
  messageId: string;
}
```

**Result:** `DeleteResult`

**Example:**
```json
{ "id": "1", "type": "delete-chat-message", "params": { "messageId": "msg-100" } }
{ "id": "1", "success": true, "data": { "deleted": true } }
```

---

#### clear-chat

Delete all messages from the chat log.

**Params:**
```typescript
// No parameters required
```

**Result:**
```typescript
interface ClearChatResult {
  deletedCount: number;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "clear-chat", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "deletedCount": 142 } }
```

---

#### export-chat

Export the entire chat log as text or JSON.

**Params:**
```typescript
interface ExportChatParams {
  format?: 'text' | 'json';  // Default: 'text'
}
```

**Result:**
```typescript
interface ExportChatResult {
  content: string;           // Exported content (plain text or JSON string)
  messageCount: number;
}
```

**Example:**
```json
// Command - export as text
{ "id": "1", "type": "export-chat", "params": { "format": "text" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "content": "[Game Master] Roll for initiative!\n[Aragorn] I attack the goblin!",
    "messageCount": 2
  }
}

// Command - export as JSON
{ "id": "2", "type": "export-chat", "params": { "format": "json" } }
```

---

#### Changes to existing commands (8.19.0)

**send-chat-message** gains optional params. They are validated strictly (an unknown `visibility`, or an empty entry in `recipients`, is a validation error; an empty or null `tokenId` / `sceneId` reads as absent):

```typescript
type ChatVisibility = 'public' | 'gm' | 'blind' | 'self';  // public: everyone; gm: the GMs, or the recipients when there are any; blind: like gm, the author does not see the content; self: only the GM running the module

interface SendChatMessageParams {
  // ...existing params
  visibility?: ChatVisibility;  // Applied over the recipients the way the core applies its roll modes
  recipients?: string[];        // Whisper recipients by user id or user name, or 'gm', 'players', a player's character name (as the core's /whisper reads them); added to whisperTo
  tokenId?: string;             // The token that speaks the message
  sceneId?: string;             // The token's scene; the active scene when omitted
  alias?: string;               // The name the message is spoken under
}
```

Rules:
- `gm` and `blind` keep the whisper recipients (`whisperTo` plus `recipients`) and fall back to the GMs when there are none. `public` and `self` combined with recipients are refused (`Visibility 'public' cannot be combined with whisper recipients`).
- A `recipients` entry matching no user is refused (`Whisper recipient not found: Bob`).
- Speaker precedence: `tokenId` wins over `actorId`, which wins over `speaker` (the free-text name). `alias` is always the name spoken under and wins over the token's or actor's name and over `speaker`. With `alias` and no token or actor, the message names no actor or token at all, not the token the GM happens to control.
- A `tokenId` that is not on the scene is refused (`Token not found: <id>`).

**get-chat-messages** — each message in the result gains a field:

```typescript
interface ChatMessageData {
  // ...existing fields
  blind: boolean;  // A blind message (roll): its content is hidden from its author unless a GM
}
```

---

---

### Journal Management

#### get-journals

Get a list of all journal entries in the world. With `light: true` the result is an index without page text, which is what the server uses for lists and search.

**Params:**
```typescript
interface GetJournalsParams {
  light?: boolean;   // Index only: pages carry id/name/type/src but no text, markdown or enrichedText,
                     // and enrichment is skipped — fast on large worlds (module 8.12+)
}
```

**Result:**
```typescript
type GetJournalsResult = JournalData[];

interface JournalData {
  id: string;
  uuid: string;
  name: string;
  folder: string | null;
  pages: JournalPageData[];
}

interface JournalPageData {
  id: string;
  name: string;
  type: string;           // "text", "image", "video", "pdf"
  text: string | null;
  markdown: string | null;
  enrichedText: string | null;  // Foundry-enriched HTML (@UUID links resolved, inline rolls, etc.)
  src: string | null;           // Source URL for image/video/pdf pages
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-journals", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    {
      "id": "journal-1",
      "uuid": "JournalEntry.journal-1",
      "name": "Session Notes",
      "folder": null,
      "pages": [
        { "id": "page-1", "name": "Session 1", "type": "text", "text": "<p>The party met at the tavern...</p>", "markdown": null }
      ]
    }
  ]
}
```

---

#### get-journal

Get a single journal entry with full page content.

**Params:**
```typescript
interface GetJournalParams {
  journalId: string;
}
```

**Result:** `JournalData`

**Example:**
```json
{ "id": "1", "type": "get-journal", "params": { "journalId": "journal-1" } }
```

---

#### create-journal

Create new journal entry.

**Params:**
```typescript
interface CreateJournalParams {
  name: string;
  folder?: string;              // Folder ID
  content?: string;             // HTML content for first page
  pageType?: "text" | "image" | "video" | "pdf";
}
```

**Result:**
```typescript
interface JournalResult {
  id: string;
  name: string;
  folder: string | null;
  pages: JournalPageResult[];
}
```

---

#### update-journal

Update journal properties.

**Params:**
```typescript
interface UpdateJournalParams {
  journalId: string;
  name?: string;
  folder?: string;
}
```

---

#### delete-journal

Delete journal entry.

**Params:**
```typescript
interface DeleteJournalParams {
  journalId: string;
}
```

**Result:**
```typescript
interface DeleteResult {
  deleted: boolean;
}
```

---

#### create-journal-page

Add page to existing journal.

**Params:**
```typescript
interface CreateJournalPageParams {
  journalId: string;
  name: string;
  type?: "text" | "image" | "video" | "pdf";
  content?: string;              // HTML for text pages
  src?: string;                  // Source URL for image/video/pdf pages
}
```

---

#### update-journal-page

Update page content.

**Params:**
```typescript
interface UpdateJournalPageParams {
  journalId: string;
  pageId: string;
  name?: string;
  content?: string;
  src?: string;                  // Source URL for image/video/pdf pages
}
```

---

#### delete-journal-page

Remove page from journal.

**Params:**
```typescript
interface DeleteJournalPageParams {
  journalId: string;
  pageId: string;
}
```

---

#### show-journal

Show a journal entry or specific page to players. Pushes the journal to their screens.

**Params:**
```typescript
interface ShowJournalParams {
  journalId: string;
  pageId?: string;         // Show specific page (default: entire journal)
  force?: boolean;         // Override permissions (default: false)
  users?: string[];        // Specific user IDs (default: all players)
}
```

**Result:**
```typescript
interface ShowJournalResult {
  shown: boolean;
  journalId: string;
  journalName: string;
  pageId?: string;
}
```

**Example:**
```json
// Command - show journal to all players
{ "id": "1", "type": "show-journal", "params": { "journalId": "journal-quest" } }

// Response
{ "id": "1", "success": true, "data": { "shown": true, "journalId": "journal-quest", "journalName": "Quest Log" } }

// Command - show specific page, force override permissions
{
  "id": "2",
  "type": "show-journal",
  "params": {
    "journalId": "journal-quest",
    "pageId": "page-handout",
    "force": true
  }
}

// Command - show to specific player
{
  "id": "3",
  "type": "show-journal",
  "params": {
    "journalId": "journal-secret",
    "users": ["player-rogue-id"]
  }
}
```

---

#### Changes to existing commands (8.19.0)

**create-journal-page** and **update-journal-page** gain optional layout params; on update an absent field is kept:

```typescript
interface JournalPageOptionsParams {
  caption?: string | null;                 // Image pages: the caption under the image; null removes it
  format?: 'html' | 'markdown';            // Text pages (see the markdown rules below)
  markdown?: string;                       // Text pages: the markdown source. Sending it makes the page a markdown page
  title?: { show?: boolean; level?: number };  // level 1-6
  sort?: number;                           // Integer order of the page in its journal (Foundry steps by 100000)
  categoryId?: string | null;              // Foundry 13+: a category of the same journal; null = uncategorized
  video?: {                                // Video pages; partial
    controls?: boolean;
    loop?: boolean;
    autoplay?: boolean;
    volume?: number;                       // 0-1
    timestamp?: number | null;             // Seconds, >= 0; null = the beginning
    width?: number | null;                 // Pixels, a positive integer; null = the video's own size
    height?: number | null;
  };
}
```

Markdown rules: Foundry renders a markdown page's HTML from its `markdown`, so the three text fields must agree. `format: 'markdown'` needs `markdown` in the same call; `markdown` cannot be combined with `format: 'html'`; `content` cannot be combined with `markdown` or `format: 'markdown'`. `format: 'html'` keeps the rendered HTML and drops the markdown source. Violations are validation errors.

The results of both commands carry the layout of every page (present on every page of a world, whatever its type):

```typescript
interface JournalPageDetailResult extends JournalPageResult {   // { id, name, type }
  src?: string | null;
  caption?: string | null;
  format?: 'html' | 'markdown';
  title?: { show: boolean; level: number };
  sort?: number;
  categoryId?: string | null;              // Foundry 13+ only; null when uncategorized or its category was deleted
  video?: {
    controls: boolean; loop: boolean; autoplay: boolean; volume: number;
    timestamp: number | null; width: number | null; height: number | null;
  };
}
```

**get-journal** — each entry of `pages` carries the same layout fields (`caption`, `format`, `title`, `sort`, `categoryId`, `video`), and on Foundry 13+ the journal gains its categories:

```typescript
interface JournalDetailData {
  // ...existing fields
  categories?: JournalCategorySummary[];   // Foundry 13+ only, in their sort order
}

interface JournalCategorySummary {
  id: string;
  name: string;
  sort: number;
}
```

---

#### create-journal-category

Create a page category in a journal. Foundry 13+; older cores refuse with `Journal categories require Foundry 13 or newer` (as do the other category commands).

**Params:**
```typescript
interface CreateJournalCategoryParams {
  journalId: string;
  name: string;
  sort?: number;     // Integer; default: after the journal's last category
}
```

**Result:**
```typescript
interface JournalCategoryResult extends JournalCategorySummary {
  journalId: string;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "create-journal-category", "params": { "journalId": "jrn1", "name": "NPCs" } }

// Response
{ "id": "1", "success": true, "data": { "id": "cat1", "name": "NPCs", "sort": 100000, "journalId": "jrn1" } }
```

---

#### update-journal-category

Rename or reorder a category. Foundry 13+. An unknown category is refused (`Journal category not found: <id>`).

**Params:**
```typescript
interface UpdateJournalCategoryParams {
  journalId: string;
  categoryId: string;
  name?: string;
  sort?: number;
}
```

**Result:** `JournalCategoryResult` (see `create-journal-category`).

**Example:**
```json
// Command
{ "id": "2", "type": "update-journal-category", "params": { "journalId": "jrn1", "categoryId": "cat1", "name": "Villains" } }

// Response
{ "id": "2", "success": true, "data": { "id": "cat1", "name": "Villains", "sort": 100000, "journalId": "jrn1" } }
```

---

#### delete-journal-category

Delete a category. Its pages are not deleted; they are listed as uncategorized. Foundry 13+.

**Params:**
```typescript
interface DeleteJournalCategoryParams {
  journalId: string;
  categoryId: string;
}
```

**Result:**
```typescript
interface DeleteJournalCategoryResult {
  deleted: true;
  categoryId: string;
  journalId: string;
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "delete-journal-category", "params": { "journalId": "jrn1", "categoryId": "cat1" } }

// Response
{ "id": "3", "success": true, "data": { "deleted": true, "categoryId": "cat1", "journalId": "jrn1" } }
```

---

#### show-image

Show an image or video in a popout on the players' screens (the core's image popout).

**Params:**
```typescript
interface ShowImageParams {
  src: string;          // Image or video file (path in the Foundry data, or a URL); non-empty
  title?: string;       // Window title of the popout
  caption?: string;
  users?: string[];     // User ids; absent or empty = every connected user. An unknown id is refused (User not found: <id>)
}
```

**Result:**
```typescript
interface ShowImageResult {
  shown: true;
  src: string;
  title: string | null;
  caption: string | null;
  users: string[];      // Who it was sent to; empty = every connected user
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "show-image", "params": { "src": "worlds/demo/handout.webp", "title": "The Map" } }

// Response
{ "id": "4", "success": true, "data": { "shown": true, "src": "worlds/demo/handout.webp", "title": "The Map", "caption": null, "users": [] } }
```

---

#### pan-to-note

Pan the GM's canvas to the journal's first map note on the viewed scene. Refused with `Canvas not ready: no scene is viewed`, or `Map note not found for journal <id> on the viewed scene <id>`.

**Params:**
```typescript
interface PanToNoteParams {
  journalId: string;
  scale?: number;       // Zoom after the pan; positive, default 1.5, kept within the canvas zoom limits
  duration?: number;    // Milliseconds, >= 0; default 250
}
```

**Result:**
```typescript
interface PanToNoteResult {
  panned: true;
  journalId: string;
  sceneId: string;
  noteId: string;
  x: number;
  y: number;
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "pan-to-note", "params": { "journalId": "jrn1" } }

// Response
{ "id": "5", "success": true, "data": { "panned": true, "journalId": "jrn1", "sceneId": "scn1", "noteId": "note1", "x": 1200, "y": 800 } }
```

---

#### search-journals

Case-insensitive substring search over the world's journals: journal names, page names and page text (HTML stripped). For search across compendium packs use `search-compendium-pages`.

**Params:**
```typescript
interface SearchJournalsParams {
  query: string;           // Non-empty after trimming
  pageTypes?: string[];    // Only pages of these types; journal-name matches are then left out
  searchContent?: boolean; // Also search page text; default true
  limit?: number;          // 1-200, default 25
  offset?: number;         // Matches to skip, default 0
}
```

**Result:**
```typescript
interface SearchJournalsResult {
  matches: JournalSearchMatch[];
  hasMore: boolean;
}

interface JournalSearchMatch {
  journalId: string;
  journalName: string;
  pageId: string | null;     // null for a match on the journal's name
  pageName: string | null;
  pageType: string | null;
  uuid: string;              // Of the page, or of the journal for a journal-name match
  matchedIn: 'journal' | 'name' | 'content';
  snippet: string | null;    // Text around a content match
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "search-journals", "params": { "query": "dragon", "limit": 5 } }

// Response
{ "id": "6", "success": true, "data": { "matches": [{ "journalId": "jrn1", "journalName": "Bestiary", "pageId": "pg1", "pageName": "Red Dragon", "pageType": "text", "uuid": "JournalEntry.jrn1.JournalEntryPage.pg1", "matchedIn": "name", "snippet": null }], "hasMore": false } }
```

---

---

### Combat Tracker

#### create-combat

Create new combat encounter.

**Params:**
```typescript
interface CreateCombatParams {
  sceneId?: string;    // Defaults to active scene
  activate?: boolean;  // Make active combat
}
```

**Result:**
```typescript
interface CombatResult {
  id: string;
  round: number;
  turn: number;
  started: boolean;
  combatants: CombatantResult[];
  current: CombatantResult | null;
}

interface CombatantResult {
  id: string;
  actorId: string;
  tokenId: string | null;
  name: string;
  img: string;
  initiative: number | null;
  defeated: boolean;
  hidden: boolean;
}
```

---

#### add-combatant

Add actor to combat.

**Params:**
```typescript
interface AddCombatantParams {
  actorId: string;
  combatId?: string;      // Defaults to active combat
  tokenId?: string;
  initiative?: number;    // Pre-set initiative
  hidden?: boolean;
}
```

---

#### remove-combatant

Remove from combat.

**Params:**
```typescript
interface RemoveCombatantParams {
  combatantId: string;
  combatId?: string;
}
```

---

#### start-combat

Begin combat (sets round to 1).

**Params:**
```typescript
interface CombatIdParams {
  combatId?: string;
}
```

---

#### end-combat

End and delete combat. Shows confirmation dialog in Foundry VTT v13.

**Params:** `CombatIdParams`

---

#### delete-combat

Delete combat directly without confirmation dialog. Useful for programmatic combat management, especially in Foundry VTT v13 where `end-combat` shows a confirmation dialog.

**Params:** `CombatIdParams`

**Result:**
```typescript
interface DeleteResult {
  deleted: boolean;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "delete-combat", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "deleted": true } }

// With specific combat ID
{ "id": "2", "type": "delete-combat", "params": { "combatId": "abc123" } }
```

---

#### next-turn / previous-turn

Navigate turn order.

**Params:** `CombatIdParams`

---

#### set-turn

Set the current turn to a specific combatant.

**Params:**
```typescript
interface SetTurnParams {
  combatantId: string;    // Combatant to set as current turn
  combatId?: string;
}
```

**Result:** `CombatResult`

**Example:**
```json
// Command
{ "id": "1", "type": "set-turn", "params": { "combatantId": "combatant-xyz" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "combat-1",
    "round": 2,
    "turn": 3,
    "started": true,
    "combatants": [],
    "current": { "id": "combatant-xyz", "actorId": "actor-1", "tokenId": "token-1", "name": "Goblin", "img": "tokens/goblin.png", "initiative": 15, "defeated": false, "hidden": false }
  }
}
```

---

#### get-combat-state

Get current combat state.

**Params:** `CombatIdParams`

**Result:** `CombatResult`

---

#### get-combat-turn-context

Get rich contextual information about the current combat turn, including the active combatant's stats, nearby tokens with distances, line-of-sight data, and an ASCII map of the battlefield zoomed around the current combatant.

**Params:**
```typescript
interface GetCombatTurnContextParams {
  combatId?: string;       // Defaults to active combat
}
```

**Result:**
```typescript
interface CombatTurnContext {
  round: number;
  turn: number;
  currentCombatant: TurnCombatantInfo;
  nearbyTokens: NearbyTokenInfo[];
  asciiMap: string;        // ASCII art map of the battlefield (zoomed to 12-grid radius)
}

interface TurnCombatantInfo {
  id: string;              // Combatant ID
  actorId: string;
  tokenId: string;
  name: string;
  gridX: number;           // Grid coordinates
  gridY: number;
  hp?: { value: number; max: number };
  ac?: number;
  conditions: string[];    // Active status effect IDs
}

interface NearbyTokenInfo {
  tokenId: string;
  actorId: string | null;
  name: string;
  gridX: number;
  gridY: number;
  distanceFt: number;      // Distance in feet (Chebyshev / grid distance)
  disposition: string;     // "hostile", "neutral", "friendly"
  hp?: { value: number; max: number };
  ac?: number;
  conditions: string[];
  lineOfSight: boolean;    // Whether the current combatant can see this token
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-combat-turn-context", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "round": 2,
    "turn": 0,
    "currentCombatant": {
      "id": "combatant-1",
      "actorId": "actor-fighter",
      "tokenId": "token-fighter",
      "name": "Fighter",
      "gridX": 5,
      "gridY": 5,
      "hp": { "value": 45, "max": 52 },
      "ac": 18,
      "conditions": []
    },
    "nearbyTokens": [
      {
        "tokenId": "token-goblin-1",
        "actorId": "actor-goblin",
        "name": "Goblin",
        "gridX": 6,
        "gridY": 5,
        "distanceFt": 5,
        "disposition": "hostile",
        "hp": { "value": 5, "max": 7 },
        "ac": 15,
        "conditions": [],
        "lineOfSight": true
      }
    ],
    "asciiMap": "... (ASCII representation of battlefield) ..."
  }
}
```

---

#### Changes to existing commands (8.19.0)

**add-combatant** — `actorId` is optional when `tokenId` is given, and the combatant can be put in a group.

```typescript
interface AddCombatantParams {
  combatId?: string;
  actorId?: string;           // Required without tokenId. Given with a looked-up token, it must be that token's actor (else: Token <id> does not stand for actor <id>)
  tokenId?: string;
  sceneId?: string | null;    // The scene of the token; given, the token is looked up first. Needs a tokenId. Null or empty reads as omitted
  initiative?: number;
  hidden?: boolean;           // For a looked-up token, defaults to the token's hidden flag
  groupId?: string | null;    // Foundry 13+, refused on older cores: the combatant group to put the combatant in. Null reads as omitted
}
```

- With `actorId` (and maybe `tokenId`) and no `sceneId`, the combatant is created from these ids as given; its token, if any, is resolved by the core on the encounter's scene (unchanged behaviour).
- With `tokenId` and no `actorId`, or with `sceneId`, the token is looked up first (on `sceneId`, else the encounter's scene, else the active scene) and added the way the core adds a token: with its scene, its actor and its hidden flag. This is the way to add an unlinked token or a token of another scene. A token of a scene other than the encounter's unlinks the encounter (core server rule).
- A token already in the encounter is refused (`Token is already in the combat: <id>`).

**update-combatant** gains:

```typescript
interface UpdateCombatantParams {
  // ...existing params
  updates?: { initiative?: number | null; defeated?: boolean; hidden?: boolean };  // The same fields nested, as the REST API sends them; a top-level field wins
  groupId?: string | null;  // Foundry 13+, refused on older cores: moves the combatant into this group; null takes it out of its group
}
```

**Combatant results** (`CombatantResult` in every combat result) gain:

```typescript
interface CombatantResult {
  // ...existing fields
  groupId?: string | null;  // Foundry 13+: the combatant group it is in, null when none. Omitted on older cores
}
```

---

#### get-combats

List every encounter of the world with its state.

**Params:** `{}`

**Result:**
```typescript
interface GetCombatsResult {
  combats: CombatEncounterSummary[];
}

interface CombatEncounterSummary {
  id: string;
  name?: string | null;      // Foundry 14+: the encounter's own name, null when it has none. Omitted on older cores
  sceneId: string | null;    // The scene the encounter is linked to; null when it is shown on every scene
  active: boolean;           // The encounter's active flag; at most one encounter of the world is active
  isDefault: boolean;        // Combat commands that name no combatId act on this encounter
  started: boolean;
  round: number;
  turn: number | null;       // Position of the current combatant in the turn order; null while it is no one's turn
  combatantCount: number;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-combats", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "combats": [{ "id": "cmb1", "sceneId": "scn1", "active": true, "isDefault": true, "started": true, "round": 2, "turn": 0, "combatantCount": 4 }] } }
```

---

#### activate-combat

Make an encounter the active one (the one the combat tracker shows). The server deactivates every other encounter of the world. An omitted, null or empty `combatId` means the default encounter.

**Params:**
```typescript
interface CombatAddressParams {
  combatId?: string | null;
}
```

**Result:** `CombatEncounterSummary` (see `get-combats`).

**Example:**
```json
// Command
{ "id": "2", "type": "activate-combat", "params": { "combatId": "cmb2" } }

// Response
{ "id": "2", "success": true, "data": { "id": "cmb2", "sceneId": null, "active": true, "isDefault": true, "started": false, "round": 0, "turn": null, "combatantCount": 3 } }
```

---

#### toggle-combat-scene-link

Unlinks a linked encounter so it is shown on every scene, or links an unlinked one to a scene. Linking is refused while a combatant is placed on another scene (`Cannot link the combat to scene <id>: some of its combatants are on another scene`).

**Params:**
```typescript
interface ToggleCombatSceneLinkParams {
  combatId?: string | null;
  sceneId?: string | null;  // The scene to link an unlinked encounter to; the active scene when omitted. Not used when unlinking
}
```

**Result:** `CombatEncounterSummary` (see `get-combats`).

**Example:**
```json
// Command
{ "id": "3", "type": "toggle-combat-scene-link", "params": { "combatId": "cmb1", "sceneId": "scn1" } }

// Response
{ "id": "3", "success": true, "data": { "id": "cmb1", "sceneId": "scn1", "active": true, "isDefault": true, "started": true, "round": 2, "turn": 0, "combatantCount": 4 } }
```

---

#### next-round

Advance a started encounter to the next round. An unstarted encounter is refused (`Combat not started`).

**Params:** `CombatAddressParams` (`{ combatId?: string | null }`)

**Result:** `CombatResult` (see `create-combat`).

**Example:**
```json
// Command
{ "id": "4", "type": "next-round", "params": {} }

// Response
{ "id": "4", "success": true, "data": { "id": "cmb1", "round": 3, "turn": 0, "started": true, "combatants": [], "current": null } }
```

---

#### previous-round

Go back one round of a started encounter. From the first round this goes back to before the start, as the core's own rewind does. An unstarted encounter is refused (`Combat not started`).

**Params:** `CombatAddressParams`

**Result:** `CombatResult` (see `create-combat`).

**Example:**
```json
// Command
{ "id": "5", "type": "previous-round", "params": { "combatId": "cmb1" } }

// Response
{ "id": "5", "success": true, "data": { "id": "cmb1", "round": 2, "turn": 0, "started": true, "combatants": [], "current": null } }
```

---

#### reset-initiative

Clear the initiative of every combatant. A combatant group keeps its initiative, and its members go on reading it.

**Params:** `CombatAddressParams`

**Result:** `CombatResult` (see `create-combat`).

**Example:**
```json
// Command
{ "id": "6", "type": "reset-initiative", "params": {} }

// Response
{ "id": "6", "success": true, "data": { "id": "cmb1", "round": 1, "turn": 0, "started": true, "combatants": [], "current": null } }
```

---

#### get-combatant-groups

List the combatant groups of an encounter. Foundry 13+; older cores refuse with `Combatant groups require Foundry 13 or newer` (as do the other group commands).

**Params:** `CombatAddressParams`

**Result:**
```typescript
interface GetCombatantGroupsResult {
  combatId: string;
  groups: CombatantGroupSummary[];
}

interface CombatantGroupSummary {
  id: string;
  name: string | null;
  img: string | null;
  initiative: number | null;  // Null until set. While a number, every member reads it instead of its own, so members take their turns together
  defeated: boolean;          // Derived, not settable: every member is defeated, or the group has none
  hidden: boolean;            // Derived, not settable: every member is hidden, or the group has none
  memberIds: string[];        // Assign a combatant with groupId on add-combatant / update-combatant
}
```

While a group's initiative is a number, rolling or setting a member's initiative changes only its own hidden value, which shows again once the group's is cleared or the member leaves. `roll-all-initiative` skips such members.

**Example:**
```json
// Command
{ "id": "7", "type": "get-combatant-groups", "params": {} }

// Response
{ "id": "7", "success": true, "data": { "combatId": "cmb1", "groups": [{ "id": "grp1", "name": "Goblins", "img": null, "initiative": 12, "defeated": false, "hidden": false, "memberIds": ["cbt1", "cbt2"] }] } }
```

---

#### create-combatant-group

Create an empty combatant group. Foundry 13+.

**Params:**
```typescript
interface CreateCombatantGroupParams {
  combatId?: string | null;
  name?: string;
  img?: string;         // An image file path or URL (apng, avif, bmp, gif, jpeg, jpg, png, svg, tiff, webp)
  initiative?: number;
}
```

**Result:** `CombatantGroupSummary` plus `combatId: string`.

**Example:**
```json
// Command
{ "id": "8", "type": "create-combatant-group", "params": { "name": "Goblins", "initiative": 12 } }

// Response
{ "id": "8", "success": true, "data": { "id": "grp1", "combatId": "cmb1", "name": "Goblins", "img": null, "initiative": 12, "defeated": true, "hidden": true, "memberIds": [] } }
```

---

#### update-combatant-group

Partial update of a group: an omitted field is kept, `null` clears it. Members stay as they are. Foundry 13+.

**Params:**
```typescript
interface UpdateCombatantGroupParams {
  combatId?: string | null;
  groupId: string;
  name?: string | null;
  img?: string | null;
  initiative?: number | null;
}
```

**Result:** `CombatantGroupSummary` plus `combatId: string`. An unknown group is refused (`Combatant group not found: <id>`).

**Example:**
```json
// Command
{ "id": "9", "type": "update-combatant-group", "params": { "groupId": "grp1", "initiative": null } }

// Response
{ "id": "9", "success": true, "data": { "id": "grp1", "combatId": "cmb1", "name": "Goblins", "img": null, "initiative": null, "defeated": false, "hidden": false, "memberIds": ["cbt1", "cbt2"] } }
```

---

#### delete-combatant-group

Delete a group; its members stay in the encounter, ungrouped. Foundry 13+.

**Params:**
```typescript
interface DeleteCombatantGroupParams {
  combatId?: string | null;
  groupId: string;
}
```

**Result:**
```typescript
interface DeleteCombatantGroupResult {
  deleted: true;
  groupId: string;
  combatId: string;
}
```

**Example:**
```json
// Command
{ "id": "10", "type": "delete-combatant-group", "params": { "groupId": "grp1" } }

// Response
{ "id": "10", "success": true, "data": { "deleted": true, "groupId": "grp1", "combatId": "cmb1" } }
```

---

#### get-combat-tracker-config

Read the world's combat tracker configuration (core setting `combatTrackerConfig`).

**Params:** `{}`

**Result:**
```typescript
interface CombatTrackerConfigResult {
  resource: string | null;     // Dotted path of the attribute the tracker shows for each combatant, inside the actor's system data (e.g. "attributes.hp.value"); null when none
  skipDefeated: boolean;       // Turns pass over defeated combatants
  turnMarker?: CombatTurnMarkerConfig;   // Foundry 13+; omitted on older cores
  turnMarkerAnimations?: string[];       // Foundry 13+: animations this world knows (core: spin, spinPulse, pulse). Omitted on older cores
}

interface CombatTurnMarkerConfig {
  enabled: boolean;            // Tokens show a turn marker by default
  animation: string;           // One of turnMarkerAnimations
  src: string | null;          // Image or video of the marker; null uses the core's default marker
  disposition: boolean;        // The marker is tinted by the token's disposition
}
```

**Example:**
```json
// Command
{ "id": "11", "type": "get-combat-tracker-config", "params": {} }

// Response
{ "id": "11", "success": true, "data": { "resource": "attributes.hp.value", "skipDefeated": true, "turnMarker": { "enabled": true, "animation": "pulse", "src": null, "disposition": true }, "turnMarkerAnimations": ["spin", "spinPulse", "pulse"] } }
```

---

#### update-combat-tracker-config

Partial update of the tracker configuration; an omitted field is kept. Returns the whole configuration after the change. `resource` must be a dotted attribute path; `turnMarker.src` must be an image or video file (png, webp, mp4, webm, ...). An unknown `turnMarker.animation` is refused (`Unknown turn marker animation: <id> (known: ...)`); `turnMarker` on a core older than Foundry 13 is refused (`Turn markers require Foundry 13 or newer`).

**Params:**
```typescript
interface UpdateCombatTrackerConfigParams {
  resource?: string | null;       // A dotted attribute path; null tracks no resource
  skipDefeated?: boolean;
  turnMarker?: Partial<CombatTurnMarkerConfig>;  // Foundry 13+. src: null restores the core's default marker
}
```

**Result:** `CombatTrackerConfigResult` (see `get-combat-tracker-config`).

**Example:**
```json
// Command
{ "id": "12", "type": "update-combat-tracker-config", "params": { "skipDefeated": false, "turnMarker": { "animation": "spin" } } }

// Response
{ "id": "12", "success": true, "data": { "resource": "attributes.hp.value", "skipDefeated": false, "turnMarker": { "enabled": true, "animation": "spin", "src": null, "disposition": true }, "turnMarkerAnimations": ["spin", "spinPulse", "pulse"] } }
```

---

---

### Initiative

#### roll-initiative

Roll initiative for specific combatants.

**Params:**
```typescript
interface RollInitiativeParams {
  combatantIds: string[];
  combatId?: string;
  formula?: string;      // Custom formula, uses system default if omitted
}
```

Since 8.20.0 the module passes `skipDialog: true`, so a system that prompts before rolling initiative (pf1, pf2e) rolls without waiting for a click on the GM's screen; core Foundry ignores the option.

**Result:**
```typescript
interface InitiativeRollResult {
  results: Array<{
    combatantId: string;
    name: string;
    initiative: number;
  }>;
}
```

---

#### set-initiative

Manually set initiative value.

**Params:**
```typescript
interface SetInitiativeParams {
  combatantId: string;
  initiative: number;
  combatId?: string;
}
```

---

#### roll-all-initiative

Roll initiative for all combatants.

**Params:**
```typescript
interface RollAllInitiativeParams {
  combatId?: string;
  formula?: string;
  npcsOnly?: boolean;   // Roll only for NPCs
}
```

Like `roll-initiative`, it skips the system's initiative dialog (since 8.20.0).

---

### Combatant Updates

#### update-combatant

Update combatant properties.

**Params:**
```typescript
interface UpdateCombatantParams {
  combatantId: string;
  combatId?: string;
  initiative?: number;
  defeated?: boolean;
  hidden?: boolean;
}
```

---

#### set-combatant-defeated

Mark combatant as defeated.

**Params:**
```typescript
interface SetCombatantDefeatedParams {
  combatantId: string;
  defeated: boolean;
  combatId?: string;
}
```

---

#### toggle-combatant-visibility

Toggle hidden status.

**Params:**
```typescript
interface ToggleCombatantVisibilityParams {
  combatantId: string;
  combatId?: string;
}
```

---

### Token Management

#### create-token

Place a token for an actor on a scene. The token starts from the actor's **prototype token**, the way dropping the actor on the canvas builds it (`Actor#getTokenDocument`): image (a wildcard path resolves to one of its files), name with the prototype's numbering and adjective rules, size, disposition, name and bar display, vision, light, ring and the link to the actor. The params of the request go on top; a param that is left out keeps the prototype's value.

> **Changed in 8.21.1.** Up to 8.21.0 the prototype was ignored unless the request set `fromPrototype: true`, so a token came out with the core's defaults: the mystery-man image, an empty stored name, hostile disposition, no vision, 1×1, unlinked. `fromPrototype: false` (see "Token appearance" below) still gives that bare token. A token for an `actorId` the world does not have is created bare, as before; with `fromPrototype: true` it is refused with `Actor not found: <id>`.

**Params:**
```typescript
interface CreateTokenParams {
  actorId: string;
  x: number;
  y: number;
  sceneId?: string;      // Defaults to active scene
  hidden?: boolean;
  elevation?: number;
  rotation?: number;     // Degrees; default: the prototype's rotation
  scale?: number;        // Image size multiplier; the prototype's image and mirroring are kept
  actorLink?: boolean;   // Linked to the actor (shared HP/effects) or an independent copy (module 8.14+). Default: the prototype's setting (8.21.1+; false before)
}
```

**Result:**
```typescript
interface TokenResult {
  id: string;
  name: string;
  actorId: string | null;
  x: number;
  y: number;
  elevation: number;
  rotation: number;
  hidden: boolean;
  img: string;
  disposition: number;   // -1: hostile, 0: neutral, 1: friendly
  actorLink: boolean;    // Shares its actor's data (linked) or is an independent copy (module 8.14+)
  hp?: { value: number; max: number };
  ac?: number;
  conditions: string[];
  warning?: string;      // "unlinked_character_token": a player character placed as an unlinked copy
}
```

---

#### delete-token

Remove token from scene.

**Params:**
```typescript
interface DeleteTokenParams {
  tokenId: string;
  sceneId?: string;
}
```

---

#### move-token

Move token to new position. Uses A* pathfinding to navigate around walls and optionally through doors.

**Params:**
```typescript
interface MoveTokenParams {
  tokenId: string;
  x: number;
  y: number;
  sceneId?: string;
  elevation?: number;
  rotation?: number;
  animate?: boolean;       // Default: true
  canOpenDoors?: boolean;  // Allow opening doors along path
}
```

**Result:**
```typescript
interface TokenResult {
  id: string;
  name: string;
  actorId: string | null;
  x: number;
  y: number;
  width: number;
  height: number;
  elevation: number;
  rotation: number;
  hidden: boolean;
  img: string;
  disposition: number;
  actorLink: boolean;       // Linked to its actor or an independent copy (module 8.14+)
  hp?: { value: number; max: number };
  ac?: number;
  conditions: string[];
  pathCost?: number;        // Movement cost in grid units (when pathfinding used)
  doorsOpened?: string[];   // Wall IDs of doors opened during movement
  warning?: string;         // "unlinked_character_token"
}
```

---

#### update-token

Update token properties.

**Params:**
```typescript
interface UpdateTokenParams {
  tokenId: string;
  sceneId?: string;
  hidden?: boolean;
  elevation?: number;
  rotation?: number;
  scale?: number;
  name?: string;
  displayName?: number;
  disposition?: number;  // -1, 0, 1
  lockRotation?: boolean;
  actorLink?: boolean;   // Link or unlink the token from its actor (module 8.14+)
}
```

---

#### get-scene-tokens

Get all tokens from scene.

**Params:**
```typescript
interface GetSceneTokensParams {
  sceneId?: string;      // Defaults to active scene
}
```

**Result:**
```typescript
interface SceneTokensResult {
  sceneId: string;
  sceneName: string;
  tokens: TokenResult[];
}
```

---

#### get-token

Get one token on a scene with its actor link, position, HP and AC.

**Params:**
```typescript
interface GetTokenParams {
  sceneId?: string;   // Defaults to the active scene
  tokenId: string;
}
```

**Result:**
```typescript
interface TokenDetail {
  id: string;
  sceneId: string;
  name: string;
  x: number;
  y: number;
  width: number;
  height: number;
  elevation: number;
  rotation: number;
  hidden: boolean;
  disposition: 'hostile' | 'neutral' | 'friendly' | 'secret';
  actorId: string | null;
  actorLink: boolean;
  textureSrc: string;
  hp: { current: number; max: number } | null;
  ac: number | null;
}
```

---

#### get-token-by-actor

Find the token that represents an actor on a scene.

**Params:**
```typescript
interface GetTokenByActorParams {
  sceneId?: string;   // Defaults to the active scene
  actorId: string;
}
```

**Result:** `TokenDetail` (see `get-token`).

---

#### get-tokens-in-range

List the tokens within a distance of a point, nearest first. The origin is in pixels; `range` and `distance` are in the scene's grid units. Distance uses Chebyshev geometry (a diagonal step counts as one grid space), measured from the origin to the nearest edge of each token.

**Params:**
```typescript
interface GetTokensInRangeParams {
  sceneId?: string;        // Defaults to the active scene
  originX: number;         // Pixels
  originY: number;
  range: number;           // Grid units, e.g. feet
  excludeTokenId?: string; // Leave out the origin token itself
}
```

**Result:**
```typescript
interface GetTokensInRangeResult {
  sceneId: string;
  origin: { x: number; y: number };
  range: number;
  units: string;           // Scene grid units, e.g. "ft"
  tokens: Array<{
    id: string;
    name: string;
    x: number;
    y: number;
    distance: number;
    actorId: string | null;
    disposition: 'hostile' | 'neutral' | 'friendly' | 'secret';
  }>;
}
```

---

#### set-token-target

Target or untarget a token on the active scene for the GM user.

**Params:**
```typescript
interface SetTokenTargetParams {
  tokenId: string;
  targeted: boolean;
  releaseOthers?: boolean; // Drop the existing targets first (default true)
}
```

**Result:**
```typescript
interface SetTokenTargetResult {
  tokenId: string;
  targeted: boolean;
}
```

---

#### clear-targets

Release every token the GM user is targeting.

**Params:** none (`{}`).

**Result:**
```typescript
interface ClearTargetsResult {
  cleared: true;
  count: number;   // Targets released
}
```

---

#### Changes to existing commands (8.19.0)

**Token appearance.** `create-token` and `update-token` accept the full appearance of a token (size, image, opacity, bars, light, vision, detection modes, ring, turn marker, movement action) next to their existing params, and `get-token`, `get-token-by-actor`, `create-token` and `update-token` can return it. The same appearance fields are used by the prototype-token commands. These fields have no legacy callers and are validated strictly: out-of-range values, unknown registry ids and fields the running Foundry generation does not store are rejected, not clamped. Colors are `#rrggbb` or `#rgb` (short forms are expanded). The shared shapes are defined here once.

```typescript
type TokenShape = 'ellipse-1' | 'ellipse-2' | 'trapezoid-1' | 'trapezoid-2' | 'rectangle-1' | 'rectangle-2';
type TokenTextureFit = 'fill' | 'contain' | 'cover' | 'width' | 'height';
type TokenDisplayMode = 'none' | 'control' | 'owner-hover' | 'hover' | 'owner' | 'always';  // Who sees a nameplate or resource bar, and when
type TokenRingEffect = 'pulse' | 'gradient' | 'background-wave' | 'invisibility' | 'color-over-subject';
type TokenTurnMarkerMode = 'disabled' | 'default' | 'custom';
type TokenDisposition = 'hostile' | 'neutral' | 'friendly' | 'secret';

// What a token looks like and perceives (read side)
interface TokenAppearance {
  width: number;                // Grid spaces, > 0
  height: number;
  depth?: number;               // Grid spaces, >= 0. Foundry 14+; omitted on older cores
  texture: {
    src: string;                // Image or video path
    tint: string;               // #rrggbb
    fit: TokenTextureFit;
    anchorX: number;            // Where the image sits in the token's frame, as a fraction of its size (0.5 = centered)
    anchorY: number;
    scaleX: number;             // Size multipliers; a negative value mirrors the image on that axis
    scaleY: number;
    alphaThreshold: number;     // Pixels less opaque than this (0-1) do not catch the pointer
    offsetX?: number;           // Pixel offset, integer. Foundry 13 and older; omitted on 14+
    offsetY?: number;
    rotation?: number;          // Degrees. Foundry 13 and older; omitted on 14+
  };
  alpha: number;                // Opacity, 0-1
  rotation: number;             // Degrees
  lockRotation: boolean;
  disposition: TokenDisposition;
  displayName: TokenDisplayMode;
  displayBars: TokenDisplayMode;
  bar1: string | null;          // Attribute path of the first resource bar (system-defined, e.g. "attributes.hp"); null = no bar
  bar2: string | null;
  light: LightEmission;         // The light the token emits; same shape as in the lighting commands
  sight: {
    enabled: boolean;
    range: number | null;       // Distance units; null = unlimited
    angle: number;              // Vision cone in degrees, 0-360
    visionMode: string;         // A key of CONFIG.Canvas.visionModes (core: basic, darkvision, monochromatic, tremorsense, lightAmplification)
    color: string | null;       // #rrggbb; null = none
    attenuation: number;        // 0-1
    brightness: number;         // -1..1, like saturation and contrast
    saturation: number;
    contrast: number;
  };
  detectionModes: TokenDetectionMode[];
  occludableRadius: number;     // Distance units within which the token reveals occludable overhead tiles
  ring?: {                      // Dynamic token ring. Foundry 12+; omitted on older cores
    enabled: boolean;
    ringColor: string | null;   // #rrggbb; null = the default
    backgroundColor: string | null;
    effects: TokenRingEffect[];
    subjectScale: number;       // Scale of the subject image inside the ring, >= 0.5
    subjectTexture: string | null;  // null = derived from the token image
  };
  turnMarker?: {                // Foundry 13+; omitted on older cores
    mode: TokenTurnMarkerMode;
    animation: string | null;   // An id of CONFIG.Combat.settings.turnMarkerAnimations; null = the combat tracker's choice
    src: string | null;         // Image or video of the marker; null = the combat tracker's choice
    disposition: boolean;       // Tint the marker with the token's disposition color
  };
  movementAction?: string | null;  // A key of CONFIG.Token.movement.actions; null = the default action. Foundry 13+
}

interface TokenDetectionMode {
  id: string;                   // A key of CONFIG.Canvas.detectionModes (core: basicSight, lightPerception, seeAll, seeInvisibility, senseAll, senseInvisibility, feelTremor); each id at most once
  enabled: boolean;
  range: number | null;         // Distance units; null = unlimited
}

// The appearance of a placed token: the shared fields plus what only a placed token stores
interface TokenAppearanceDetail extends TokenAppearance {
  shape?: TokenShape;           // Foundry 13+
  locked: boolean;              // Protected from edits on the canvas
  sort: number;                 // Stacking order among the scene's tokens; integer
}

// Appearance fields a caller may set (write side, all optional, partial objects)
interface TokenAppearanceChanges {
  width?: number;               // > 0
  height?: number;
  depth?: number;               // Foundry 14+; refused on older cores
  texture?: {
    src?: string;               // Non-empty
    tint?: string;
    fit?: TokenTextureFit;
    anchorX?: number;
    anchorY?: number;
    scaleX?: number;            // Non-zero
    scaleY?: number;
    alphaThreshold?: number;    // 0-1
    offsetX?: number;           // Integer. Foundry 13 and older, like offsetY and rotation; refused on 14+
    offsetY?: number;
    rotation?: number;
  };
  alpha?: number;               // 0-1
  lockRotation?: boolean;
  displayBars?: TokenDisplayMode;
  bar1?: string | null;         // Non-empty attribute path, or null for no bar
  bar2?: string | null;
  light?: LightEmissionChanges; // As in the lighting commands
  sight?: {
    enabled?: boolean;
    range?: number | null;      // >= 0; null = unlimited
    angle?: number;             // 0-360
    visionMode?: string;        // Checked against the running world
    color?: string | null;      // null removes the color
    attenuation?: number;       // 0-1
    brightness?: number;        // -1..1
    saturation?: number;
    contrast?: number;
    applyModeDefaults?: boolean;  // With visionMode: also apply the defaults that mode defines, as the token sheet does; fields given here win. Default false
  };
  detectionModes?: TokenDetectionMode[];  // Replaces the whole list (at most 50)
  occludableRadius?: number;    // >= 0
  ring?: {                      // Foundry 12+; refused on older cores
    enabled?: boolean;
    ringColor?: string | null;  // null resets to the default
    backgroundColor?: string | null;
    effects?: TokenRingEffect[];  // Replaces the whole set
    subjectScale?: number;      // >= 0.5
    subjectTexture?: string | null;
  };
  turnMarker?: {                // Foundry 13+; refused on older cores
    mode?: TokenTurnMarkerMode;
    animation?: string | null;  // Checked against the running world
    src?: string | null;
    disposition?: boolean;
  };
  movementAction?: string | null;  // Checked against the running world; null = the default action. Foundry 13+
}

// What only a placed token stores
interface TokenPlacementChanges {
  shape?: TokenShape;           // Foundry 13+; refused on older cores
  locked?: boolean;
  sort?: number;                // Integer
}
```

Errors: `Unknown <registry>: <id>. Known: ...` (vision mode, detection mode, movement action, turn marker animation), `Detection mode listed more than once: <id>`, `Light darkness range min (a) may not exceed max (b)`, `sight.applyModeDefaults needs sight.visionMode`, and, for a field the running core does not store, `Token depth requires Foundry 14 or newer` and similar.

**`create-token`** also takes `TokenAppearanceChanges`, `TokenPlacementChanges` and:

```typescript
interface CreateTokenParams extends TokenAppearanceChanges, TokenPlacementChanges {
  fromPrototype?: boolean;      // Left out (8.21.1+): the token starts from the actor's prototype token whenever the world has the actor. false: a bare token with the core's defaults for everything not given (what every create did up to 8.21.0). true: from the prototype, and `Actor not found: <id>` for an unknown actor
  name?: string;
  disposition?: TokenDisposition | number;     // A name, or the legacy number (-2 secret, -1 hostile, 0 neutral, 1 friendly)
  displayName?: TokenDisplayMode | number;     // A name, or the legacy number (0, 10, 20, 30, 40, 50)
  includeAppearance?: boolean;  // Add the full appearance snapshot to the result. Default false
}
```

**`update-token`** also takes `TokenAppearanceChanges`, `TokenPlacementChanges` and `includeAppearance`. `scale` cannot be combined with `texture.scaleX` / `texture.scaleY` (`scale cannot be combined with texture.scaleX or texture.scaleY`). `disposition` and `displayName` now also accept the names:

```typescript
interface UpdateTokenParams extends TokenAppearanceChanges, TokenPlacementChanges {
  disposition?: number | TokenDisposition;   // -2 secret, -1 hostile, 0 neutral, 1 friendly, or a name
  displayName?: number | TokenDisplayMode;   // 0, 10, 20, 30, 40, 50, or a name
  includeAppearance?: boolean;
}
```

**`get-token`, `get-token-by-actor`** take `includeAppearance?: boolean` (default false). **Result** of `get-token`, `get-token-by-actor`, `create-token` and `update-token` gains:

```typescript
{ appearance?: TokenAppearanceDetail }   // Present when the request set includeAppearance
```

---

#### get-prototype-token

Read the prototype token of a world actor: the template its tokens are placed with.

**Params:**
```typescript
interface GetPrototypeTokenParams {
  actorId: string;
}
```

**Result:**
```typescript
interface PrototypeTokenSnapshot extends TokenAppearance {
  actorId: string;
  name: string;               // The name tokens are placed with
  actorLink: boolean;         // Placed tokens share the actor's data (linked) instead of being independent copies
  randomImg: boolean;         // Placed tokens pick a random image matching the wildcard texture.src
  appendNumber: boolean;      // Unlinked tokens get a number appended to their name ("Goblin (2)")
  prependAdjective: boolean;  // Unlinked tokens get a random adjective prepended ("Sneaky Goblin")
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-prototype-token", "params": { "actorId": "abc123" } }

// Response (appearance fields abbreviated)
{ "id": "1", "success": true, "data": { "actorId": "abc123", "name": "Goblin", "actorLink": false, "randomImg": false, "appendNumber": true, "prependAdjective": false, "width": 1, "height": 1, "texture": { "src": "tokens/goblin.webp", "tint": "#ffffff", "fit": "contain", "anchorX": 0.5, "anchorY": 0.5, "scaleX": 1, "scaleY": 1, "alphaThreshold": 0.75 }, "alpha": 1, "disposition": "hostile" } }
```

---

#### update-prototype-token

Change the prototype token of a world actor. Only the given keys change; placed tokens are not touched. Accepts `TokenAppearanceChanges` (see Changes above) plus the fields below.

**Params:**
```typescript
interface UpdatePrototypeTokenParams extends TokenAppearanceChanges {
  actorId: string;
  name?: string;
  actorLink?: boolean;
  randomImg?: boolean;
  appendNumber?: boolean;
  prependAdjective?: boolean;
  rotation?: number;                         // Degrees
  disposition?: TokenDisposition | number;   // A name, or the legacy number (-2 secret, -1 hostile, 0 neutral, 1 friendly)
  displayName?: TokenDisplayMode | number;   // A name, or the legacy number (0, 10, 20, 30, 40, 50)
}
```

**Result:** `PrototypeTokenSnapshot` (see `get-prototype-token`). Fails with `Failed to update the prototype token of actor <id>` when the core refuses.

**Example:**
```json
// Command
{ "id": "1", "type": "update-prototype-token", "params": { "actorId": "abc123", "sight": { "enabled": true, "visionMode": "darkvision", "applyModeDefaults": true, "range": 60 }, "actorLink": true } }

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "name": "Goblin", "actorLink": true, "sight": { "enabled": true, "range": 60, "angle": 360, "visionMode": "darkvision" } } }
```

---

#### get-actor-tokens

List every token placed for an actor, on every scene of the world.

**Params:**
```typescript
interface GetActorTokensParams {
  actorId: string;
}
```

**Result:**
```typescript
interface GetActorTokensResult {
  actorId: string;
  tokens: Array<{
    sceneId: string;
    sceneName: string;
    sceneActive: boolean;   // The scene is the active one
    tokenId: string;
    name: string;
    x: number;
    y: number;
    elevation: number;
    hidden: boolean;
    actorLink: boolean;
  }>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-actor-tokens", "params": { "actorId": "abc123" } }

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "tokens": [{ "sceneId": "scene1", "sceneName": "Tavern", "sceneActive": true, "tokenId": "tok1", "name": "Goblin", "x": 200, "y": 300, "elevation": 0, "hidden": false, "actorLink": false }] } }
```

---

#### get-token-images

List the images a prototype token can use. With `randomImg` the wildcard path of the prototype token is expanded by the server; otherwise `images` is just the prototype's image.

**Params:**
```typescript
interface GetTokenImagesParams {
  actorId: string;
}
```

**Result:**
```typescript
interface GetTokenImagesResult {
  actorId: string;
  randomImg: boolean;   // The prototype picks a random image
  images: string[];     // The images the wildcard path matches, as the server lists them
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-token-images", "params": { "actorId": "abc123" } }

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "randomImg": true, "images": ["tokens/goblin-1.webp", "tokens/goblin-2.webp"] } }
```

---

#### Core token movement (Foundry 13+)

The commands from `move-token-path` to `clear-token-movement-history` use the core's own movement system (movement actions, terrain cost, wall collision, movement history). Older cores refuse with `Core token movement requires Foundry 13 or newer`. They are validated strictly: positions are whole pixels (a fractional `x` / `y` is rejected), an empty or null `sceneId` reads as the active scene. A `TokenMovementWaypointParams` and a `TokenMovementSnapshot` are shared:

```typescript
interface TokenMovementWaypointParams {
  x?: number;           // Integer top-left corner in pixels; default: the previous waypoint's (the token's own for the first)
  y?: number;
  elevation?: number;   // Distance units; default: the previous waypoint's
  action?: string;      // A key of CONFIG.Token.movement.actions (core: walk, fly, swim, burrow, crawl, climb, jump, blink, displace), checked against the running world; default: the previous waypoint's
  snapped?: boolean;    // The position is already snapped to the grid
  explicit?: boolean;   // Shown as a waypoint the user placed
  checkpoint?: boolean; // The movement may be stopped or paused here; the last waypoint always is a checkpoint
}

type TokenMovementState = 'completed' | 'pending' | 'paused' | 'stopped' | 'planned';

interface TokenMovementSnapshot {
  sceneId: string;
  tokenId: string;
  state: TokenMovementState;   // The token's movement right now; "completed" when nothing is in progress
  movementId: string | null;   // null when the token has not moved since the scene was loaded
  userId: string | null;       // The user who started that movement; null when none
  x: number;                   // The token's stored position
  y: number;
  elevation: number;
}
```

---

#### move-token-path

Move a token along a list of waypoints with the core movement system. The movement stops at the first wall unless `ignoreWalls` is set. For A* routing around walls and doors use `move-token`.

**Params:**
```typescript
interface MoveTokenPathParams {
  sceneId?: string | null;                  // Defaults to the active scene
  tokenId: string;
  waypoints: TokenMovementWaypointParams[]; // 1-100 waypoints, from the token's position onwards
  ignoreWalls?: boolean;   // Pass through walls. Default false
  ignoreCost?: boolean;    // Ignore terrain cost and impassable terrain. Default false
  autoRotate?: boolean;    // Turn the token in the direction it moves. Default false
  showRuler?: boolean;     // Show the movement ruler to the players. Default false
}
```

**Result:**
```typescript
interface MoveTokenPathResult extends TokenMovementSnapshot {
  moved: boolean;    // The position changed
  arrived: boolean;  // The token stands at the last waypoint
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "move-token-path", "params": { "tokenId": "tok1", "waypoints": [{ "x": 400, "y": 300, "action": "walk" }, { "x": 400, "y": 500 }] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "state": "completed", "movementId": "mv1", "userId": "user1", "x": 400, "y": 500, "elevation": 0, "moved": true, "arrived": true } }
```

---

#### stop-token-movement

Stop a token's movement in progress. The core lets only the user who started a movement stop it (`Only the user who started the movement can stop it (started by <name>)`).

**Params:**
```typescript
interface TokenMovementParams {
  sceneId?: string | null;   // Defaults to the active scene
  tokenId: string;
}
```

**Result:**
```typescript
interface StopTokenMovementResult extends TokenMovementSnapshot {
  stopped: boolean;   // The movement was or is stopped; false when nothing was in progress
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "stop-token-movement", "params": { "tokenId": "tok1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "state": "stopped", "movementId": "mv1", "userId": "user1", "x": 400, "y": 400, "elevation": 0, "stopped": true } }
```

---

#### pause-token-movement

Pause a token's movement in progress at its next checkpoint. Same user restriction as `stop-token-movement`. Resume it with `resume-token-movement` and the same `key`.

**Params:**
```typescript
interface PauseTokenMovementParams extends TokenMovementParams {
  key?: string;   // The key resume-token-movement must pass; default "foundry-api-bridge"
}
```

**Result:**
```typescript
interface PauseTokenMovementResult extends TokenMovementSnapshot {
  paused: boolean;   // The movement was or is paused; false when nothing was in progress
  key: string;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "pause-token-movement", "params": { "tokenId": "tok1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "state": "paused", "movementId": "mv1", "userId": "user1", "x": 400, "y": 400, "elevation": 0, "paused": true, "key": "foundry-api-bridge" } }
```

---

#### resume-token-movement

Resume a paused movement. Fails with `Token <id> has no movement to resume` when the token has none.

**Params:**
```typescript
interface ResumeTokenMovementParams extends TokenMovementParams {
  movementId?: string;   // Default: the token's current movement
  key?: string;          // The key the movement was paused with; default "foundry-api-bridge"
}
```

**Result:**
```typescript
interface ResumeTokenMovementResult extends TokenMovementSnapshot {
  requested: true;   // The core resumes after its current workflow, so state may still read "paused"
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "resume-token-movement", "params": { "tokenId": "tok1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "state": "paused", "movementId": "mv1", "userId": "user1", "x": 400, "y": 400, "elevation": 0, "requested": true } }
```

---

#### measure-token-path

Measure the distance and movement cost of a path for a token without moving it.

**Params:**
```typescript
interface MeasureTokenPathParams {
  sceneId?: string | null;                  // Defaults to the active scene
  tokenId: string;
  waypoints: TokenMovementWaypointParams[]; // 1-100 waypoints; the path starts at the token's position
}
```

**Result:**
```typescript
interface MeasureTokenPathResult {
  sceneId: string;
  tokenId: string;
  distance: number;        // Distance units, along the grid as the scene's diagonal rule counts it
  cost: number | null;     // Movement cost; null = impassable
  spaces: number;          // Grid spaces moved; 0 on a gridless scene
  diagonals: number;
  units: string;
  segments: Array<{ distance: number; cost: number | null; spaces: number; diagonals: number }>;
  costBasis: 'terrain' | 'distance';  // terrain: cost includes terrain and movement-action rules (the token is on the canvas); distance: the token's scene is not on the canvas and cost equals distance
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "measure-token-path", "params": { "tokenId": "tok1", "waypoints": [{ "x": 400, "y": 200 }] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "distance": 10, "cost": 10, "spaces": 2, "diagonals": 0, "units": "ft", "segments": [{ "distance": 10, "cost": 10, "spaces": 2, "diagonals": 0 }], "costBasis": "terrain" } }
```

---

#### find-token-path

Ask the core's pathfinder for a path through the given waypoints, without moving the token. The core's own pathfinder does not route around walls: it returns the straight path cut at the first obstacle (a module may install a real pathfinder).

**Params:**
```typescript
interface FindTokenPathParams {
  sceneId?: string | null;                  // Defaults to the active scene
  tokenId: string;
  waypoints: TokenMovementWaypointParams[]; // 1-100 waypoints the path must pass; it starts at the token's position
  ignoreWalls?: boolean;
  ignoreCost?: boolean;
}
```

**Result:**
```typescript
interface FindTokenPathResult {
  sceneId: string;
  tokenId: string;
  waypoints: Array<{ x: number; y: number; elevation: number; action: string }>;  // The path from the token's position
  complete: boolean;   // The path reaches the last requested waypoint
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "find-token-path", "params": { "tokenId": "tok1", "waypoints": [{ "x": 600, "y": 400 }] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "waypoints": [{ "x": 200, "y": 200, "elevation": 0, "action": "walk" }, { "x": 600, "y": 400, "elevation": 0, "action": "walk" }], "complete": true } }
```

---

#### get-token-movement-history

Read the movements the core recorded for a token. History is recorded only while the token's combatant is in a started combat.

**Params:** `TokenMovementParams` (`{ sceneId?, tokenId }`, see `stop-token-movement`).

**Result:**
```typescript
interface GetTokenMovementHistoryResult {
  sceneId: string;
  tokenId: string;
  waypoints: Array<{
    x: number;
    y: number;
    elevation: number;
    action: string;
    movementId: string;
    userId: string | null;
    cost: number | null;   // Cost of the move to this waypoint; null = impassable or unknown
    checkpoint: boolean;
    explicit: boolean;
    snapped: boolean;
  }>;
  cost: number | null;     // Sum of the recorded costs; null when one is impassable or unknown
  movementIds: string[];   // The recorded movements, oldest first
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-token-movement-history", "params": { "tokenId": "tok1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "waypoints": [{ "x": 400, "y": 300, "elevation": 0, "action": "walk", "movementId": "mv1", "userId": "user1", "cost": 10, "checkpoint": true, "explicit": false, "snapped": true }], "cost": 10, "movementIds": ["mv1"] } }
```

---

#### revert-token-movement

Undo recorded movement: the given movement and every later one, or the last recorded movement. Fails with `Movement not found: <id>` for an unknown `movementId`.

**Params:**
```typescript
interface RevertTokenMovementParams extends TokenMovementParams {
  movementId?: string;   // The movement to undo, together with every later one; default: the last recorded movement
}
```

**Result:**
```typescript
interface RevertTokenMovementResult extends TokenMovementSnapshot {
  reverted: boolean;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "revert-token-movement", "params": { "tokenId": "tok1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "state": "completed", "movementId": "mv1", "userId": "user1", "x": 200, "y": 200, "elevation": 0, "reverted": true } }
```

---

#### clear-token-movement-history

Clear recorded movement history for one token, for the tokens of a scene, or for the combatants of a combat. `tokenId` and `combatId` cannot be set together (`tokenId and combatId cannot be set together`); an unknown combat fails with `Combat not found: <id>`.

**Params:**
```typescript
interface ClearTokenMovementHistoryParams {
  sceneId?: string | null;   // The scene of tokenId, or the scene whose tokens are cleared; default: the active scene
  tokenId?: string | null;   // Only this token
  combatId?: string | null;  // The tokens of this combat's combatants, on whatever scene; not together with tokenId
}
```

**Result:**
```typescript
interface ClearTokenMovementHistoryResult {
  scope: 'token' | 'scene' | 'combat';
  sceneId: string | null;
  combatId: string | null;
  tokenIds: string[];   // The tokens whose history was cleared; tokens without a history are left alone
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "clear-token-movement-history", "params": { "combatId": "combat1" } }

// Response
{ "id": "1", "success": true, "data": { "scope": "combat", "sceneId": null, "combatId": "combat1", "tokenIds": ["tok1", "tok2"] } }
```

---

#### select-tokens

Select tokens on the GM's canvas. Selection and targets are client state of the GM user, so only tokens of the scene the GM is viewing count; a token elsewhere fails with `Token not found on canvas: <id>`. Fails with `Canvas tokens layer not available` when the canvas is not ready.

**Params:**
```typescript
interface SelectTokensParams {
  tokenIds: string[];        // At most 200 tokens of the viewed scene; [] with releaseOthers releases the whole selection
  releaseOthers?: boolean;   // Release the tokens selected so far. Default true
}
```

**Result:**
```typescript
interface SelectTokensResult {
  sceneId: string;      // The scene on the GM's canvas
  selected: string[];   // Every token selected now
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "select-tokens", "params": { "tokenIds": ["tok1", "tok2"] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "selected": ["tok1", "tok2"] } }
```

---

#### get-selected-tokens

List the tokens selected on the GM's canvas.

**Params:** none (`{}`).

**Result:**
```typescript
interface GetSelectedTokensResult {
  sceneId: string | null;   // The scene on the GM's canvas; null when the canvas shows none
  tokens: Array<{ id: string; name: string; actorId: string | null }>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-selected-tokens", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokens": [{ "id": "tok1", "name": "Goblin", "actorId": "abc123" }] } }
```

---

#### set-targets

Replace the GM's whole target set. Same viewed-scene rule and limit as `select-tokens`. Use `set-token-target` to add or remove a single target.

**Params:**
```typescript
interface SetTargetsParams {
  tokenIds: string[];   // The whole new target set, at most 200 tokens of the viewed scene; [] clears it
}
```

**Result:**
```typescript
interface SetTargetsResult {
  sceneId: string;
  targets: string[];   // Every token targeted now
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "set-targets", "params": { "tokenIds": ["tok2"] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "targets": ["tok2"] } }
```

---

#### show-speech-bubble

Make a token speak: a chat bubble over the token on every client that views its scene. The text is plain: HTML and enricher syntax are shown literally. Fails with `Speech bubbles need the canvas to be ready`, or on a Foundry version that can only show it locally, with `This Foundry version can only show a speech bubble locally, not to other users`.

**Params:**
```typescript
interface ShowSpeechBubbleParams {
  sceneId?: string | null;   // Defaults to the active scene
  tokenId: string;
  text: string;              // Plain text, 1-1000 characters (trimmed)
  pan?: boolean;             // Let clients pan to the speaker (each client's own setting still decides). Default true
  requireVisible?: boolean;  // Only clients that can see the token show the bubble. Default false
}
```

**Result:**
```typescript
interface ShowSpeechBubbleResult {
  sceneId: string;
  tokenId: string;
  shownHere: boolean;   // The GM's canvas showed the bubble. Other clients show it when they view the token's scene and have chat bubbles enabled
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "show-speech-bubble", "params": { "tokenId": "tok1", "text": "Who goes there?" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "tokenId": "tok1", "shownHere": true } }
```

---

### Scene Management

#### get-scene

Get detailed information about a scene, including grid, darkness, notes, walls, lights, tiles, drawings, regions, and tokens with grid coordinates.

**Params:**
```typescript
interface GetSceneParams {
  sceneId?: string;          // Defaults to active scene
  includeScreenshot?: boolean; // Include base64 screenshot of the scene
}
```

**Result:**
```typescript
interface SceneDetailResult {
  id: string;
  name: string;
  active: boolean;
  img: string;
  width: number;
  height: number;
  grid: {
    size: number;        // Grid size in pixels (default: 100)
    type: number;        // 1 = square, 2 = hex rows, 3 = hex columns
    units: string;       // "ft", "m", etc.
    distance: number;    // Distance per grid square (e.g., 5)
  };
  darkness: number;      // 0 (bright) to 1 (fully dark)
  notes: SceneNote[];
  walls: SceneWall[];
  lights: SceneLight[];
  tiles: SceneTile[];
  drawings: SceneDrawing[];
  regions: SceneRegion[];
  tokens: SceneTokenSummary[];
  asciiMap: string;      // ASCII art representation of the scene
  screenshot?: SceneScreenshot;  // Only when includeScreenshot: true
}

interface SceneScreenshot {
  image: string;         // Base64-encoded image data
  mimeType: string;      // e.g., "image/webp"
  width: number;
  height: number;
}

interface SceneNote {
  x: number;
  y: number;
  text: string;
  label: string;
  entryId: string | null;
}

interface SceneWall {
  id: string;
  c: number[];           // [x1, y1, x2, y2]
  move: number;          // 0 = none, 20 = blocks movement
  sense: number;         // 0 = none, 20 = blocks vision
  door: number;          // 0 = wall, 1 = door, 2 = secret door
  ds: number;            // Door state: 0 = closed, 1 = open, 2 = locked
}

interface SceneLight {
  x: number;
  y: number;
  bright: number;        // Bright light radius in grid units
  dim: number;           // Dim light radius in grid units
  color: string | null;  // e.g., "#ff9900", null = white
  angle: number;         // Emission angle (360 = omnidirectional)
  walls: boolean;        // Blocked by walls
  hidden: boolean;
}

interface SceneTile {
  x: number;
  y: number;
  width: number;
  height: number;
  img: string;           // Image file path
  hidden: boolean;
  elevation: number;
  rotation: number;      // Degrees
}

interface SceneDrawing {
  x: number;
  y: number;
  shape: {
    type: string;        // "r" = rectangle, "e" = ellipse, "p" = polygon, "f" = freehand
    width: number;
    height: number;
    points: number[];    // Vertex coordinates [x1,y1,x2,y2,...] for polygon/freehand
  };
  text: string;
  hidden: boolean;
  fillColor: string | null;
  strokeColor: string | null;
}

interface SceneRegion {
  id: string;
  name: string;          // e.g., "Throne Room", "Trap Zone"
  color: string | null;
  shapes: Array<{ type: string }>;
}

interface SceneTokenSummary {
  id: string;
  name: string;
  actorId: string | null;
  gridX: number;         // Grid position (Math.floor(x / gridSize))
  gridY: number;
  x: number;             // Original pixel position
  y: number;
  elevation: number;
  hidden: boolean;
  disposition: number;   // -1: hostile, 0: neutral, 1: friendly
  hp?: { value: number; max: number };
  ac?: number;
  conditions: string[];
}
```

**Example:**
```json
// Command - get active scene
{ "id": "1", "type": "get-scene", "params": {} }

// Command - get specific scene
{ "id": "2", "type": "get-scene", "params": { "sceneId": "scene-abc" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "scene-abc",
    "name": "Tavern - Ground Floor",
    "active": true,
    "img": "scenes/tavern.jpg",
    "width": 4000,
    "height": 3000,
    "grid": { "size": 100, "type": 1, "units": "ft", "distance": 5 },
    "darkness": 0.3,
    "notes": [
      { "x": 500, "y": 300, "text": "Bar counter", "label": "Bar", "entryId": null },
      { "x": 1200, "y": 800, "text": "Secret trapdoor", "label": "Trapdoor", "entryId": "journal-cellar" }
    ],
    "walls": [
      { "id": "wall-1", "c": [0, 0, 4000, 0], "move": 20, "sense": 20, "door": 0, "ds": 0 },
      { "id": "wall-2", "c": [800, 500, 800, 700], "move": 20, "sense": 20, "door": 1, "ds": 0 }
    ],
    "lights": [
      { "x": 500, "y": 500, "bright": 20, "dim": 40, "color": "#ff9900", "angle": 360, "walls": true, "hidden": false }
    ],
    "tiles": [
      { "x": 200, "y": 300, "width": 100, "height": 100, "img": "tiles/table.png", "hidden": false, "elevation": 0, "rotation": 0 }
    ],
    "drawings": [
      { "x": 400, "y": 400, "shape": { "type": "r", "width": 200, "height": 100, "points": [] }, "text": "", "hidden": false, "fillColor": "#00ff00", "strokeColor": "#000000" }
    ],
    "regions": [
      { "id": "region1", "name": "Trap Zone", "color": "#ff0000", "shapes": [{ "type": "rectangle" }] }
    ],
    "tokens": [
      { "id": "token-1", "name": "Goblin", "actorId": "actor-1", "gridX": 2, "gridY": 3, "x": 250, "y": 350, "elevation": 0, "hidden": false, "disposition": -1 },
      { "id": "token-2", "name": "Fighter", "actorId": "actor-2", "gridX": 5, "gridY": 5, "x": 500, "y": 500, "elevation": 0, "hidden": false, "disposition": 1 }
    ],
    "asciiMap": "... (ASCII map) ..."
  }
}
```

---

#### get-scenes-list

Get a summary list of all scenes in the world.

**Params:**
```typescript
interface GetScenesListParams {
  // No parameters
}
```

**Result:**
```typescript
interface SceneListResult {
  scenes: SceneSummary[];
}

interface SceneSummary {
  id: string;
  name: string;
  active: boolean;
  img: string;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-scenes-list", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "scenes": [
      { "id": "scene-1", "name": "Tavern - Ground Floor", "active": true, "img": "scenes/tavern.jpg" },
      { "id": "scene-2", "name": "Dark Forest", "active": false, "img": "scenes/forest.jpg" },
      { "id": "scene-3", "name": "Dragon's Lair", "active": false, "img": "scenes/lair.jpg" }
    ]
  }
}
```

---

#### activate-scene

Switch the active scene. All players will be moved to this scene.

**Params:**
```typescript
interface ActivateSceneParams {
  sceneId: string;       // Required - scene ID to activate
}
```

**Result:**
```typescript
interface ActivateSceneResult {
  id: string;
  name: string;
  active: boolean;       // Always true after activation
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "activate-scene", "params": { "sceneId": "scene-2" } }

// Response
{ "id": "1", "success": true, "data": { "id": "scene-2", "name": "Dark Forest", "active": true } }
```

---

#### capture-scene

Capture a screenshot of the current active scene canvas, including a grid overlay. Returns a base64-encoded WebP image.

**Params:**
```typescript
// No parameters required
interface CaptureSceneParams {}
```

**Result:**
```typescript
interface CaptureSceneResult {
  sceneId: string;
  sceneName: string;
  image: string;         // Base64-encoded image data (no data URI prefix)
  mimeType: string;      // "image/webp"
  width: number;         // Canvas width in pixels
  height: number;        // Canvas height in pixels
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "capture-scene", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "sceneId": "scene-abc",
    "sceneName": "Tavern - Ground Floor",
    "image": "UklGRh4AAABXRUJQVlA4IBIAAAAwAQCdASoBAAEAAQ...",
    "mimeType": "image/webp",
    "width": 1920,
    "height": 1080
  }
}
```

---

#### create-scene

Create a scene.

**Params:**
```typescript
interface CreateSceneParams {
  name: string;
  width?: number;
  height?: number;
  grid?: {
    type?: 'gridless' | 'square' | 'hexPointyOdd' | 'hexPointyEven' | 'hexFlatOdd' | 'hexFlatEven';
    size?: number;       // Pixels per grid space
    distance?: number;   // Units per grid space
    units?: string;      // e.g. "ft"
  };
  background?: string;   // Image path or URL
  foreground?: string;
  padding?: number;
  navigation?: boolean;  // Show in the scene navigation bar
  navName?: string;
  navOrder?: number;
  fogExploration?: boolean;
  darkness?: number;     // 0-1
  folder?: string;       // Folder ID
}
```

**Result:**
```typescript
interface SceneSummary {
  id: string;
  uuid: string;
  name: string;
  active: boolean;
  width: number;
  height: number;
  background: string | null;
  navigation: boolean;
  navName: string | null;
  navOrder: number;
  folder: string | null;
  grid: { type: SceneGridType; size: number; distance: number; units: string };
}
```

---

#### update-scene

Update a scene. Same fields as `create-scene`, all optional, plus `sceneId`. `navName: null` clears the navigation name and `folder: null` moves the scene to the root.

**Params:**
```typescript
interface UpdateSceneParams {
  sceneId: string;
  name?: string;
  width?: number;
  height?: number;
  grid?: SceneGridConfig;
  background?: string;
  foreground?: string;
  padding?: number;
  navigation?: boolean;
  navName?: string | null;
  navOrder?: number;
  fogExploration?: boolean;
  darkness?: number;
  folder?: string | null;
}
```

**Result:** `SceneSummary` (see `create-scene`).

---

#### delete-scene

**Params:** `{ sceneId: string }`

**Result:** `{ deleted: true, sceneId: string }`

---

#### clone-scene

Duplicate a scene with everything placed on it.

**Params:**
```typescript
interface CloneSceneParams {
  sourceId: string;
  name?: string;     // Name of the copy
  folder?: string;   // Folder ID
}
```

**Result:** `SceneSummary` of the new scene.

---

#### view-scene

Show a scene on the GM's canvas without activating it for players (compare `activate-scene`).

**Params:** `{ sceneId: string }`

**Result:** `{ viewed: true, sceneId: string }`

---

#### Changes to existing commands (8.19.0)

The scene settings below are new on `create-scene` and `update-scene` and are returned as `settings` by `create-scene`, `update-scene` and `get-scene`. They are validated strictly (no legacy callers): a wrong type, an unknown enum value or an out-of-range number is rejected, not clamped. Colors are `#rrggbb` only (the core would read `#abc` as `#000abc`, so short forms are refused). Absent keys are left alone; `null` clears where noted. On Foundry 14 the scene's images and elevation live on its levels: `fogOverlay`, `foreground`, `foregroundElevation` and `backgroundColor` then address the **first level** (see `get-scene-levels`).

```typescript
// Shared by create-scene and update-scene
interface SceneSettingsParams {
  weather?: string | null;          // Id from get-weather-effects; null removes the weather
  tokenVision?: boolean;            // Players see only what their tokens see
  fogOverlay?: string | null;       // Image drawn over unexplored areas; null removes it
  fogExploredColor?: string | null;   // #rrggbb; null restores the core default
  fogUnexploredColor?: string | null;
  darknessLock?: boolean;           // Foundry 12+
  blendAmbience?: boolean;          // Foundry 12+; day/night blend of the two ambiences
  globalLight?: SceneGlobalLightParams;
  baseAmbience?: SceneAmbienceParams;   // Foundry 12+
  darkAmbience?: SceneAmbienceParams;   // Foundry 12+
  initialView?: { x?: number | null; y?: number | null; scale?: number | null } | null; // whole pixels; scale >= 0.001; null resets
  playlistId?: string | null;       // Must exist; null unlinks. Changing it drops a sound outside the new playlist
  playlistSoundId?: string | null;  // A sound of the scene's playlist; null = whole playlist
  journalId?: string | null;        // Must exist; null unlinks. Changing it drops a page outside the new entry
  journalPageId?: string | null;    // A page of the scene's journal entry; null unlinks the page
  foregroundElevation?: number;     // Positive whole number of distance units. Foundry 14: first level's top (not below its bottom)
  backgroundColor?: string;         // #rrggbb. Foundry 14: first level's background color
}

interface SceneGlobalLightParams {
  enabled?: boolean;
  bright?: boolean;
  color?: string | null;            // #rrggbb; null removes the tint (Foundry 12+, like every key but enabled and darkness.max)
  alpha?: number;                   // 0-1
  luminosity?: number;              // 0-1
  saturation?: number;              // -1..1
  contrast?: number;                // -1..1
  shadows?: number;                 // 0-1
  darkness?: { min?: number; max?: number };  // 0-1; the resulting range must keep min <= max
}

interface SceneAmbienceParams {     // Ranges as in SceneAmbienceResult
  hue?: number;                     // 0 <= hue < 1
  intensity?: number;               // 0-1; 0 applies no hue
  luminosity?: number;              // -1..1
  saturation?: number;              // -1..1
  shadows?: number;                 // 0-1
}
```

`grid` of both commands gained appearance keys:

```typescript
interface SceneGridConfig {
  // type, size, distance, units as before
  style?: 'solidLines' | 'dashedLines' | 'dottedLines' | 'squarePoints' | 'diamondPoints' | 'roundPoints'; // Foundry 12+
  color?: string;      // #rrggbb
  alpha?: number;      // 0-1
  thickness?: number;  // Whole pixels, >= 1. Foundry 12+
}
```

`update-scene` only:

```typescript
interface UpdateSceneParams {
  animateDarkness?: number;         // Milliseconds (1-600000) over which clients viewing the scene fade to the new darkness; needs darkness
  initialLevelId?: string | null;   // A level of the scene to open on; null = the first level. Foundry 14+
}
```

`create-scene` and `update-scene` now return the scene summary plus `settings`:

```typescript
interface ConfiguredSceneSummary extends SceneSummary {  // SceneSummary: id, uuid, name, active, width, height, background, navigation, navName, navOrder, folder, grid
  settings: SceneSettingsResult;
}

interface SceneSettingsResult {
  weather: string | null;
  tokenVision: boolean;
  environment: {
    darkness: number;               // 0 (daylight) - 1 (full darkness)
    darknessLock: boolean;          // While locked the core drops a darkness change, unless the same update sets darknessLock
    blendAmbience: boolean;
    globalLight: {
      enabled: boolean; bright: boolean;
      color: string | null;         // #rrggbb; null = untinted
      alpha: number; luminosity: number; saturation: number; contrast: number; shadows: number;
      darkness: { min: number; max: number };  // max is what older cores called the global light threshold
    };
    baseAmbience: SceneAmbienceResult;   // Daylight color grading
    darkAmbience: SceneAmbienceResult;   // Full-darkness color grading
  };
  fog: {
    exploration: 'disabled' | 'individual' | 'shared';  // shared: Foundry 14+
    overlay: string | null;         // Foundry 14: the first level's
    exploredColor: string | null;   // #rrggbb; null = core default
    unexploredColor: string | null;
  };
  initialView: { x: number | null; y: number | null; scale: number | null };  // null = the core's choice
  playlistId: string | null;
  playlistSoundId: string | null;
  journalId: string | null;
  journalPageId: string | null;
  grid: { style: string; color: string; alpha: number; thickness: number };  // style: a SceneGridStyle or a module-registered one
  foreground: string | null;        // Foundry 14: the first level's
  foregroundElevation: number | null;  // Foundry 14: the first level's top; null = unbounded
  backgroundColor: string;          // #rrggbb; Foundry 14: the first level's
  initialLevelId?: string | null;   // Foundry 14+; omitted on older cores
}

interface SceneAmbienceResult {
  hue: number; intensity: number; luminosity: number; saturation: number; shadows: number;
}
```

`get-scene` adds `settings: SceneSettingsResult` to its result.

Errors: `Weather effect not found: <id>`, `Playlist not found: <id>`, `Playlist sound not found: <id>`, `Journal entry not found: <id>`, `Journal page not found: <id>`, `A playlist sound needs a playlist: set playlistId as well`, `A journal page needs a journal entry: set journalId as well`, `Global light darkness min (a) may not exceed max (b)`. Settings that need a newer core are refused: `The darkness lock, ambience and global light details require Foundry 12 or newer`, `Grid style and thickness require Foundry 12 or newer`, `Scene levels require Foundry 14 or newer`.

`view-scene` gains an optional level:

```typescript
interface ViewSceneParams {
  levelId?: string;   // Draw this level of the scene. Foundry 14+; refused on older cores
}
interface ViewSceneResult {
  levelId?: string;   // Present when a level was asked for
}
```

---

#### get-weather-effects

List the weather effects the running world registers, including those added by modules. The `id` is the value of a scene's `weather`.

**Params:** none (`{}`).

**Result:**
```typescript
interface GetWeatherEffectsResult {
  weatherEffects: Array<{
    id: string;      // Value for weather of create-scene / update-scene
    label: string;   // Localized name
  }>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-weather-effects", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "weatherEffects": [{ "id": "rain", "label": "Rain" }, { "id": "snow", "label": "Snow" }] } }
```

---

#### pull-users-to-scene

Move the view of connected users to a scene (the "Pull to Scene" action of the scene directory). Offline users are reported, not queued.

**Params:**
```typescript
interface PullUsersToSceneParams {
  sceneId?: string | null;   // Defaults to the active scene
  userIds?: string[];        // At least one; omitted = every connected user except this GM
  levelId?: string;          // The level they are shown. Foundry 14+; refused on older cores
}
```

**Result:**
```typescript
interface PullUsersToSceneResult {
  sceneId: string;
  pulledUserIds: string[];    // Connected users told to view the scene
  offlineUserIds: string[];   // Listed users who are not connected; nothing is sent to them
  levelId?: string;           // Present when a level was asked for
}
```

An unknown user id fails with `User not found: <id>`.

**Example:**
```json
// Command
{ "id": "1", "type": "pull-users-to-scene", "params": { "sceneId": "scene1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "pulledUserIds": ["user1", "user2"], "offlineUserIds": [] } }
```

---

#### preload-scene

Ask every connected client to start loading the scene's images and first sound. Nothing reports when they finish.

**Params:**
```typescript
interface PreloadSceneParams {
  sceneId?: string | null;   // Defaults to the active scene
  levelId?: string;          // Load this level's textures instead of the initial level's. Foundry 14+; refused on older cores
}
```

**Result:**
```typescript
interface PreloadSceneResult {
  sceneId: string;
  preloading: true;
  levelId?: string;   // Present when a level was asked for
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "preload-scene", "params": { "sceneId": "scene1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "preloading": true } }
```

---

#### regenerate-scene-thumbnail

Render a new thumbnail from the scene's background and tiles. Needs the canvas; fails with `Scene thumbnails cannot be generated while the canvas is disabled` or, for a scene without a background image or tiles, `Scene <id> has no background image or tiles to draw a thumbnail from`.

**Params:**
```typescript
interface RegenerateSceneThumbnailParams {
  sceneId?: string | null;   // Defaults to the active scene
}
```

**Result:**
```typescript
interface RegenerateSceneThumbnailResult {
  sceneId: string;
  thumb: string | null;   // The stored thumbnail path; the core appends a cache-busting query
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "regenerate-scene-thumbnail", "params": { "sceneId": "scene1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "thumb": "worlds/demo/scenes/scene1-thumb.webp" } }
```

---

#### reset-fog

Delete every user's explored areas of a scene. Clients viewing the scene redraw their fog. This cannot be undone.

**Params:**
```typescript
interface ResetFogParams {
  sceneId?: string | null;   // Defaults to the active scene
}
```

**Result:**
```typescript
interface ResetFogResult {
  sceneId: string;
  reset: true;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "reset-fog", "params": { "sceneId": "scene1" } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "reset": true } }
```

---

#### get-scene-levels

List the levels of a scene. Scene levels exist on Foundry 14+; older cores refuse with `Scene levels require Foundry 14 or newer` (the same for the other level commands). The `SceneLevelSummary` shape below is shared by the level commands.

**Params:**
```typescript
interface GetSceneLevelsParams {
  sceneId?: string | null;   // Defaults to the active scene
}
```

**Result:**
```typescript
interface GetSceneLevelsResult {
  sceneId: string;
  initialLevelId: string | null;   // The level the scene opens on
  levels: SceneLevelSummary[];
}

interface SceneLevelSummary {
  id: string;
  name: string;
  elevation: { bottom: number | null; top: number | null };   // Distance units; null = unbounded; bottom <= top
  background: {
    src: string | null;
    color: string;            // #rrggbb where the image leaves the level uncovered
    tint: string;             // #rrggbb
    alphaThreshold: number;   // 0-1: pixels less opaque than this do not block light or weather
  };
  foreground: { src: string | null; tint: string; alphaThreshold: number };
  fogOverlay: string | null;  // Image drawn over unexplored areas of this level
  positioning: {              // How the level's images sit on the scene
    anchorX: number;          // 0-1 within the image
    anchorY: number;
    offsetX: number;          // Whole pixels
    offsetY: number;
    fit: 'fill' | 'contain' | 'cover' | 'width' | 'height';
    scaleX: number;
    scaleY: number;
    rotation: number;         // Degrees, 0 <= rotation < 360
  };
  visibleLevelIds: string[];  // Other levels seen (fully or partly) from this one
  sort: number;               // Integer; levels are listed and stacked by it
  initial: boolean;           // The level the scene opens on
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-scene-levels", "params": { "sceneId": "scene1" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "sceneId": "scene1",
    "initialLevelId": "lvl1",
    "levels": [{
      "id": "lvl1", "name": "Ground floor",
      "elevation": { "bottom": 0, "top": 20 },
      "background": { "src": "maps/inn.webp", "color": "#999999", "tint": "#ffffff", "alphaThreshold": 0 },
      "foreground": { "src": null, "tint": "#ffffff", "alphaThreshold": 0 },
      "fogOverlay": null,
      "positioning": { "anchorX": 0, "anchorY": 0, "offsetX": 0, "offsetY": 0, "fit": "fill", "scaleX": 1, "scaleY": 1, "rotation": 0 },
      "visibleLevelIds": [], "sort": 0, "initial": true
    }]
  }
}
```

---

#### create-scene-level

Add a level to a scene. Only the given keys are set; ranges as in `SceneLevelSummary`, out-of-range values are rejected.

**Params:**
```typescript
interface CreateSceneLevelParams extends SceneLevelAttributes {
  sceneId?: string | null;   // Defaults to the active scene
  name: string;              // Non-empty
}

interface SceneLevelAttributes {
  elevation?: { bottom?: number | null; top?: number | null };  // Default bottom 0 and top four grid cells' distance; the range must keep bottom <= top
  background?: { src?: string | null; color?: string; tint?: string; alphaThreshold?: number };  // src: null removes the image
  foreground?: { src?: string | null; tint?: string; alphaThreshold?: number };
  fogOverlay?: string | null;   // null removes the image
  positioning?: Partial<SceneLevelSummary['positioning']>;
  visibleLevelIds?: string[];   // Replaces the whole set; every id must be another level of the scene
  sort?: number;                // Integer
}
```

**Result:** `SceneLevelSummary` plus `sceneId`.

Errors: `Level elevation top (t) may not be below its bottom (b)`, `Level not found: <id>` (a `visibleLevelIds` entry), `Failed to create level`.

**Example:**
```json
// Command
{ "id": "1", "type": "create-scene-level", "params": { "sceneId": "scene1", "name": "Cellar", "elevation": { "bottom": -20, "top": 0 } } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "id": "lvl2", "name": "Cellar", "elevation": { "bottom": -20, "top": 0 }, "sort": 1, "initial": false } }
```

---

#### update-scene-level

Change a level. Only the given keys change; `SceneLevelAttributes` as in `create-scene-level`.

**Params:**
```typescript
interface UpdateSceneLevelParams extends SceneLevelAttributes {
  sceneId?: string | null;   // Defaults to the active scene
  levelId: string;
  name?: string;             // Non-empty
}
```

**Result:** `SceneLevelSummary` plus `sceneId`.

Errors: `Level not found: <id>`, `A level cannot list itself among its visible levels: <id>`, `Level elevation top (t) may not be below its bottom (b)`.

**Example:**
```json
// Command
{ "id": "1", "type": "update-scene-level", "params": { "sceneId": "scene1", "levelId": "lvl2", "name": "Wine cellar", "visibleLevelIds": ["lvl1"] } }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scene1", "id": "lvl2", "name": "Wine cellar", "visibleLevelIds": ["lvl1"] } }
```

---

#### delete-scene-level

Delete a level. The only level of a scene cannot be deleted (`Cannot delete the only level of scene <id>`). The core also deletes what is placed on that level alone (tokens, tiles, walls, ...) and its fog exploration.

**Params:**
```typescript
interface DeleteSceneLevelParams {
  sceneId?: string | null;   // Defaults to the active scene
  levelId: string;
}
```

**Result:**
```typescript
interface DeleteSceneLevelResult {
  deleted: true;
  levelId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "delete-scene-level", "params": { "sceneId": "scene1", "levelId": "lvl2" } }

// Response
{ "id": "1", "success": true, "data": { "deleted": true, "levelId": "lvl2", "sceneId": "scene1" } }
```

---

### Item Management

#### get-items

Get a list of all world-level items (not in actors' inventories).

**Params:**
```typescript
// No parameters required
interface GetItemsParams {}
```

**Result:**
```typescript
type GetItemsResult = ItemData[];

interface ItemData {
  id: string;
  uuid?: string;
  name: string;
  type: string;
  img: string;
  folder?: string | null;
  system: Record<string, unknown>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-items", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    { "id": "item-1", "name": "Healing Potion", "type": "consumable", "img": "icons/potions/healing.png", "system": { "quantity": 5 } },
    { "id": "item-2", "name": "Longsword +1", "type": "weapon", "img": "icons/weapons/sword.png", "system": {} }
  ]
}
```

---

#### get-item

Get detailed information about a single world-level item.

**Params:**
```typescript
interface GetItemParams {
  itemId: string;
}
```

**Result:** `ItemData`

**Example:**
```json
{ "id": "1", "type": "get-item", "params": { "itemId": "item-1" } }
```

---

#### filter-items

Search world-level items with structured D&D 5e-aware filters. All filters combine with AND; values inside an array filter combine with OR. Returns minimal `{ id, name }` summaries — use `get-item` for details. An item that lacks a filtered field is silently excluded.

**Params:**
```typescript
interface FilterItemsParams {
  name?: string;                 // substring, case-insensitive
  type?: string[];               // 'weapon' | 'equipment' | 'consumable' | 'tool' | 'container' | 'loot' | 'spell' |
                                 // 'feat' | 'background' | 'race' | 'class' | 'subclass' | 'feature'
  rarity?: string[];             // 'common' | 'uncommon' | 'rare' | 'veryRare' | 'legendary' | 'artifact'
  spellSchool?: string[];        // 'abjuration' | 'conjuration' | 'divination' | 'enchantment' | 'evocation' |
                                 // 'illusion' | 'necromancy' | 'transmutation'
  requiresAttunement?: boolean;
  identified?: boolean;
  hasActivities?: boolean;
  isContainer?: boolean;
  weight?: { min?: number; max?: number };
  price?: { min?: number; max?: number };
  spellLevel?: { min?: number; max?: number };
  folder?: { id?: string; name?: string; recursive?: boolean };
  limit?: number;                // 1-200, default 50
  offset?: number;               // ≥ 0, default 0
}
```

**Result:**
```typescript
interface FilterItemsResult {
  results: Array<{ id: string; name: string }>;
  total: number;             // count after filtering, before pagination
  hasMore: boolean;
}
```

**Example:**
```json
{ "id": "1", "type": "filter-items", "params": { "type": ["spell"], "spellLevel": { "min": 1, "max": 3 }, "spellSchool": ["evocation"] } }
```

---

#### create-item

Create a world-level item (not in an actor's inventory).

**Params:**
```typescript
interface CreateItemParams {
  name: string;
  type: string;                     // System item type, e.g. "weapon", "spell"
  folder?: string;                  // Folder ID
  img?: string;
  system?: Record<string, unknown>; // System-specific data
}
```

**Result:**
```typescript
interface WorldItemResult {
  id: string;
  uuid: string;
  name: string;
  type: string;
  img: string;
  folder: string | null;
}
```

---

#### create-item-from-compendium

Import an item from a compendium pack into the world (not onto an actor; see `add-item-from-compendium` for that).

**Params:**
```typescript
interface CreateItemFromCompendiumParams {
  packId: string;     // e.g. "dnd5e.items"
  itemId: string;     // Document ID inside the pack
  name?: string;      // Rename the imported copy
  folder?: string;    // Folder ID
}
```

**Result:** `WorldItemResult` (see `create-item`). Errors: `Compendium pack not found: <packId>`, `Item not found in compendium: <itemId>`.

---

#### update-item

Update a world-level item.

**Params:**
```typescript
interface UpdateItemParams {
  itemId: string;
  name?: string;
  img?: string;
  folder?: string | null;           // null = move to root
  system?: Record<string, unknown>;
}
```

**Result:** `WorldItemResult` (see `create-item`).

---

#### delete-item

Delete a world-level item.

**Params:**
```typescript
interface DeleteItemParams {
  itemId: string;
}
```

**Result:**
```typescript
interface DeleteItemResult {
  deleted: true;
  itemId: string;
}
```

---

#### get-actor-items

Get items from actor's inventory with optional filtering.

**Params:**
```typescript
interface GetActorItemsParams {
  actorId: string;
  type?: string;           // Filter by item type (weapon, spell, consumable, etc.)
  equipped?: boolean;      // Filter by equipped status
  hasActivities?: boolean; // Filter items with activities (D&D 5e 2024)
}
```

**Result:**
```typescript
interface ActorItemsResult {
  actorId: string;
  actorName: string;
  items: ItemDetailSummary[];
}

interface ItemDetailSummary {
  id: string;
  name: string;
  type: string;
  img: string;
  equipped: boolean;
  quantity: number;
  hasActivities: boolean;
  activityTypes: string[];  // e.g., ["attack", "damage", "save"]
  description: string;
  damage: object | null;
  range: object | null;
}
```

**Example:**
```json
// Command - get all weapons
{ "id": "1", "type": "get-actor-items", "params": { "actorId": "abc123", "type": "weapon" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "actorId": "abc123",
    "actorName": "Aragorn",
    "items": [
      {
        "id": "item-456",
        "name": "Longsword",
        "type": "weapon",
        "img": "icons/weapons/swords/sword.png",
        "equipped": true,
        "quantity": 1,
        "hasActivities": true,
        "activityTypes": ["attack", "damage"],
        "description": "A fine longsword",
        "damage": {},
        "range": {}
      }
    ]
  }
}
```

---

#### dnd5e/use-item

Use/activate an item (cast spell, use consumable, attack with weapon).

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `use-item` still works as a **deprecated alias** routing to the same handler.

**Params:**
```typescript
interface UseItemParams {
  actorId: string;
  itemId: string;
  activityId?: string;     // Specific activity ID (D&D 5e 2024)
  activityType?: string;   // Activity type filter (attack, damage, save, heal)
  consume?: boolean;       // Consume resources (default: true)
  scaling?: number;        // Spell slot level for scaling
  showInChat?: boolean;    // Show in chat (default: true)
}
```

**Result:**
```typescript
interface UseItemResult {
  itemId: string;
  itemName: string;
  itemType: string;
  activityUsed?: ActivityInfo;
  rolls: RollResult[];
  chatMessageId?: string;
  status?: ActivationStatus;            // Only for a self-targeted heal (see below)
  dialog?: UserDialogKind;
  warning?: string;                     // "no_roll_performed": the card was posted but nothing was rolled
  appliedHealing?: AppliedHitPoints;    // HP before/after per token, when the module or Midi-QOL applied it
}

interface ActivityInfo {
  id: string;
  name: string;
  type: string;
}
```

A **self-targeted heal activity** (Second Wind, Lay on Hands on yourself) runs through the `dnd5e/activate-item` pipeline instead (module 8.14+): the healing roll is made and applied — by Midi-QOL, or by the module without it — and the answer carries `status`, `appliedHealing` and, when nothing was rolled, `warning: "no_roll_performed"` rather than a silent success.

**Example:**
```json
// Command - cast Fireball at 4th level
{
  "id": "1",
  "type": "use-item",
  "params": {
    "actorId": "abc123",
    "itemId": "spell-fireball",
    "scaling": 4,
    "showInChat": true
  }
}

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "itemId": "spell-fireball",
    "itemName": "Fireball",
    "itemType": "spell",
    "activityUsed": { "id": "act-1", "name": "Cast", "type": "save" },
    "rolls": [{ "total": 32, "formula": "9d6", "dice": [{ "type": "d6", "count": 9, "results": [4,5,3,6,2,4,3,3,2] }] }],
    "chatMessageId": "msg-xyz"
  }
}
```

---

#### dnd5e/activate-item

> **Naming (v8.7.0+):** Canonical, system-namespaced name. The legacy `activate-item` still works as a **deprecated alias** routing to the same handler.

Activate an item natively, triggering the full Foundry automation pipeline. Unlike `use-item`, this command does **not** suppress hooks or dialogs, allowing automation modules like **Midi-QOL** to intercept the call and execute the full combat sequence (attack roll -> AC check -> damage -> HP reduction -> effects).

Supports programmatic targeting -- set `targetTokenIds` so automation modules know which tokens to resolve attacks against.

**Params:**
```typescript
interface ActivateItemParams {
  actorId: string;           // ID of the actor using the item
  itemId: string;            // ID of the item in the actor's inventory
  activityId?: string;       // Specific activity ID (D&D 5e 2024 activities system)
  activityType?: string;     // Activity type filter: "attack", "damage", "save", "heal", "check", "utility"
  targetTokenIds?: string[]; // Token IDs on the active scene to set as targets before activation
  templatePosition?: { x: number; y: number; direction?: number };  // Position for spell template
  spellLevel?: number;       // Cast at a specific spell level

  // module 8.14+
  attackerTokenId?: string;  // Act as this token of the actor (its synthetic actor when unlinked); controlled first
  attackMode?: string;       // "oneHanded" | "twoHanded" | "offhand" | "thrown" | "thrown-offhand"
  ammunition?: string | false; // Ammunition item id, or false to attack without consuming any
  consume?: { spellSlot?: boolean; itemUses?: boolean; ammunition?: boolean };
  fastForward?: boolean;     // Default true: skip every dialog, auto-roll attack and damage
  advantage?: boolean;       // One-off, this use only — no effect document is created
  disadvantage?: boolean;
  attackBonus?: number | string;  // Added to this attack roll: 2, "1d4"
  damageBonus?: string;      // Added to the first damage part: "1d6" for Sneak Attack
  targetAcBonus?: number;    // Added to every target's AC for this hit check (Midi-QOL only)
}
```

Both flags at once are a validation error (`Cannot have both advantage and disadvantage`).

**Result:**
```typescript
interface ActivateItemResult {
  itemId: string;            // ID of the used item
  itemName: string;          // Display name of the item (e.g., "Longsword", "Fireball")
  itemType: string;          // Item type: "weapon", "spell", "consumable", "equipment", "feat", etc.
  activityUsed?: ActivityInfo; // Present when item has D&D 5e activities. Absent when item has no activities.
  activated: boolean;        // false only when a dialog opened before the use went through
  status: ActivationStatus;  // module 8.14+, see below
  dialog?: UserDialogKind;   // The dialog that opened, when status is "awaiting_user_dialog"
  targetsSet: number;        // Number of targets set before activation (0 if targetTokenIds not provided)
  rolls: RollResult[];       // Rolls from use() plus, without Midi-QOL, the attack or damage roll dnd5e made afterwards
  chatMessageId?: string;    // ID of the chat message created in Foundry. Present when Foundry creates a chat card.
  workflow?: MidiWorkflowResult; // Midi-QOL automation results. ONLY present when Midi-QOL module is installed and active.
  appliedDamage?: AppliedHitPoints;  // HP before/after per token id (Midi-QOL damage list, checked against the actor)
  appliedHealing?: AppliedHitPoints; // Same for healing; without Midi-QOL the module applies heal activities itself
  warning?: string;          // "no_roll_performed" | "midi_workflow_timeout" | "midi_workflow_aborted"
}

type ActivationStatus = 'completed' | 'awaiting_user_dialog' | 'workflow_timeout' | 'workflow_aborted';
type UserDialogKind = 'attack-roll' | 'consume' | 'damage' | 'other';

type AppliedHitPoints = Record<string, {
  applied: boolean;          // HP on the actor now matches what the workflow computed
  hpBefore: number;
  hpAfter: number;
  tempBefore?: number;
  tempAfter?: number;
}>;

interface ActivityInfo {
  id: string;                // Activity ID within the item
  name: string;              // Activity display name (e.g., "Attack", "Cast", "Heal")
  type: string;              // Activity type: "attack", "damage", "save", "heal", "check", "utility"
}

interface RollResult {
  total: number;             // Final roll total (e.g., 18 for "1d20+5" roll of 13)
  formula: string;           // Roll formula as string (e.g., "1d20+5", "2d6+3")
  dice: DiceResult[];        // Individual dice breakdowns
  isCritical?: boolean;      // true if natural 20 on d20 attack roll
  isFumble?: boolean;        // true if natural 1 on d20 attack roll
  mode?: 'advantage' | 'normal' | 'disadvantage';  // What dnd5e applied to the d20
  kept?: number;             // The d20 result that stayed after kh/kl
}

interface DiceResult {
  type: string;              // Dice type: "d20", "d6", "d8", "d10", "d12", etc.
  count: number;             // Number of dice rolled (e.g., 2 for "2d6")
  results: number[];         // Individual die results (e.g., [4, 6] for 2d6)
}

interface MidiWorkflowResult {
  attackTotal: number | undefined;      // Total attack roll value. undefined for non-attack items (potions, spells with saves only).
  damageTotal: number | undefined;      // Total damage dealt. undefined if attack missed or no damage component.
  isCritical: boolean;                  // true if the attack was a critical hit (natural 20)
  isFumble: boolean;                    // true if the attack was a fumble (natural 1)
  hitTargetIds: string[];               // Token IDs that were HIT by the attack. Empty array if attack missed or spell with saves.
  saveTargetIds: string[];              // Token IDs that SUCCEEDED their saving throw. For spells like Fireball.
  failedSaveTargetIds: string[];        // Token IDs that FAILED their saving throw. These take full damage/effects.
}
```

**Presence rules for optional fields:**

| Field | When present | When absent |
|---|---|---|
| `activityUsed` | Item has D&D 5e activities | Item has no activities (falls back to `item.use()`) |
| `chatMessageId` | Foundry created a chat card | No chat message was created |
| `rolls[]` | Always present | Empty array `[]` if no rolls (Midi-QOL handles rolling) |
| `workflow` | Midi-QOL module is installed, active, and completed | Midi-QOL not installed, inactive, timed out (25 s → `status: "workflow_timeout"`) or aborted (`"workflow_aborted"`) |
| `appliedDamage` / `appliedHealing` | A workflow or the module changed HP | Nothing landed |
| `dialog` | `status` is `awaiting_user_dialog` | Otherwise |
| `workflow.attackTotal` | Attack item (weapon, spell attack) | Non-attack items (potion, spell with save only) |
| `workflow.damageTotal` | Attack hit or AoE damage applied | Attack missed with no damage |

**Difference from `use-item`:**

| | `use-item` | `activate-item` |
|---|---|---|
| Foundry hooks | Suppressed (`configure: false`, `shiftKey: true`) | Native (not suppressed) |
| Midi-QOL | Does not trigger | Full automation pipeline |
| Targeting | Not supported | `targetTokenIds` sets targets before activation |
| Returns rolls | Always (from suppressed Foundry call) | From native call + Midi-QOL workflow data |
| Dialogs | Suppressed | Skipped and auto-rolled by default (`fastForward: true`); a dialog that still opens is reported at once as `status: "awaiting_user_dialog"` and the use finishes when the GM clicks |
| Use case | Silent/programmatic operations | Combat actions, spellcasting, item usage with full visualization |

**Midi-QOL detection:** The module checks `game.modules.get('midi-qol')?.active` before activation. If Midi-QOL is active, it arms a `midi-qol.RollComplete` listener before calling `activity.use()` and resolves when the workflow completes, when Midi deletes the usage card (abort), or after 25 s (timeout) — below the platform's 30 s command gate. `attackMode`, `advantage` / `disadvantage` and the fast-forward flags reach Midi through `usage.midiOptions.workflowOptions`; `targetAcBonus` through `workflow.targetACModifiers` in `midi-qol.preCheckHits`. Without Midi-QOL the module hooks dnd5e's own `preRollAttackV2` / `preRollDamageV2` for the same choices, waits up to 5 s for the roll dnd5e triggers after `use()`, and applies heal activities itself. A consumable destroyed by its last use is kept at quantity 0 until the rolls are over, then deleted.

**Examples:**

```json
// === Melee attack with Midi-QOL active ===

// Command
{
  "id": "1",
  "type": "activate-item",
  "params": {
    "actorId": "goblin-actor",
    "itemId": "scimitar-id",
    "targetTokenIds": ["fighter-token"]
  }
}

// Response -- attack HIT
{
  "id": "1",
  "success": true,
  "data": {
    "itemId": "scimitar-id",
    "itemName": "Scimitar",
    "itemType": "weapon",
    "activityUsed": { "id": "act-1", "name": "Attack", "type": "attack" },
    "activated": true,
    "targetsSet": 1,
    "rolls": [
      {
        "total": 17,
        "formula": "1d20+4",
        "dice": [{ "type": "d20", "count": 1, "results": [13] }]
      }
    ],
    "chatMessageId": "msg-abc",
    "workflow": {
      "attackTotal": 17,
      "damageTotal": 8,
      "isCritical": false,
      "isFumble": false,
      "hitTargetIds": ["fighter-token"],
      "saveTargetIds": [],
      "failedSaveTargetIds": []
    }
  }
}

// === Critical hit ===
{
  "id": "2",
  "success": true,
  "data": {
    "itemId": "scimitar-id",
    "itemName": "Scimitar",
    "itemType": "weapon",
    "activityUsed": { "id": "act-1", "name": "Attack", "type": "attack" },
    "activated": true,
    "targetsSet": 1,
    "rolls": [
      { "total": 24, "formula": "1d20+4", "dice": [{ "type": "d20", "count": 1, "results": [20] }], "isCritical": true }
    ],
    "chatMessageId": "msg-def",
    "workflow": {
      "attackTotal": 24,
      "damageTotal": 14,
      "isCritical": true,
      "isFumble": false,
      "hitTargetIds": ["fighter-token"],
      "saveTargetIds": [],
      "failedSaveTargetIds": []
    }
  }
}

// === Attack MISSED ===
{
  "id": "3",
  "success": true,
  "data": {
    "itemId": "scimitar-id",
    "itemName": "Scimitar",
    "itemType": "weapon",
    "activityUsed": { "id": "act-1", "name": "Attack", "type": "attack" },
    "activated": true,
    "targetsSet": 1,
    "rolls": [
      { "total": 8, "formula": "1d20+4", "dice": [{ "type": "d20", "count": 1, "results": [4] }] }
    ],
    "chatMessageId": "msg-ghi",
    "workflow": {
      "attackTotal": 8,
      "isCritical": false,
      "isFumble": false,
      "hitTargetIds": [],
      "saveTargetIds": [],
      "failedSaveTargetIds": []
    }
  }
}

// === Fireball (save-based AoE) with Midi-QOL ===
{
  "id": "4",
  "type": "activate-item",
  "params": {
    "actorId": "wizard-actor",
    "itemId": "fireball-id",
    "targetTokenIds": ["goblin-1", "goblin-2", "goblin-3"]
  }
}

// Response -- 2 failed saves, 1 saved
{
  "id": "4",
  "success": true,
  "data": {
    "itemId": "fireball-id",
    "itemName": "Fireball",
    "itemType": "spell",
    "activityUsed": { "id": "act-1", "name": "Cast", "type": "save" },
    "activated": true,
    "targetsSet": 3,
    "rolls": [],
    "chatMessageId": "msg-jkl",
    "workflow": {
      "damageTotal": 28,
      "isCritical": false,
      "isFumble": false,
      "hitTargetIds": [],
      "saveTargetIds": ["goblin-2"],
      "failedSaveTargetIds": ["goblin-1", "goblin-3"]
    }
  }
}

// === Healing Potion (no target, no Midi-QOL workflow) ===
{
  "id": "5",
  "type": "activate-item",
  "params": {
    "actorId": "fighter-actor",
    "itemId": "healing-potion-id"
  }
}

// Response -- no targets, basic rolls only
{
  "id": "5",
  "success": true,
  "data": {
    "itemId": "healing-potion-id",
    "itemName": "Potion of Healing",
    "itemType": "consumable",
    "activated": true,
    "targetsSet": 0,
    "rolls": [
      { "total": 7, "formula": "2d4+2", "dice": [{ "type": "d4", "count": 2, "results": [3, 2] }] }
    ],
    "chatMessageId": "msg-mno"
  }
}

// === Without Midi-QOL installed (vanilla Foundry) ===
{
  "id": "6",
  "success": true,
  "data": {
    "itemId": "scimitar-id",
    "itemName": "Scimitar",
    "itemType": "weapon",
    "activityUsed": { "id": "act-1", "name": "Attack", "type": "attack" },
    "activated": true,
    "targetsSet": 1,
    "rolls": [
      { "total": 15, "formula": "1d20+4", "dice": [{ "type": "d20", "count": 1, "results": [11] }] }
    ],
    "chatMessageId": "msg-pqr"
  }
}
```

---

#### add-item-to-actor

Create a new item directly in an actor's inventory.

**Params:**
```typescript
interface AddItemToActorParams {
  actorId: string;
  name: string;
  type: string;              // "weapon", "equipment", "consumable", "loot", "spell", etc.
  img?: string;              // Item icon path
  system?: ItemSystemData;   // System-specific data
}

interface ItemSystemData {
  description?: { value: string };
  quantity?: number;
  weight?: { value: number; units?: string };
  price?: { value: number; denomination?: string };
  rarity?: string;           // "common", "uncommon", "rare", "veryRare", "legendary"
  identified?: boolean;
  equipped?: boolean;
  attunement?: number;
}
```

**Result:**
```typescript
interface ItemResult {
  id: string;
  name: string;
  type: string;
  img: string;
  actorId: string;
  actorName: string;
}
```

**Example:**
```json
// Command - give 50 gold pieces
{
  "id": "1",
  "type": "add-item-to-actor",
  "params": {
    "actorId": "abc123",
    "name": "Gold Coins",
    "type": "loot",
    "system": {
      "quantity": 50,
      "price": { "value": 1, "denomination": "gp" }
    }
  }
}

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "item-new-001",
    "name": "Gold Coins",
    "type": "loot",
    "img": "icons/commodities/currency/coins-gold.png",
    "actorId": "abc123",
    "actorName": "Aragorn"
  }
}
```

---

#### add-item-from-compendium

Add an item from a compendium pack to an actor's inventory. Useful for giving standard SRD equipment, weapons, potions, etc.

**Params:**
```typescript
interface AddItemFromCompendiumParams {
  actorId: string;
  packId: string;      // Compendium ID, e.g., "dnd5e.items"
  itemId: string;      // Item ID within compendium
  name?: string;       // Override item name
  quantity?: number;   // Override quantity
}
```

**Result:** `ItemResult`

**Example:**
```json
// Command - give Healing Potion from SRD
{
  "id": "1",
  "type": "add-item-from-compendium",
  "params": {
    "actorId": "abc123",
    "packId": "dnd5e.items",
    "itemId": "potion-of-healing-id",
    "quantity": 3
  }
}

// Command - give custom-named weapon
{
  "id": "2",
  "type": "add-item-from-compendium",
  "params": {
    "actorId": "abc123",
    "packId": "dnd5e.items",
    "itemId": "longsword-id",
    "name": "Flame Tongue Longsword"
  }
}
```

---

#### update-actor-item

Update an existing item in an actor's inventory.

**Params:**
```typescript
interface UpdateActorItemParams {
  actorId: string;
  itemId: string;
  name?: string;
  img?: string;
  system?: Partial<ItemSystemData>;  // Partial update
}
```

**Result:** `ItemResult`

**Example:**
```json
// Command - update quantity (consume 2 potions)
{
  "id": "1",
  "type": "update-actor-item",
  "params": {
    "actorId": "abc123",
    "itemId": "potion-item-id",
    "system": { "quantity": 1 }
  }
}

// Command - equip item
{
  "id": "2",
  "type": "update-actor-item",
  "params": {
    "actorId": "abc123",
    "itemId": "armor-item-id",
    "system": { "equipped": true }
  }
}
```

---

#### delete-actor-item

Remove an item from an actor's inventory.

**Params:**
```typescript
interface DeleteActorItemParams {
  actorId: string;
  itemId: string;
}
```

**Result:** `DeleteResult`

**Example:**
```json
{ "id": "1", "type": "delete-actor-item", "params": { "actorId": "abc123", "itemId": "broken-sword-id" } }
{ "id": "1", "success": true, "data": { "deleted": true } }
```

---

#### Changes to existing commands (8.19.0)

**get-actor-items**, **add-item-to-actor**, **update-actor-item** and **delete-actor-item** can address one token's own actor instead of a world actor (an unlinked token keeps its items to itself). A token id wins over an actor id; an empty or null `sceneId` means the active scene. The new params are validated strictly (`tokenId` must be a non-empty string when given).

```typescript
interface ActorItemOwnerAddress {
  actorId?: string;           // World actor id; required unless tokenId is given
  tokenId?: string | null;
  sceneId?: string | null;    // The token's scene; the active scene when omitted
}

interface GetActorItemsParams extends ActorItemOwnerAddress { type?: string; equipped?: boolean; hasActivities?: boolean }
interface AddItemToActorParams extends ActorItemOwnerAddress { /* ...existing params */ sort?: number }
interface UpdateActorItemParams extends ActorItemOwnerAddress { /* ...existing params */ sort?: number }
interface DeleteActorItemParams extends ActorItemOwnerAddress { itemId: string }
```

`sort` (an integer; a fractional value is a validation error) sets the item's position among the actor's items. It is also accepted by **create-item** (position in its folder of the Items directory) and **update-item**. The result shapes are unchanged.

Item data that automation modules or the game system run later (Item Macro code, DAE / Midi-QOL macro fields and similar, found in `system` or flags; since 8.21.0 also Daggerheart's action triggers `system.actions.<id>.triggers[].command` / `system.attack.triggers[].command` and macro actions `system.actions.<id>.macro`) obeys the "Allow Script Macros" opt-in on every write path of these commands: without it the write is refused with `Script macros are disabled: <path> makes <module> run <what>. Enable "Allow Script Macros" in module settings to write it via API.` A carrier already stored with the same value stays editable.

**Example:**
```json
// Command
{ "id": "1", "type": "update-actor-item", "params": { "tokenId": "tok1", "sceneId": "scn1", "itemId": "itm1", "sort": 200000 } }

// Response
{ "id": "1", "success": true, "data": { "id": "itm1", "name": "Longsword", "type": "weapon", "img": "icons/weapons/swords/sword-guard.webp", "actorId": "act1", "actorName": "Goblin" } }
```

---

---

### Effect Management

#### get-actor-effects

Get all active effects on an actor.

**Params:**
```typescript
interface GetActorEffectsParams {
  actorId?: string;      // World actor. Either this or tokenId is required.
  tokenId?: string;      // One token's actor instead (module 8.14+): unlinked tokens keep their own effects
  sceneId?: string;      // Defaults to the active scene
  includeDisabled?: boolean;  // Include disabled effects (default: true)
}
```

**Result:**
```typescript
interface ActorEffectsResult {
  actorId: string;
  actorName: string;
  effects: EffectSummary[];
  activeStatuses: string[];   // Currently active status IDs
}

interface EffectSummary {
  id: string;
  name: string;
  img: string;
  disabled: boolean;
  isTemporary: boolean;
  statuses: string[];
  origin: string | null;
  changes?: EffectChangeData[];
  duration?: EffectDurationData;
}

interface EffectChangeData {
  key: string;    // e.g., "system.attributes.ac.bonus"
  value: string;
  mode: number;   // See change modes below
}

interface EffectDurationData {
  seconds?: number;
  rounds?: number;
  turns?: number;
}
```

**Change Modes:**

| Mode | Name | Description |
|------|------|-------------|
| 0 | CUSTOM | Custom handling |
| 1 | MULTIPLY | Multiply value |
| 2 | ADD | Add to value |
| 3 | DOWNGRADE | Use lower value |
| 4 | UPGRADE | Use higher value |
| 5 | OVERRIDE | Replace value |

**Example:**
```json
// Command
{ "id": "1", "type": "get-actor-effects", "params": { "actorId": "abc123" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "actorId": "abc123",
    "actorName": "Aragorn",
    "effects": [
      {
        "id": "effect-001",
        "name": "Bless",
        "img": "icons/magic/holy/bless.png",
        "disabled": false,
        "isTemporary": true,
        "statuses": [],
        "origin": "Item.spell-123",
        "changes": [{ "key": "system.bonuses.abilities.save", "value": "1d4", "mode": 2 }],
        "duration": { "rounds": 10 }
      },
      {
        "id": "effect-002",
        "name": "Prone",
        "img": "icons/conditions/prone.png",
        "disabled": false,
        "isTemporary": false,
        "statuses": ["prone"],
        "origin": null
      }
    ],
    "activeStatuses": ["prone"]
  }
}
```

---

#### toggle-actor-status

Toggle a D&D 5e status condition on/off.

**Params:**
```typescript
interface ToggleActorStatusParams {
  actorId?: string;      // World actor. Either this or tokenId is required.
  tokenId?: string;      // One token's actor instead (module 8.14+): unlinked tokens keep their own effects
  sceneId?: string;      // Defaults to the active scene
  statusId: string;      // See available statuses below
  active?: boolean;      // Force active/inactive state
  overlay?: boolean;     // Show as large overlay on token
}
```

**Available Status IDs:**

| Status | Status | Status |
|--------|--------|--------|
| `blinded` | `frightened` | `petrified` |
| `charmed` | `grappled` | `poisoned` |
| `concentrating` | `incapacitated` | `prone` |
| `dead` | `invisible` | `restrained` |
| `deafened` | `paralyzed` | `stunned` |
| `exhaustion` | | `unconscious` |

**Result:**
```typescript
interface ToggleStatusResult {
  actorId: string;
  statusId: string;
  active: boolean;       // New state
  effectId?: string;     // Effect ID if created
}
```

**Example:**
```json
// Command - apply stunned condition
{ "id": "1", "type": "toggle-actor-status", "params": { "actorId": "abc123", "statusId": "stunned", "active": true } }

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "statusId": "stunned", "active": true, "effectId": "effect-new-001" } }

// Command - remove stunned condition
{ "id": "2", "type": "toggle-actor-status", "params": { "actorId": "abc123", "statusId": "stunned", "active": false } }

// Response
{ "id": "2", "success": true, "data": { "actorId": "abc123", "statusId": "stunned", "active": false } }
```

---

#### add-actor-effect

Create a custom ActiveEffect on an actor.

**Params:**
```typescript
interface AddActorEffectParams {
  actorId?: string;      // World actor. Either this or tokenId is required.
  tokenId?: string;      // One token's actor instead (module 8.14+): unlinked tokens keep their own effects
  sceneId?: string;      // Defaults to the active scene
  name: string;
  img?: string;
  disabled?: boolean;
  origin?: string;              // Source reference, e.g., "Item.spell-id"
  statuses?: string[];          // Associated status IDs
  changes?: EffectChangeData[];
  duration?: EffectDurationData;
}
```

**Result:**
```typescript
interface AddEffectResult {
  actorId: string;
  effectId: string;
  name: string;
}
```

**Example:**
```json
// Command - add Shield of Faith effect (+2 AC for 10 minutes)
{
  "id": "1",
  "type": "add-actor-effect",
  "params": {
    "actorId": "abc123",
    "name": "Shield of Faith",
    "img": "icons/magic/defensive/shield.png",
    "changes": [{ "key": "system.attributes.ac.bonus", "value": "2", "mode": 2 }],
    "duration": { "seconds": 600 }
  }
}

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "effectId": "effect-new-002", "name": "Shield of Faith" } }
```

---

#### remove-actor-effect

Remove an effect from an actor.

**Params:**
```typescript
interface RemoveActorEffectParams {
  actorId?: string;      // World actor. Either this or tokenId is required.
  tokenId?: string;      // One token's actor instead (module 8.14+): unlinked tokens keep their own effects
  sceneId?: string;      // Defaults to the active scene
  effectId: string;
}
```

**Result:**
```typescript
interface RemoveEffectResult {
  actorId: string;
  effectId: string;
  removed: boolean;
}
```

**Example:**
```json
{ "id": "1", "type": "remove-actor-effect", "params": { "actorId": "abc123", "effectId": "effect-001" } }
{ "id": "1", "success": true, "data": { "actorId": "abc123", "effectId": "effect-001", "removed": true } }
```

---

#### update-actor-effect

Update an existing effect's properties.

**Params:**
```typescript
interface UpdateActorEffectParams {
  actorId?: string;      // World actor. Either this or tokenId is required.
  tokenId?: string;      // One token's actor instead (module 8.14+): unlinked tokens keep their own effects
  sceneId?: string;      // Defaults to the active scene
  effectId: string;
  name?: string;
  img?: string;
  disabled?: boolean;
  changes?: EffectChangeData[];
  duration?: EffectDurationData;
}
```

**Result:**
```typescript
interface UpdateEffectResult {
  actorId: string;
  effectId: string;
  name: string;
}
```

**Example:**
```json
// Command - disable an effect
{ "id": "1", "type": "update-actor-effect", "params": { "actorId": "abc123", "effectId": "effect-001", "disabled": true } }

// Response
{ "id": "1", "success": true, "data": { "actorId": "abc123", "effectId": "effect-001", "name": "Bless" } }
```

---

#### Changes to existing commands (8.19.0)

**add-actor-effect** gains optional params (validated strictly):

```typescript
interface AddActorEffectParams {
  // ...existing params
  duration?: EffectDurationData;       // Foundry 14 keeps one unit: of several, the first non-zero of seconds, turns, rounds (in that order) is kept
  type?: string;                       // The effect subtype; checked against the world's registered types (Foundry 12+). Default "base"
  system?: Record<string, unknown>;    // Type data of the subtype, opaque to the bridge (Foundry 12+)
  description?: string;                // HTML
  sort?: number;                       // An integer
  showIcon?: 'never' | 'conditional' | 'always';  // Foundry 14+ only
}
```

**update-actor-effect** gains:

```typescript
interface UpdateActorEffectParams {
  // ...existing params
  duration?: EffectDurationData;       // Same single-unit rule on Foundry 14 as above
  system?: Record<string, unknown>;    // Type data, merged into the stored one (Foundry 12+)
  description?: string;                // HTML; an empty string clears it
  sort?: number;                       // An integer
  showIcon?: 'never' | 'conditional' | 'always';  // Foundry 14+ only
  tint?: string;                       // #rrggbb (#rgb is expanded)
  origin?: string | null;              // A document UUID; null clears it. Foundry 14 refuses anything else
  statuses?: string[];                 // Replaces the whole set
}
```

An unknown subtype is refused with `Unknown effect type: <id> (valid: ...)`; an unparsable origin with `Invalid effect origin: <origin> (<reason>)`; `showIcon` on older cores with `Effect icon visibility requires Foundry 14 or newer`. Results are unchanged (`{ actorId, effectId, name }`).

Effect changes that automation modules run (DAE / Midi-QOL `macro.execute` / `macro.itemMacro` / `macro.activityMacro*` changes, `onUpdate*` macros, OverTime macros and conditions, non-literal Midi or dnd5e flag values, and similar) obey the "Allow Script Macros" opt-in on every effect write, including the new item-effect commands: without it the write is refused with `Script macros are disabled: <path> makes <module> run <what>. Enable "Allow Script Macros" in module settings to write it via API.`

---

#### get-actor-effect

Read one active effect of an actor as the core stores it (full snapshot, not the summary of `get-actor-effects`).

**Params:**
```typescript
interface GetActorEffectParams {
  actorId?: string | null;   // World actor id. Either this or tokenId is required
  tokenId?: string | null;   // A token's actor instead (unlinked tokens keep their own effects)
  sceneId?: string | null;   // Scene the token is on; defaults to the active scene
  effectId: string;
}
```

**Result:**
```typescript
type ActorEffectResult = ActiveEffectDetails & {
  actorId: string;
  tokenId: string | null;    // The token the actor was reached through; null for a world actor
  sceneId: string | null;
};

interface ActiveEffectDetails {
  id: string;
  name: string;
  img: string | null;        // null when the effect has no icon of its own
  type: string;              // The effect subtype ("base" unless the system registers others)
  disabled: boolean;
  transfer: boolean;         // For an effect on an item: whether it applies to the actor that owns the item. Always false on an actor
  description: string;       // HTML; empty when there is none
  tint: string;              // #rrggbb
  origin: string | null;     // The UUID of the document the effect came from
  statuses: string[];
  sort: number;
  changes: ActiveEffectChange[];
  duration: ActiveEffectDuration | null;   // null for a permanent effect
  showIcon?: 'never' | 'conditional' | 'always';   // Foundry 14+. Omitted on older cores
  system: Record<string, unknown>;         // Type data of the subtype, opaque. On Foundry 14 its changes list is reported as `changes`
}

interface ActiveEffectChange {
  key: string;               // Attribute path, e.g. "system.attributes.ac.bonus"
  type: string;              // custom, multiply, add, downgrade, upgrade, override; Foundry 14 adds subtract and system-registered types
  value: unknown;            // Always a string on Foundry 13, any JSON value on Foundry 14
  priority: number | null;   // null when the core default priority of the type applies
  phase?: string;            // Foundry 14+: initial, final, or system-registered. Omitted on older cores
}

interface ActiveEffectDuration {
  value: number | null;      // The length in `units`; null on Foundry 14 for an effect that only waits for its expiry event
  units: 'seconds' | 'minutes' | 'hours' | 'days' | 'months' | 'years' | 'rounds' | 'turns';
  expiry?: string | null;    // Foundry 14+: the event at which the effect ends once its time has run out; null when none
  expired?: boolean;         // Foundry 14+: whether the core has marked the effect expired
  extraTurns?: number;       // Foundry 13 and older: turns on top of `value` rounds. Omitted when there are none
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-actor-effect", "params": { "actorId": "abc123", "effectId": "eff1" } }

// Response
{ "id": "1", "success": true, "data": { "id": "eff1", "name": "Bless", "img": "icons/magic/holy/prayer-hands-glowing-yellow.webp", "type": "base", "disabled": false, "transfer": false, "description": "", "tint": "#ffffff", "origin": null, "statuses": [], "sort": 0, "changes": [{ "key": "system.bonuses.abilities.save", "type": "add", "value": "1d4", "priority": null }], "duration": { "value": 10, "units": "rounds" }, "system": {}, "actorId": "abc123", "tokenId": null, "sceneId": null } }
```

---

#### get-item-effects

List the active effects of an item. `itemId` alone names a world item; with `actorId`, or `tokenId` (+ `sceneId`) for one token's own actor, it names an item that actor owns. An empty or null addressing id reads as absent.

**Params:**
```typescript
interface ItemEffectAddress {
  itemId: string;
  actorId?: string | null;
  tokenId?: string | null;
  sceneId?: string | null;   // The token's scene; the active scene when omitted
}
type GetItemEffectsParams = ItemEffectAddress;
```

**Result:**
```typescript
interface ItemEffectOwner {      // Where the command acted; the owning actor fields are null for a world item
  itemId: string;
  actorId: string | null;
  tokenId: string | null;
  sceneId: string | null;
}

interface ItemEffectsResult extends ItemEffectOwner {
  itemName: string;
  effects: ActiveEffectDetails[];   // See get-actor-effect
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "get-item-effects", "params": { "itemId": "itm1", "actorId": "abc123" } }

// Response
{ "id": "2", "success": true, "data": { "itemId": "itm1", "actorId": "abc123", "tokenId": null, "sceneId": null, "itemName": "Ring of Protection", "effects": [] } }
```

---

#### create-item-effect

Create an active effect on an item. An omitted attribute keeps the core default. Values are validated strictly: `sort` and `duration.value` must be whole numbers, `tint` a `#rrggbb` / `#rgb` color, change `type`s, `phase`s, `expiry` events and the subtype must be ones the running core and system register (`Unknown effect <what>: <id> (valid: ...)`). Foundry 13 stores only `seconds`, `rounds` and `turns` durations (other units are refused with `Effect durations in <units> require Foundry 14 or newer`); `phase`, `expiry` and `showIcon` are Foundry 14+ only. Script carriers are refused without "Allow Script Macros" (see Changes above).

**Params:**
```typescript
interface CreateItemEffectParams extends ItemEffectAddress, ActiveEffectAttributes {
  name: string;
  type?: string;             // The effect subtype; default "base"
}

interface ActiveEffectAttributes {
  img?: string | null;       // null clears the icon
  disabled?: boolean;
  transfer?: boolean;        // Whether the effect applies to the actor that owns the item; core default true
  description?: string;      // HTML; an empty string clears it
  tint?: string;             // #rrggbb (#rgb is expanded)
  origin?: string | null;    // A document UUID; null clears it. Foundry 14 refuses anything else
  statuses?: string[];       // Replaces the whole set
  sort?: number;             // An integer
  changes?: ActiveEffectChangeInput[];   // Replaces the whole list
  duration?: ActiveEffectDurationInput | null;   // null makes the effect permanent
  showIcon?: 'never' | 'conditional' | 'always'; // Foundry 14+ only
  system?: Record<string, unknown>;      // Type data, merged into the stored one on update
}

interface ActiveEffectChangeInput {
  key: string;
  type: string;              // Checked against the change types the running core and system register
  value: string | number | boolean;      // Stored as a string on Foundry 13
  priority?: number | null;
  phase?: string;            // Foundry 14+ only
}

interface ActiveEffectDurationInput {
  value: number;             // A whole number, at least 1
  units: 'seconds' | 'minutes' | 'hours' | 'days' | 'months' | 'years' | 'rounds' | 'turns';  // Foundry 13 stores only seconds, rounds, turns
  expiry?: string | null;    // Foundry 14+ only: turnStart (default), turnEnd, roundEnd, ...; null for none
}
```

**Result:** `ItemEffectResult` = `ActiveEffectDetails & ItemEffectOwner` (see `get-actor-effect`, `get-item-effects`).

**Example:**
```json
// Command
{ "id": "3", "type": "create-item-effect", "params": { "itemId": "itm1", "actorId": "abc123", "name": "Protected", "transfer": true, "changes": [{ "key": "system.attributes.ac.bonus", "type": "add", "value": 1 }] } }

// Response
{ "id": "3", "success": true, "data": { "id": "eff2", "name": "Protected", "img": null, "type": "base", "disabled": false, "transfer": true, "description": "", "tint": "#ffffff", "origin": null, "statuses": [], "sort": 0, "changes": [{ "key": "system.attributes.ac.bonus", "type": "add", "value": "1", "priority": null }], "duration": null, "system": {}, "itemId": "itm1", "actorId": "abc123", "tokenId": null, "sceneId": null } }
```

---

#### update-item-effect

Partial update of an item's effect: an omitted attribute keeps its value, `changes` and `statuses` replace the whole list, `system` is merged. Same validation and version limits as `create-item-effect`.

**Params:**
```typescript
interface UpdateItemEffectParams extends ItemEffectAddress, ActiveEffectAttributes {
  effectId: string;
  name?: string;
}
```

**Result:** `ItemEffectResult` (see `create-item-effect`). An unknown effect is refused (`Effect not found: <id>`).

**Example:**
```json
// Command
{ "id": "4", "type": "update-item-effect", "params": { "itemId": "itm1", "effectId": "eff2", "duration": { "value": 1, "units": "rounds" } } }

// Response
{ "id": "4", "success": true, "data": { "id": "eff2", "name": "Protected", "duration": { "value": 1, "units": "rounds" }, "itemId": "itm1", "actorId": null, "tokenId": null, "sceneId": null } }
```

---

#### delete-item-effect

Delete an effect of an item.

**Params:**
```typescript
interface DeleteItemEffectParams extends ItemEffectAddress {
  effectId: string;
}
```

**Result:**
```typescript
interface DeleteItemEffectResult extends ItemEffectOwner {
  deleted: true;
  effectId: string;
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "delete-item-effect", "params": { "itemId": "itm1", "effectId": "eff2" } }

// Response
{ "id": "5", "success": true, "data": { "deleted": true, "effectId": "eff2", "itemId": "itm1", "actorId": null, "tokenId": null, "sceneId": null } }
```

---

---

### Compendium Access

#### get-compendiums

Get a list of all available compendium packs.

**Params:**
```typescript
// No parameters required
interface GetCompendiumsParams {}
```

**Result:**
```typescript
type GetCompendiumsResult = CompendiumMetadata[];

interface CompendiumMetadata {
  id: string;              // e.g., "dnd5e.monsters"
  label: string;           // e.g., "Monsters (SRD)"
  type: string;            // "Actor", "Item", "JournalEntry", "Scene", etc.
  system: string;          // e.g., "dnd5e"
  packageName: string;     // e.g., "dnd5e"
  documentCount: number;   // Number of entries
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-compendiums", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    { "id": "dnd5e.monsters", "label": "Monsters (SRD)", "type": "Actor", "system": "dnd5e", "packageName": "dnd5e", "documentCount": 325 },
    { "id": "dnd5e.items", "label": "Items (SRD)", "type": "Item", "system": "dnd5e", "packageName": "dnd5e", "documentCount": 680 },
    { "id": "dnd5e.spells", "label": "Spells (SRD)", "type": "Item", "system": "dnd5e", "packageName": "dnd5e", "documentCount": 319 }
  ]
}
```

---

#### get-compendium

Get contents of a compendium pack, including documents with their data. Optional `types` / `ids` select a subset **server-side** (Foundry `type__in` / `_id__in` database queries on v13+; on v11/v12 the module transparently falls back to a full load with client-side filtering — the result is identical). Batch-fetching several known documents is one `get-compendium` call with `ids` instead of N `get-compendium-document` calls.

**Params:**
```typescript
interface GetCompendiumParams {
  packId: string;          // Compendium ID, e.g., "dnd5e.monsters"
  types?: string[];        // Only documents of these sub-types, e.g. ["spell"] (empty array matches nothing)
  ids?: string[];          // Only documents with these _ids (empty array matches nothing)
}
```

`documentCount` in the result reflects the returned (filtered) set. Omitting both params keeps the classic full-pack behavior.

**Result:**
```typescript
interface CompendiumData {
  id: string;
  label: string;
  type: string;
  system: string;
  documentCount: number;
  documents: CompendiumDocument[];
}

interface CompendiumDocument {
  id: string;
  uuid: string;
  name: string;
  type: string;
  img: string;
  system?: Record<string, unknown>;
  items?: ItemData[];          // For Actor documents
  pages?: JournalPageData[];   // For JournalEntry documents
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-compendium", "params": { "packId": "dnd5e.monsters" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "dnd5e.monsters",
    "label": "Monsters (SRD)",
    "type": "Actor",
    "system": "dnd5e",
    "documentCount": 325,
    "documents": [
      {
        "id": "goblin-001",
        "uuid": "Compendium.dnd5e.monsters.goblin-001",
        "name": "Goblin",
        "type": "npc",
        "img": "tokens/goblin.png",
        "system": { "attributes": { "hp": { "value": 7, "max": 7 } } }
      }
    ]
  }
}
```

---

#### get-compendium-index

Get the lightweight index of a pack — id/name/img/type per entry — without loading documents. Optional dot-path `fields` are re-indexed server-side and returned per entry (e.g. `system.level`, `system.details.cr`).

**Params:**
```typescript
interface GetCompendiumIndexParams {
  packId: string;
  fields?: string[];       // Extra index fields as dot-paths
}
```

**Result:**
```typescript
interface GetCompendiumIndexResult {
  packId: string;
  packType: string;        // Pack document type, e.g. "Actor"
  packLabel: string;
  total: number;
  entries: CompendiumIndexEntry[];
}

interface CompendiumIndexEntry {
  id: string;
  name: string;
  img: string | null;
  type: string | null;                // Document sub-type, e.g. "npc", "spell"
  fields?: Record<string, unknown>;   // Present when `fields` was requested
}
```

---

#### search-compendium

Foundry's native index search within **one** pack: full-text `query` over searchable fields plus structured field filters with operators. Wire operator names are translated to Foundry's internal values by the module.

**Params:**
```typescript
interface SearchCompendiumParams {
  packId: string;
  query?: string;              // Full-text query
  filters?: CompendiumFilter[];
  exclude?: string[];          // Document _ids to exclude
  fields?: string[];           // Dot-paths to index before filtering and return per entry
  limit?: number;              // Default 50, max 500
  offset?: number;             // Default 0
}

interface CompendiumFilter {
  field: string;               // Dot-path, e.g. "system.level"
  operator?: 'EQUALS' | 'CONTAINS' | 'STARTS_WITH' | 'ENDS_WITH' | 'LESS_THAN'
    | 'LESS_THAN_EQUAL' | 'GREATER_THAN' | 'GREATER_THAN_EQUAL' | 'BETWEEN' | 'IS_EMPTY';
  value?: unknown;             // BETWEEN expects [min, max]
  negate?: boolean;            // Default false
}
```

Note: `CONTAINS` follows Foundry semantics — membership of the document value in an **array** `value`, not substring matching.

**Result:**
```typescript
interface SearchCompendiumResult {
  packId: string;
  results: CompendiumIndexEntry[];
  total: number;
  hasMore: boolean;
}
```

---

#### get-compendium-document

Get a single document from a pack by id, with its full raw data (`toObject()`), without loading the whole pack.

**Params:**
```typescript
interface GetCompendiumDocumentParams {
  packId: string;
  documentId: string;
}
```

**Result:**
```typescript
interface CompendiumDocumentResult {
  id: string;
  uuid: string;
  name: string;
  type: string;                    // Document sub-type ("" when absent)
  img: string | null;
  documentType: string;            // Pack document type, e.g. "Item"
  data: Record<string, unknown>;   // Full document source
}
```

---

#### import-from-compendium

Import a document from a pack into the world. Works for any pack type except `Adventure` (use `import-adventure`, since 8.19.0). Optional `name` / `folder` overrides. Since 8.19.0 a script macro is refused while **Allow Script Macros** is off.

**Params:**
```typescript
interface ImportFromCompendiumParams {
  packId: string;
  documentId: string;
  name?: string;           // Override the imported document's name
  folder?: string;         // World folder id
}
```

**Result:**
```typescript
interface ImportFromCompendiumResult {
  imported: true;
  worldId: string;         // Id of the created world document
  uuid: string;
  name: string;
  documentType: string;
}
```

---

#### search-compendiums

Search the index of **every** compendium pack by document name (case-insensitive substring). Reads only pack indexes — never full documents — and returns lightweight matches, so it stays fast across large packs. Use this to find a document by name across all packs (e.g. "goblin"); use `get-compendium` / `get-compendium-index` when you already know the pack.

**Params:**
```typescript
interface SearchCompendiumsParams {
  query: string;           // Name substring, case-insensitive (required)
  type?: string;           // Filter by pack document type: "Actor" | "Item" | "JournalEntry" | "RollTable" | "Scene" | "ActiveEffect"
  system?: string;         // Filter by system, e.g. "dnd5e"
  limit?: number;          // Max matches, default 100, capped at 500
}
```

**Result:**
```typescript
type SearchCompendiumsResult = CompendiumSearchMatch[];

interface CompendiumSearchMatch {
  packId: string;          // pack collection, e.g. "dnd5e.monsters"
  packLabel: string;       // pack label
  packType: string;        // pack document type, e.g. "Actor"
  system: string;          // pack system, "" if none
  id: string;              // document _id within the pack
  name: string;
  documentType?: string;   // index sub-type if present, e.g. "npc", "weapon", "spell"
}
```

An empty result is `[]`, never an error.

**Example:**
```json
// Command
{ "id": "1", "type": "search-compendiums", "params": { "query": "goblin", "type": "Actor" } }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    { "packId": "dnd5e.monsters", "packLabel": "Monsters (SRD)", "packType": "Actor", "system": "dnd5e", "id": "goblin-001", "name": "Goblin", "documentType": "npc" },
    { "packId": "dnd5e.monsters", "packLabel": "Monsters (SRD)", "packType": "Actor", "system": "dnd5e", "id": "hobgoblin-001", "name": "Hobgoblin", "documentType": "npc" }
  ]
}
```

---

#### search-compendium-pages

Full-text search **inside** JournalEntry compendium packs — rules text and spell lists live in journal *pages*, which name-based index search cannot see. Matches the query against page names and (unless `searchContent: false`) page HTML content; content matches return a plain-text `snippet` (±100 chars around the first hit). Packs are scanned lazily — the search stops loading further packs once `limit` is reached.

**Params:**
```typescript
interface SearchCompendiumPagesParams {
  query: string;           // Substring, case-insensitive; blank → []
  packIds?: string[];      // Explicit JournalEntry packs (unknown/non-journal pack → error); omitted → all journal packs
  pageTypes?: string[];    // Page sub-types, e.g. ["rule", "spells"] (empty array matches nothing)
  searchContent?: boolean; // Default true; false = names only (cheaper)
  limit?: number;          // Default 25, capped at 200
}
```

**Result:**
```typescript
type SearchCompendiumPagesResult = CompendiumPageMatch[];

interface CompendiumPageMatch {
  packId: string;
  packLabel: string;
  journalId: string;
  journalName: string;
  pageId: string;
  pageName: string;
  pageType: string;               // e.g. "rule", "spells", "class", "text"
  uuid: string;                   // Page uuid — feed it to resolve-uuid for the full text
  matchedIn: 'name' | 'content';
  snippet: string | null;         // Context around the content match; null for name matches
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "search-compendium-pages", "params": { "query": "grappled", "pageTypes": ["rule"] } }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    {
      "packId": "dnd5e.rules", "packLabel": "Rules (SRD)",
      "journalId": "j1", "journalName": "Appendix A: Conditions",
      "pageId": "p2", "pageName": "Grappled", "pageType": "rule",
      "uuid": "Compendium.dnd5e.rules.JournalEntry.j1.JournalEntryPage.p2",
      "matchedIn": "name", "snippet": null
    }
  ]
}
```

---

#### resolve-uuid

Resolve any **absolute** Foundry UUID to its document: world documents (`Actor.x`), compendium documents (`Compendium.scope.pack.Item.x`), and embedded documents (`Actor.x.Item.y`, journal pages). This makes reference graphs walkable — class → ItemGrant advancement → features → effects, spell lists → spells — one call per hop.

**Params:**
```typescript
interface ResolveUuidParams {
  uuid: string;
}
```

**Result:**
```typescript
interface ResolveUuidResult {
  uuid: string;                    // Normalized uuid
  documentName: string;            // Primary type, e.g. "Item", "Actor", "JournalEntryPage"
  id: string;
  name: string | null;
  type: string | null;             // Sub-type, e.g. "spell"; null when the document has none
  img: string | null;
  pack: string | null;             // Pack collection for compendium documents, null for world
  parentUuid: string | null;       // Parent uuid for embedded documents
  data: Record<string, unknown>;   // Full document source (toObject())
}
```

An unresolvable or malformed UUID returns `Document not found for UUID: <uuid>` as the error.

---

#### Changes to existing commands (8.19.0)

**`import-from-compendium`** now refuses to import a script macro (a `Macro` document of type `script`) unless **Allow Script Macros** is on in the module settings. The error is `Script macros are disabled. Enable "Allow Script Macros" in module settings to manage script-type macros via API.` Chat macros and every other document type import as before. Adventure packs are still refused here (`Adventure import not supported via this command — use Foundry UI for Adventures`); use `import-adventure` instead (8.19.0).

#### Writing into packs, bulk imports and adventures (8.19.0)

**Locked-pack rule.** A locked pack refuses every write: `export-to-compendium`, `export-folder-to-compendium`, `update-compendium-document`, `delete-compendium-document` and `delete-compendium` all fail with `Compendium pack is locked: <packId>; unlock it with configure-compendium first`. The module never unlocks a pack implicitly. Module and system packs are locked unless configured otherwise; `configure-compendium` with `locked: false` unlocks one. Only world packs (`world.*`) can be deleted (`Only world compendium packs can be deleted; <packId> belongs to the <type> <name>`). Reads, `duplicate-compendium` and the imports from a pack work on locked packs.

**Script carriers.** `update-compendium-document` applies the same opt-in as the world commands: without **Allow Script Macros** it refuses a write that turns a macro into a script macro, touches a script macro, or introduces data that automation modules (DAE, Midi-QOL, Item Macro) run as code (`Script macros are disabled: <path> makes <module> run <what>. Enable "Allow Script Macros" in module settings to write it via API.`). A carrier the document already holds with the same value stays editable.

**Shared shapes:**
```typescript
type CompendiumPackDocumentType =
  | 'ActiveEffect' | 'Actor' | 'Adventure' | 'Cards' | 'Item'
  | 'JournalEntry' | 'Macro' | 'Playlist' | 'RollTable' | 'Scene';   // ActiveEffect only on Foundry 14+

type CompendiumOwnershipLevel = 'inherit' | 'none' | 'limited' | 'observer' | 'owner';  // inherit: the level of the role below (for player: none)

// What each user role may do with a pack. Gamemasters always own every pack.
interface CompendiumOwnership {
  player: CompendiumOwnershipLevel;
  trusted: CompendiumOwnershipLevel;
  assistant: CompendiumOwnershipLevel;
}

interface CompendiumFolderNode {
  id: string;
  name: string;
  parentId: string | null;            // The enclosing pack folder; null at the pack root
}

interface CompendiumPackInfo {
  id: string;                         // "<package>.<name>", e.g. "world.monsters"
  label: string;
  documentType: string;
  system: string;
  packageType: string;                // "world", "system" or "module"; only world packs can be deleted
  packageName: string;
  locked: boolean;                    // A locked pack refuses every write
  ownership: CompendiumOwnership;
  folderId: string | null;            // The world folder (type Compendium) the pack is shown in; null at the sidebar root
  documentCount: number;
  folders: CompendiumFolderNode[];
}

interface CompendiumDocumentRef {
  id: string;
  uuid: string;
  name: string;
  type: string | null;                // The document's subtype; null for document types without one
  img: string | null;
  folderId: string | null;            // The pack folder; null at the pack root
}

interface CompendiumImportedDocument {
  id: string;
  name: string;
}

interface CompendiumWorldFolder {
  id: string;
  name: string;
}
```

---

#### get-compendium-info

Read one pack's settings: lock state, ownership, sidebar folder, document count and its pack folders.

**Params:** `{ packId: string }`

**Result:** `CompendiumPackInfo`

**Example:**
```json
// Command
{ "id": "1", "type": "get-compendium-info", "params": { "packId": "world.monsters" } }

// Response
{ "id": "1", "success": true, "data": { "id": "world.monsters", "label": "Monsters", "documentType": "Actor", "system": "dnd5e", "packageType": "world", "packageName": "world", "locked": false, "ownership": { "player": "none", "trusted": "none", "assistant": "owner" }, "folderId": null, "documentCount": 12, "folders": [] } }
```

---

#### create-compendium

Create an empty world pack. The pack id is derived from the label (`world.<slug>`); a label whose slug is taken is refused (`Compendium pack already exists: <packId>`).

**Params:**
```typescript
interface CreateCompendiumParams {
  label: string;
  documentType: CompendiumPackDocumentType;
  folderId?: string | null;           // A world folder of type Compendium; absent, null or '' = the sidebar root
}
```

**Result:** `CompendiumPackInfo`

**Example:**
```json
// Command
{ "id": "2", "type": "create-compendium", "params": { "label": "Session Notes", "documentType": "JournalEntry" } }

// Response
{ "id": "2", "success": true, "data": { "id": "world.session-notes", "label": "Session Notes", "documentType": "JournalEntry", "system": "dnd5e", "packageType": "world", "packageName": "world", "locked": false, "ownership": { "player": "none", "trusted": "none", "assistant": "owner" }, "folderId": null, "documentCount": 0, "folders": [] } }
```

---

#### duplicate-compendium

Copy any pack, a locked module or system pack included, into a new unlocked world pack.

**Params:**
```typescript
interface DuplicateCompendiumParams {
  packId: string;
  label?: string;                     // Default "Copy of <label>"
  folderId?: string | null;           // A world folder of type Compendium; absent, null or '' = the sidebar root
}
```

**Result:** `CompendiumPackInfo` (the copy)

**Example:**
```json
// Command
{ "id": "3", "type": "duplicate-compendium", "params": { "packId": "dnd5e.monsters", "label": "My Monsters" } }
```

---

#### configure-compendium

Change a pack's lock, ownership or sidebar folder. Only the given keys change.

**Params:**
```typescript
interface ConfigureCompendiumParams {
  packId: string;
  locked?: boolean;                   // Unlocking a module or system pack makes it writable, but a package update replaces its content
  ownership?: Partial<CompendiumOwnership> | null;  // Changes only the given roles; null resets the pack to the ownership its package declares
  folderId?: string | null;           // A world folder of type Compendium; null moves the pack to the sidebar root
}
```

**Result:** `CompendiumPackInfo`

**Example:**
```json
// Command
{ "id": "4", "type": "configure-compendium", "params": { "packId": "world.monsters", "locked": true, "ownership": { "player": "observer" } } }
```

---

#### delete-compendium

Delete a world pack and everything in it. The pack must be a world pack (`world.*`) and unlocked.

**Params:** `{ packId: string }`

**Result:**
```typescript
interface DeleteCompendiumResult {
  deleted: true;
  packId: string;
  label: string;
  documentCount: number;              // Documents the pack held
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "delete-compendium", "params": { "packId": "world.session-notes" } }

// Response
{ "id": "5", "success": true, "data": { "deleted": true, "packId": "world.session-notes", "label": "Session Notes", "documentCount": 0 } }
```

---

#### export-to-compendium

Copy one world document into an unlocked pack of the same document type. The copy is always a new pack document. `Adventure` and `ActiveEffect` packs are refused.

**Params:**
```typescript
interface ExportToCompendiumParams {
  packId: string;
  documentId: string;                 // The world document of the pack's type
  name?: string;                      // Name of the copy; default the source name
  folderId?: string | null;           // A folder of the pack; absent, null or '' = the pack root
}
```

**Result:**
```typescript
interface ExportToCompendiumResult {
  packId: string;
  sourceId: string;
  document: CompendiumDocumentRef;
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "export-to-compendium", "params": { "packId": "world.monsters", "documentId": "act123" } }

// Response
{ "id": "6", "success": true, "data": { "packId": "world.monsters", "sourceId": "act123", "document": { "id": "pk1", "uuid": "Compendium.world.monsters.Actor.pk1", "name": "Goblin", "type": "npc", "img": "icons/goblin.webp", "folderId": null } } }
```

---

#### export-folder-to-compendium

Copy every document of a world folder, and of its subfolders, into an unlocked pack whose type matches the folder's type.

**Params:**
```typescript
interface ExportFolderToCompendiumParams {
  packId: string;
  folderId: string;                   // A world folder
  packFolderId?: string | null;       // A folder of the pack to export into; absent, null or '' = the pack root
  keepFolders?: boolean;              // Recreate the subfolders inside the pack. Default false: every document lands in the target folder
  updateByName?: boolean;             // Overwrite pack documents of the same name instead of adding copies. Default false
  keepId?: boolean;                   // Keep the world ids, overwriting pack documents with the same id. Default false
}
```

**Result:**
```typescript
interface ExportFolderToCompendiumResult {
  packId: string;
  folderId: string;
  exportedCount: number;
  createdCount: number;               // New pack documents
  updatedCount: number;               // Pack documents overwritten (updateByName / keepId)
  documentCount: number;              // Documents in the pack afterwards
}
```

**Example:**
```json
// Command
{ "id": "7", "type": "export-folder-to-compendium", "params": { "packId": "world.monsters", "folderId": "fld123", "keepFolders": true } }

// Response
{ "id": "7", "success": true, "data": { "packId": "world.monsters", "folderId": "fld123", "exportedCount": 8, "createdCount": 8, "updatedCount": 0, "documentCount": 20 } }
```

---

#### update-compendium-document

Rename, move or edit a document inside an unlocked pack. See "Script carriers" above for what is refused without **Allow Script Macros**.

**Params:**
```typescript
interface UpdateCompendiumDocumentParams {
  packId: string;
  documentId: string;
  name?: string;
  folderId?: string | null;           // A folder of the pack; null moves the document to the pack root
  // Any other changes in the document's own source shape, as the core's Document#update takes them
  // (nested objects or dot-notation keys); validated by the core data model. `_id` cannot be changed;
  // `name` and `folderId` win over `name` / `folder` given here.
  changes?: Record<string, unknown>;
}
```

**Result:**
```typescript
interface UpdateCompendiumDocumentResult {
  packId: string;
  document: CompendiumDocumentRef;
}
```

**Example:**
```json
// Command
{ "id": "8", "type": "update-compendium-document", "params": { "packId": "world.monsters", "documentId": "pk1", "changes": { "system.attributes.hp.max": 12 } } }
```

---

#### delete-compendium-document

Remove one document from an unlocked pack.

**Params:** `{ packId: string, documentId: string }`

**Result:**
```typescript
interface DeleteCompendiumDocumentResult {
  deleted: true;
  packId: string;
  documentId: string;
  name: string;
}
```

**Example:**
```json
// Command
{ "id": "9", "type": "delete-compendium-document", "params": { "packId": "world.monsters", "documentId": "pk1" } }

// Response
{ "id": "9", "success": true, "data": { "deleted": true, "packId": "world.monsters", "documentId": "pk1", "name": "Goblin" } }
```

---

#### import-compendium

Import a whole pack of a world document type into the world. Adventure packs go through `import-adventure`. A large pack can outlast the server's command timeout; the import still finishes inside Foundry.

Without **Allow Script Macros**, a `Macro` pack imports without its script macros and the result lists them in `skippedScriptMacros` (present, possibly empty, for a Macro pack imported without the opt-in; absent otherwise).

**Params:**
```typescript
interface ImportCompendiumParams {
  packId: string;
  folderId?: string | null;           // An existing world folder of the pack's type to import into
  folderName?: string;                // Name of the new top-level folder when folderId is absent; default the pack label
  keepId?: boolean;                   // Keep the pack's document ids so references between documents keep working. Refused when one of them already exists in the world (`N document(s) of <packId> already exist in the world with the same id; import without keepId or delete them first`). Default false
}
```

**Result:**
```typescript
interface ImportCompendiumResult {
  packId: string;
  folder: CompendiumWorldFolder | null; // The world folder that holds the import (created unless folderId was given)
  importedCount: number;
  documents: CompendiumImportedDocument[];
  skippedScriptMacros?: CompendiumImportedDocument[];  // Script macros left in the pack because Allow Script Macros is off
}
```

**Example:**
```json
// Command
{ "id": "10", "type": "import-compendium", "params": { "packId": "world.monsters", "folderName": "Imported Monsters" } }

// Response
{ "id": "10", "success": true, "data": { "packId": "world.monsters", "folder": { "id": "fld456", "name": "Imported Monsters" }, "importedCount": 1, "documents": [{ "id": "act456", "name": "Goblin" }] } }
```

---

#### import-compendium-folder

Import one pack folder with its subfolders and their documents. The world folders mirror the pack folders and keep their ids; folders that already exist are reused.

**Params:**
```typescript
interface ImportCompendiumFolderParams {
  packId: string;
  packFolderId: string;               // The pack folder to import
  folderId?: string | null;           // An existing world folder of the pack's type to put it in; absent, null or '' = the directory root
  keepId?: boolean;                   // As in import-compendium. Default false
}
```

**Result:**
```typescript
interface ImportCompendiumFolderResult {
  packId: string;
  packFolderId: string;
  folder: CompendiumWorldFolder;      // The world folder that mirrors the pack folder
  createdFolderCount: number;         // Folders created; existing ones with the same id are reused
  importedCount: number;
  documents: CompendiumImportedDocument[];
  skippedScriptMacros?: CompendiumImportedDocument[];  // As in import-compendium, for a folder of a Macro pack
}
```

**Example:**
```json
// Command
{ "id": "11", "type": "import-compendium-folder", "params": { "packId": "world.monsters", "packFolderId": "pf1" } }

// Response
{ "id": "11", "success": true, "data": { "packId": "world.monsters", "packFolderId": "pf1", "folder": { "id": "pf1", "name": "Undead" }, "createdFolderCount": 1, "importedCount": 3, "documents": [{ "id": "act1", "name": "Zombie" }] } }
```

---

#### get-adventure

Preview an Adventure document: its description and, per document type, what an import would create or overwrite. Reads only.

**Params:** `{ packId: string, adventureId: string }` (`packId` must be a pack of type Adventure)

**Result:**
```typescript
interface GetAdventureResult {
  packId: string;
  adventureId: string;
  uuid: string;
  name: string;
  img: string | null;
  caption: string;                    // HTML
  description: string;                // HTML
  imported: boolean;                  // The world recorded an import of this adventure before
  contents: AdventureContentGroup[];  // Only the types the adventure contains
  totalCount: number;
  existingCount: number;              // Documents an import would overwrite
}

interface AdventureContentGroup {
  documentType: string;               // "Actor" | "Combat" | "Item" | "JournalEntry" | "Scene" | "RollTable" | "Macro" | "Cards" | "Playlist" | "Folder"
  count: number;
  existingCount: number;
  documents: AdventureContentEntry[];
}

interface AdventureContentEntry {
  id: string;
  name: string;
  existsInWorld: boolean;             // A world document with this id exists and an import would overwrite it
}
```

**Example:**
```json
// Command
{ "id": "12", "type": "get-adventure", "params": { "packId": "world.adventures", "adventureId": "adv123" } }

// Response (description shortened)
{ "id": "12", "success": true, "data": { "packId": "world.adventures", "adventureId": "adv123", "uuid": "Compendium.world.adventures.Adventure.adv123", "name": "The Lost Mine", "img": null, "caption": "", "description": "<p>...</p>", "imported": false, "contents": [{ "documentType": "Scene", "count": 2, "existingCount": 0, "documents": [{ "id": "scn1", "name": "Cave", "existsInWorld": false }] }], "totalCount": 2, "existingCount": 0 } }
```

---

#### import-adventure

Import an Adventure the way the core's "Import Adventure" does. The import keeps the adventure's ids, so a world document with the same id is replaced entirely. Without `overwrite: true` such an import is refused before anything is written (`Importing adventure <name> would overwrite N existing world document(s) (<summary>); pass overwrite: true to replace them`); `get-adventure` shows beforehand what would be overwritten. A `preImportAdventure` hook that cancels the import is reported as an error.

Without **Allow Script Macros**, the adventure's script macros are left out and listed in `skippedScriptMacros` (present, possibly empty, when the import brought Macro documents without the opt-in; absent otherwise). Skipped macros are not counted as overwrites.

**Params:**
```typescript
interface ImportAdventureParams {
  packId: string;
  adventureId: string;
  documentTypes?: ('Actor' | 'Combat' | 'Item' | 'JournalEntry' | 'Scene' | 'RollTable' | 'Macro' | 'Cards' | 'Playlist')[];  // Import only these types (their folders come along); absent = everything. At least one when given; Folder is not selectable
  overwrite?: boolean;                // Allow replacing world documents with the same id. Default false
}
```

**Result:**
```typescript
interface ImportAdventureResult {
  packId: string;
  adventureId: string;
  name: string;
  createdCount: number;
  updatedCount: number;
  created: AdventureImportGroup[];
  updated: AdventureImportGroup[];    // World documents the import replaced
  skippedScriptMacros?: CompendiumImportedDocument[];
}

interface AdventureImportGroup {
  documentType: string;
  count: number;
  documents: CompendiumImportedDocument[];
}
```

**Example:**
```json
// Command
{ "id": "13", "type": "import-adventure", "params": { "packId": "world.adventures", "adventureId": "adv123", "documentTypes": ["Scene", "Actor"] } }

// Response
{ "id": "13", "success": true, "data": { "packId": "world.adventures", "adventureId": "adv123", "name": "The Lost Mine", "createdCount": 2, "updatedCount": 0, "created": [{ "documentType": "Scene", "count": 2, "documents": [{ "id": "scn1", "name": "Cave" }] }], "updated": [] } }
```

---

---

### Roll Tables

#### list-roll-tables

Get a summary list of all roll tables in the world.

**Params:**
```typescript
// No parameters required
interface ListRollTablesParams {}
```

**Result:**
```typescript
type ListRollTablesResult = RollTableSummary[];

interface RollTableSummary {
  id: string;
  name: string;
  img: string;
  description: string;
  formula: string;           // e.g., "1d20", "1d100"
  replacement: boolean;      // Draw with replacement
  totalResults: number;      // Total number of entries
  drawnResults: number;      // Number already drawn (when replacement: false)
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "list-roll-tables", "params": {} }

// Response
{
  "id": "1",
  "success": true,
  "data": [
    {
      "id": "table-1",
      "name": "Random Encounters",
      "img": "icons/svg/d20.svg",
      "description": "Forest encounter table",
      "formula": "1d20",
      "replacement": true,
      "totalResults": 20,
      "drawnResults": 0
    }
  ]
}
```

---

#### get-roll-table

Get full details of a roll table including all result entries.

**Params:**
```typescript
interface GetRollTableParams {
  tableId: string;
}
```

**Result:**
```typescript
interface RollTableResult {
  id: string;
  name: string;
  img: string;
  description: string;
  formula: string;
  replacement: boolean;
  displayRoll: boolean;      // Show roll in chat
  results: TableResultData[];
}

interface TableResultData {
  id: string;
  type: number;              // 0 = text, 1 = document, 2 = compendium
  text: string;
  img: string;
  range: [number, number];   // [min, max] roll range
  weight: number;
  drawn: boolean;            // Already drawn (for no-replacement tables)
  documentCollection: string | null;  // For document/compendium references
  documentId: string | null;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-roll-table", "params": { "tableId": "table-1" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "id": "table-1",
    "name": "Random Encounters",
    "img": "icons/svg/d20.svg",
    "description": "Forest encounter table",
    "formula": "1d20",
    "replacement": true,
    "displayRoll": true,
    "results": [
      { "id": "res-1", "type": 0, "text": "2d4 Wolves", "img": "", "range": [1, 5], "weight": 1, "drawn": false, "documentCollection": null, "documentId": null },
      { "id": "res-2", "type": 0, "text": "1 Owlbear", "img": "", "range": [6, 10], "weight": 1, "drawn": false, "documentCollection": null, "documentId": null }
    ]
  }
}
```

---

#### roll-on-table

Roll on a table and get the result. Optionally displays the roll in Foundry chat.

**Params:**
```typescript
interface RollOnTableParams {
  tableId: string;
  displayChat?: boolean;     // Show in chat (default: true)
}
```

**Result:**
```typescript
interface RollOnTableResult {
  tableId: string;
  tableName: string;
  roll: {
    formula: string;
    total: number;
  };
  results: TableResultData[];  // Matched result entries
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "roll-on-table", "params": { "tableId": "table-1" } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "tableId": "table-1",
    "tableName": "Random Encounters",
    "roll": { "formula": "1d20", "total": 7 },
    "results": [
      { "id": "res-2", "type": 0, "text": "1 Owlbear", "img": "", "range": [6, 10], "weight": 1, "drawn": false, "documentCollection": null, "documentId": null }
    ]
  }
}
```

---

#### reset-table

Reset a roll table, marking all results as not drawn. Useful for tables with `replacement: false`.

**Params:**
```typescript
interface ResetTableParams {
  tableId: string;
}
```

**Result:**
```typescript
interface ResetTableResult {
  tableId: string;
  tableName: string;
  resetCount: number;        // Number of results reset
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "reset-table", "params": { "tableId": "table-1" } }

// Response
{ "id": "1", "success": true, "data": { "tableId": "table-1", "tableName": "Random Encounters", "resetCount": 20 } }
```

---

#### create-roll-table

Create a new roll table with optional pre-defined results.

**Params:**
```typescript
interface CreateRollTableParams {
  name: string;
  formula?: string;          // Default: "1d20"
  replacement?: boolean;     // Default: true
  displayRoll?: boolean;     // Default: true
  description?: string;
  img?: string;
  folder?: string;           // Folder ID
  results?: CreateTableResultData[];
}

interface CreateTableResultData {
  text: string;
  range: [number, number];   // [min, max]
  weight?: number;           // Default: 1
  type?: number;             // 0 = text (default), 1 = document, 2 = compendium
  documentCollection?: string;
  documentId?: string;
  img?: string;
}
```

**Result:** `RollTableResult`

**Example:**
```json
// Command
{
  "id": "1",
  "type": "create-roll-table",
  "params": {
    "name": "Treasure Hoard",
    "formula": "1d6",
    "description": "Loot from dragon's hoard",
    "results": [
      { "text": "100 gold pieces", "range": [1, 2] },
      { "text": "Potion of Healing", "range": [3, 4] },
      { "text": "Magic Sword +1", "range": [5, 5] },
      { "text": "Diamond worth 500gp", "range": [6, 6] }
    ]
  }
}
```

---

#### update-roll-table

Update roll table properties (does not modify individual results).

**Params:**
```typescript
interface UpdateRollTableParams {
  tableId: string;
  name?: string;
  formula?: string;
  replacement?: boolean;
  displayRoll?: boolean;
  description?: string;
  img?: string;
}
```

**Result:** `RollTableResult`

**Example:**
```json
// Command
{ "id": "1", "type": "update-roll-table", "params": { "tableId": "table-1", "name": "Updated Encounters", "formula": "1d100" } }
```

---

#### delete-roll-table

Delete a roll table from the world.

**Params:**
```typescript
interface DeleteRollTableParams {
  tableId: string;
}
```

**Result:** `DeleteResult`

**Example:**
```json
{ "id": "1", "type": "delete-roll-table", "params": { "tableId": "table-1" } }
{ "id": "1", "success": true, "data": { "deleted": true } }
```

---

#### Changes to existing commands (8.19.0)

**roll-on-table** gains optional params (validated strictly):

```typescript
interface RollOnTableParams {
  tableId: string;
  displayChat?: boolean;
  count?: number;               // How many rows to draw, 1-100; default 1. Several draws stop early when the table runs out
  visibility?: 'public' | 'gm' | 'blind' | 'self';  // Who sees the chat card; the GM's own roll mode when omitted. Matters only with displayChat
  recursive?: boolean;          // Draw from the inner tables a result points to; default true
  formula?: string;             // A formula rolled instead of the table's own ("1d20+5"): at most 200 characters and 100 dice, no @ references
}
```

An out-of-range `count` is refused (`count must be a whole number from 1 to 100, got N`), a bad `formula` with `Invalid roll formula: <reason>`. The result gains:

```typescript
interface RollOnTableResult {
  // ...existing fields
  roll: { formula: string; total: number };  // The core's roll; for several draws a pool of them whose total is their sum
  rolls: TableRollSummary[];                 // Every roll made, one per draw, in order
}

interface TableRollSummary { formula: string; total: number }
```

**update-roll-table** gains:

```typescript
interface UpdateRollTableParams {
  // ...existing params
  folderId?: string | null;   // A RollTable folder; null moves the table to the root. (A `folder` key is ignored here, as it always was)
}
```

A folder that does not exist is refused (`Folder not found: <id>`), one that holds other documents with `Folder <id> holds <type> documents, not roll tables`.

**RollTableResult** (result of `get-roll-table`, `create-roll-table`, `update-roll-table` and the table commands below) gains `folderId: string | null` (null at the root).

---

#### preview-table-roll

Roll a table without drawing: no chat card, no row marked as drawn. Like every roll of the core, a table without a formula is normalized and saved first. Drawn rows are never landed on.

**Params:**
```typescript
interface PreviewTableRollParams {
  tableId: string;
  formula?: string;      // A formula rolled instead of the table's own: at most 200 characters and 100 dice, no @ references
  recursive?: boolean;   // Roll the inner tables a result points to; default true
}
```

**Result:**
```typescript
interface PreviewTableRollResult {
  tableId: string;
  tableName: string;
  roll: TableRollSummary;
  results: TableResultData[];   // The rows the roll lands on, left undrawn; empty when no row can be reached
}
```

`TableResultData` is the row shape of `get-roll-table` (`id`, `type`, `text`, `img`, `range`, `weight`, `drawn`, `documentCollection`, `documentId`).

**Example:**
```json
// Command
{ "id": "1", "type": "preview-table-roll", "params": { "tableId": "tbl1" } }

// Response
{ "id": "1", "success": true, "data": { "tableId": "tbl1", "tableName": "Random Encounter", "roll": { "formula": "1d6", "total": 4 }, "results": [{ "id": "res4", "type": 0, "text": "Wolves", "img": "icons/svg/d20-black.svg", "range": [4, 4], "weight": 1, "drawn": false, "documentCollection": null, "documentId": null }] } }
```

---

#### normalize-roll-table

Give each row a range as wide as its weight, in row order from 1, and set the formula to `1d<total weight>`. A table without rows is refused (`Roll table <id> has no results to normalize`).

**Params:**
```typescript
interface NormalizeRollTableParams {
  tableId: string;
}
```

**Result:** `RollTableResult` (see `get-roll-table`).

**Example:**
```json
// Command
{ "id": "2", "type": "normalize-roll-table", "params": { "tableId": "tbl1" } }

// Response
{ "id": "2", "success": true, "data": { "id": "tbl1", "name": "Random Encounter", "img": "icons/svg/d20-black.svg", "description": "", "formula": "1d6", "replacement": true, "displayRoll": true, "results": [], "folderId": null } }
```

---

#### create-roll-table-from-folder

Build a roll table from a folder of world documents (`RollTable.fromFolder`): a new table at the root, named after the folder, with one weight-1 document row per document. Only the folder's direct contents become rows.

**Params:**
```typescript
interface CreateRollTableFromFolderParams {
  folderId: string;   // A folder of actors, items, scenes, journal entries, playlists, roll tables, cards or macros
}
```

**Result:** `RollTableResult` (see `get-roll-table`). Refusals: `Folder not found: <id>`, `Folder <id> holds <type> entries, which a roll table cannot point to`, `Folder <id> holds no documents to build a roll table from`.

**Example:**
```json
// Command
{ "id": "3", "type": "create-roll-table-from-folder", "params": { "folderId": "fld1" } }

// Response
{ "id": "3", "success": true, "data": { "id": "tbl2", "name": "Monsters", "img": "icons/svg/d20-black.svg", "description": "", "formula": "1d2", "replacement": true, "displayRoll": true, "results": [], "folderId": null } }
```

---

#### create-table-result

Add a row to a roll table.

**Params:**
```typescript
type TableResultTypeCode = 0 | 1 | 2;   // 0 text, 1 world document, 2 compendium entry

interface CreateTableResultParams {
  tableId: string;
  text: string;                  // The row's text; the label of a document row
  range: [number, number];       // Inclusive span of integer roll totals the row answers to, low first
  weight?: number;               // A positive integer; default 1
  type?: TableResultTypeCode;    // Default 0 (text). A document reference needs 1 or 2
  documentCollection?: string;   // With documentId: the document type of a world document ("Actor"), the pack id of a compendium entry ("dnd5e.items")
  documentId?: string;
  img?: string;
}
```

**Result:**
```typescript
interface TableResultEntryResult {
  tableId: string;
  result: TableResultData;
}
```

An inconsistent reference is refused with a validation error describing it.

**Example:**
```json
// Command
{ "id": "4", "type": "create-table-result", "params": { "tableId": "tbl1", "text": "Bandits", "range": [5, 6] } }

// Response
{ "id": "4", "success": true, "data": { "tableId": "tbl1", "result": { "id": "res5", "type": 0, "text": "Bandits", "img": "icons/svg/d20-black.svg", "range": [5, 6], "weight": 1, "drawn": false, "documentCollection": null, "documentId": null } } }
```

---

#### update-table-result

Partial update of a row: an omitted field is kept.

**Params:**
```typescript
interface UpdateTableResultParams {
  tableId: string;
  resultId: string;
  text?: string;
  range?: [number, number];
  weight?: number;
  type?: TableResultTypeCode;               // Changing a row to 0 (text) drops its document reference
  documentCollection?: string | null;       // Set together with documentId; both null drop the reference
  documentId?: string | null;
  img?: string | null;                      // null clears it
  drawn?: boolean;
}
```

**Result:** `TableResultEntryResult` (see `create-table-result`). An unknown row is refused (`Table result not found in roll table <id>: <resultId>`).

**Example:**
```json
// Command
{ "id": "5", "type": "update-table-result", "params": { "tableId": "tbl1", "resultId": "res5", "drawn": true } }

// Response
{ "id": "5", "success": true, "data": { "tableId": "tbl1", "result": { "id": "res5", "type": 0, "text": "Bandits", "img": "icons/svg/d20-black.svg", "range": [5, 6], "weight": 1, "drawn": true, "documentCollection": null, "documentId": null } } }
```

---

#### delete-table-result

Delete a row of a roll table.

**Params:**
```typescript
interface DeleteTableResultParams {
  tableId: string;
  resultId: string;
}
```

**Result:**
```typescript
interface DeleteTableResultResult {
  deleted: true;
  tableId: string;
  resultId: string;
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "delete-table-result", "params": { "tableId": "tbl1", "resultId": "res5" } }

// Response
{ "id": "6", "success": true, "data": { "deleted": true, "tableId": "tbl1", "resultId": "res5" } }
```

---

---

### Walls & Doors

#### set-door-state

Set the state of a door on a scene wall. The wall must be a door (door type 1 or 2).

**Params:**
```typescript
interface SetDoorStateParams {
  sceneId?: string;          // Defaults to active scene
  wallId: string;            // Wall ID (must be a door)
  state: number;             // 0 = closed, 1 = open, 2 = locked
}
```

**Result:**
```typescript
interface SetDoorStateResult {
  wallId: string;
  door: number;              // Door type (1 = door, 2 = secret door)
  previousState: number;     // State before the change
  newState: number;          // State after the change
}
```

**Example:**
```json
// Command - open a door
{ "id": "1", "type": "set-door-state", "params": { "wallId": "wall-door-1", "state": 1 } }

// Response
{
  "id": "1",
  "success": true,
  "data": {
    "wallId": "wall-door-1",
    "door": 1,
    "previousState": 0,
    "newState": 1
  }
}

// Command - lock a door
{ "id": "2", "type": "set-door-state", "params": { "wallId": "wall-door-1", "state": 2 } }

// Response
{ "id": "2", "success": true, "data": { "wallId": "wall-door-1", "door": 1, "previousState": 1, "newState": 2 } }
```

---

#### get-walls

List the walls of a scene.

**Params:** `{ sceneId?: string }` — defaults to the active scene.

**Result:**
```typescript
interface GetWallsResult {
  sceneId: string;
  walls: WallSummary[];
}

interface WallSummary {
  id: string;
  c: [number, number, number, number];     // x1, y1, x2, y2 in pixels
  door: 'none' | 'door' | 'secret';
  doorState: 'closed' | 'open' | 'locked';
  move: 'none' | 'normal' | 'limited';     // Movement restriction
  sense: 'none' | 'normal' | 'limited';    // Vision restriction
  sound: 'none' | 'normal' | 'limited';
  light: 'none' | 'normal' | 'limited';
  dir: 'both' | 'left' | 'right';          // Side the wall blocks
}
```

---

#### create-wall

**Params:**
```typescript
interface CreateWallParams {
  sceneId?: string;                        // Defaults to the active scene
  c: [number, number, number, number];
  door?: 'none' | 'door' | 'secret';
  doorState?: 'closed' | 'open' | 'locked';
  move?: 'none' | 'normal' | 'limited';
  sense?: 'none' | 'normal' | 'limited';
  sound?: 'none' | 'normal' | 'limited';
  light?: 'none' | 'normal' | 'limited';
  dir?: 'both' | 'left' | 'right';
}
```

**Result:** `WallSummary` (see `get-walls`).

---

#### update-wall

Same fields as `create-wall`, all optional, plus `wallId`.

**Params:** `{ sceneId?: string, wallId: string, c?, door?, doorState?, move?, sense?, sound?, light?, dir? }`

**Result:** `WallSummary`.

---

#### delete-wall

**Params:** `{ sceneId?: string, wallId: string }`

**Result:** `{ deleted: true, wallId: string, sceneId: string }`

---

#### Changes to existing commands (8.19.0)

`create-wall` and `update-wall` accept three new optional groups, and every wall returned by `get-walls`, `create-wall` and `update-wall` carries them. These fields have no legacy callers and are validated strictly (the existing restriction fields stay tolerant): out-of-range values are rejected, not clamped. Each field is omitted from a result on a core that does not store it.

```typescript
type WallProximity = 'proximity' | 'reverse-proximity';

// Params (create-wall, update-wall)
interface WallDetailChanges {
  threshold?: {
    light?: WallSenseThresholdChanges;
    sight?: WallSenseThresholdChanges;
    sound?: WallSenseThresholdChanges;
    attenuation?: boolean;    // Light and sound fade across the threshold instead of stopping at it
  };
  doorSound?: string | null;  // A key of CONFIG.Wall.doorSounds (see get-door-sounds), checked against the running world; null or "" removes the sound. Foundry 11+
  animation?: {               // Partial; null removes the animation. Foundry 13+; refused on older cores
    type?: string;            // A key of CONFIG.Wall.animationTypes (core: ascend, descend, slide, swing, swivel), checked against the running world
    reverse?: boolean;        // Opens the other way
    double?: boolean;         // Two leaves opening from the middle
    duration?: number;        // Milliseconds, integer > 0
    flip?: boolean;           // Mirrors the door image
    strength?: number;        // 0-2 in steps of 0.05
    texture?: string | null;  // Image of the door; null = none
  } | null;
}

interface WallSenseThresholdChanges {
  proximity?: WallProximity | null;  // Sets the sense's restriction too, so it may not be combined with that plain field in one request (light -> light, sight -> sense, sound -> sound); null returns a proximity sense to "normal"
  distance?: number | null;          // > 0; null clears. A proximity sense needs a distance
}

// Added to WallSummary (results)
interface WallDetails {
  threshold?: {                      // Foundry 11+
    light: WallSenseThreshold;
    sight: WallSenseThreshold;
    sound: WallSenseThreshold;
    attenuation: boolean;
  };
  doorSound?: string | null;         // null = no sound. Foundry 11+
  animation?: {                      // How the door opens on the canvas; null = not configured. Foundry 13+
    type: string;
    reverse: boolean;
    double: boolean;
    duration: number;                // Milliseconds
    flip: boolean;
    strength: number;                // 0-2
    texture: string | null;
  } | null;
}

interface WallSenseThreshold {
  proximity: WallProximity | null;   // proximity: the wall does not restrict the sense for a source nearer than distance; reverse-proximity: for a source farther than distance; null: the plain restriction applies. A proximity sense reads "normal" in the plain field
  distance: number | null;           // Distance units; null = none
}
```

Errors: `Unknown door sound: <id>. Known: ...`, `Unknown door animation: <type>. Known: ...`, `threshold.<sense>.proximity and <field> cannot be set together`, `A <sense> proximity needs threshold.<sense>.distance`, `Door animations require Foundry 13 or newer`.

**Example:**
```json
// Command - a door that blocks sight only within 10 units and creaks
{ "id": "1", "type": "update-wall", "params": { "wallId": "wall1", "threshold": { "sight": { "proximity": "proximity", "distance": 10 } }, "doorSound": "woodBasic", "animation": { "type": "swing", "duration": 800 } } }

// Response (abbreviated)
{ "id": "1", "success": true, "data": { "id": "wall1", "door": "door", "sense": "normal", "threshold": { "light": { "proximity": null, "distance": null }, "sight": { "proximity": "proximity", "distance": 10 }, "sound": { "proximity": null, "distance": null }, "attenuation": false }, "doorSound": "woodBasic", "animation": { "type": "swing", "reverse": false, "double": false, "duration": 800, "flip": false, "strength": 1, "texture": null } } }
```

---

#### get-door-sounds

List the door sounds the running world registers in `CONFIG.Wall.doorSounds`, modules included. The `id` is the value for `doorSound` of `create-wall` / `update-wall`.

**Params:** none (`{}`).

**Result:**
```typescript
interface GetDoorSoundsResult {
  sounds: Array<{
    id: string;      // Value for doorSound
    label: string;   // Localized name
  }>;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-door-sounds", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sounds": [{ "id": "woodBasic", "label": "Wood, Basic" }, { "id": "stoneBasic", "label": "Stone, Basic" }] } }
```

---

### Notes

Map notes (journal pins) on a scene. `sceneId` defaults to the active scene everywhere.

#### get-notes

**Params:** `{ sceneId?: string }`

**Result:**
```typescript
interface GetNotesResult {
  sceneId: string;
  notes: NoteSummary[];
}

interface NoteSummary {
  id: string;
  x: number;
  y: number;
  entryId: string | null;   // Linked JournalEntry
  pageId: string | null;    // Linked page inside the entry
  text: string | null;      // Label override
  iconSrc: string;
  iconTint: string | null;
  iconSize: number;
  fontSize: number;
  textAnchor: 'center' | 'bottom' | 'top' | 'left' | 'right';
  textColor: string | null;
  global: boolean;          // Visible to everyone regardless of vision
}
```

---

#### create-note

**Params:**
```typescript
interface CreateNoteParams {
  sceneId?: string;
  x: number;
  y: number;
  entryId?: string;
  pageId?: string;
  text?: string;
  iconSrc?: string;
  iconTint?: string;
  iconSize?: number;
  fontSize?: number;
  textAnchor?: 'center' | 'bottom' | 'top' | 'left' | 'right';
  textColor?: string;
  global?: boolean;
}
```

**Result:** `NoteSummary` (see `get-notes`).

---

#### update-note

Same fields as `create-note`, all optional, plus `noteId`. `entryId`, `pageId`, `text`, `iconTint` and `textColor` accept `null` to clear the value.

**Result:** `NoteSummary`.

---

#### delete-note

**Params:** `{ sceneId?: string, noteId: string }`

**Result:** `{ deleted: true, noteId: string, sceneId: string }`

---

#### Changes to existing commands (8.19.0)

`create-note` and `update-note` accept five new optional fields, and every note returned by `get-notes`, `create-note` and `update-note` carries them (each omitted on a core that does not store it). These fields have no legacy callers and are validated strictly: a fractional `sort` is rejected, not rounded.

```typescript
// Params (create-note, update-note)
interface NoteDetailChanges {
  elevation?: number;          // Distance units
  sort?: number;               // Integer; stacking order among the scene's notes
  fontFamily?: string | null;  // A font family name; null or "" = the core's default font
  locked?: boolean;            // Protected from edits on the canvas. Foundry 14+; refused on older cores
  levels?: string[];           // Replaces the whole set; every id must be a level of the scene; [] = every level. Foundry 14+; refused on older cores
}

// Added to NoteSummary (results)
interface NoteDetails {
  elevation?: number;
  sort?: number;
  fontFamily?: string | null;  // null = the core's default font
  locked?: boolean;            // Foundry 14+
  levels?: string[];           // Ids of the scene levels the note belongs to; empty = every level. Foundry 14+
}
```

`iconTint` and `textColor` given as `#rgb` are expanded to `#rrggbb` (the core would read `#f80` as the number `0xf80`, i.e. `#000f80`); any other value is passed on unchanged.

Errors: `Unknown scene level: <id>` (a `levels` entry that is not a level of the scene), `Note locks and scene levels require Foundry 14 or newer`.

**Example:**
```json
// Command
{ "id": "1", "type": "update-note", "params": { "noteId": "note1", "textColor": "#f80", "sort": 2, "levels": ["lvl1"] } }

// Response (abbreviated)
{ "id": "1", "success": true, "data": { "id": "note1", "textColor": "#ff8800", "sort": 2, "elevation": 0, "fontFamily": null, "locked": false, "levels": ["lvl1"] } }
```

---

### Folders

#### get-folders

**Params:**
```typescript
interface GetFoldersParams {
  type?: 'Actor' | 'Item' | 'Scene' | 'JournalEntry' | 'RollTable' | 'Macro' | 'Cards' | 'Playlist' | 'Compendium';
}
```

**Result:** `FolderSummary[]`
```typescript
interface FolderSummary {
  id: string;
  name: string;
  type: FolderDocumentType;
  color: string | null;
  description: string | null;
  parentId: string | null;
  sort: number;
}
```

---

#### get-folder

**Params:**
```typescript
interface GetFolderParams {
  folderId: string;
  includeSubfolders?: boolean;   // Nest child folders in `subfolders`
  includeContents?: boolean;     // Add `contentIds` of the documents inside
}
```

**Result:**
```typescript
interface FolderTreeEntry extends FolderSummary {
  subfolders: FolderTreeEntry[];
  contentIds?: string[];
}
```

---

#### create-folder

**Params:**
```typescript
interface CreateFolderParams {
  name: string;
  type: FolderDocumentType;
  parentId?: string;
  color?: string;        // e.g. "#ff0000"
  description?: string;
  sort?: number;
}
```

**Result:** `FolderSummary`.

---

#### update-folder

**Params:**
```typescript
interface UpdateFolderParams {
  folderId: string;
  name?: string;
  parentId?: string | null;   // null = move to root
  color?: string;
  description?: string;
  sort?: number;
}
```

**Result:** `FolderSummary`.

---

#### delete-folder

**Params:**
```typescript
interface DeleteFolderParams {
  folderId: string;
  deleteSubfolders?: boolean;  // Omitted → Foundry's default: subfolders are kept and moved up one level
  deleteContents?: boolean;    // Omitted → Foundry's default: documents are kept and moved up one level
}
```

**Result:** `{ deleted: true, folderId: string }`

---

### Macros

Script macros (`type: "script"`) are arbitrary JavaScript with GM rights. Creating, updating or executing one is refused unless **Allow Script Macros** is on in the module settings, with the error `Script macros are disabled. Enable "Allow Script Macros" in module settings to manage script-type macros via API.` Chat macros are always allowed.

#### get-macros

**Params:** `{ type?: 'chat' | 'script' }`

**Result:** `MacroSummary[]`
```typescript
interface MacroSummary {
  id: string;
  uuid: string;
  name: string;
  type: 'chat' | 'script';
  img: string;
  scope: 'global' | 'actors' | 'actor';
  folder: string | null;
  authorId: string | null;
}
```

---

#### get-macro

**Params:** `{ macroId: string }`

**Result:** `MacroDetail` — `MacroSummary` plus `command: string` (the macro body).

---

#### create-macro

**Params:**
```typescript
interface CreateMacroParams {
  name: string;
  type: 'chat' | 'script';
  command: string;
  scope?: 'global' | 'actors' | 'actor';
  img?: string;
  folder?: string;
}
```

**Result:** `MacroDetail`.

---

#### update-macro

Same fields as `create-macro`, all optional, plus `macroId`; `folder: null` moves the macro to the root.

**Result:** `MacroDetail`.

---

#### delete-macro

**Params:** `{ macroId: string }`

**Result:** `{ deleted: true, macroId: string }`

---

#### execute-macro

Run a macro. `actorId` and `tokenId` set the `actor` and `token` the macro sees; the token must be on the active scene. Script macros need **Allow Script Macros** in the module settings.

Since 8.18.0 the call also takes `args` (any JSON object) and answers with the macro's return value.

- **`args`** reaches a script macro as the variable `args` and as `scope.args`. Its keys are *not* spread into the macro's own variables, so the one reserved name cannot collide with `speaker`, `actor`, `token`, `character` or `scope`. Without `args` the macro sees exactly the scope earlier versions sent. A chat macro accepts `args` and ignores it (the core ignores the scope for chat macros). Anything but a JSON object (`null`, an array, a string, a number) fails with `args must be a JSON object` before the macro runs.
- **`result`** is the macro's `return` value made JSON-safe: `undefined`, functions and symbols are dropped (absent at the root, omitted from objects, `null` inside arrays); `NaN` / `±Infinity` become `null`; bigints their decimal string; `Date` its ISO string; `Error` `{ name, message }`; a Foundry Document (anything with a string `documentName` and `uuid`) is reduced to `{ documentName, id, uuid, name }` and never expanded; `Map` / `Collection` / `Set` become arrays of their values; any other object with `toJSON()` (a `Roll`) uses it; a value already on the current path becomes `"[Circular]"` and nesting deeper than 32 levels `"[MaxDepth]"`. When the serialized JSON exceeds 256 KB (262 144 UTF-8 bytes) `result` is absent and the answer carries `resultTruncated: true` and `resultBytes` instead. A macro that returns nothing gets no `result` key; a chat macro's result is the created message's reference (`{ documentName: 'ChatMessage', id, uuid }`) or absent.
- Before a script macro runs the module compiles its text (without executing it) and answers `Macro "<name>" has a syntax error: <message>`; a runtime error inside the macro answers `Macro "<name>" failed: <message>`. Checks run in this order: macro exists → script permission → `args` shape → syntax → `actorId` / `tokenId` → execution, so a bad call never half-executes.
- A macro that waits for a dialog or a long-running promise does not answer in time: the platform waits 30 s and reports a timeout while the macro keeps running in Foundry. Return from the macro instead of waiting on the user.

**Params:**
```typescript
interface ExecuteMacroParams {
  macroId: string;
  actorId?: string;
  tokenId?: string;
  /** Since 8.18.0. Any JSON object; a script macro reads it as `args` / `scope.args`, a chat macro ignores it. */
  args?: Record<string, unknown>;
}
```

**Result:**
```typescript
interface ExecuteMacroResult {
  executed: true;
  macroId: string;
  macroName: string;
  macroType: 'chat' | 'script';
  /** Since 8.18.0. The macro's return value made JSON-safe; absent when it returned undefined or was truncated. */
  result?: unknown;
  /** Since 8.18.0. Present only when the serialized result exceeded 256 KB; `result` is then absent. */
  resultTruncated?: true;
  /** Since 8.18.0. UTF-8 size of the serialized result; present only with resultTruncated. */
  resultBytes?: number;
}
```

**Example:**
```json
// → { "type": "execute-macro", "params": { "macroId": "aB3dE5fG7hI9jK1l", "args": { "itemId": "sword1", "targetTokenId": "tok42", "advantage": true } } }
// ← { "success": true, "data": { "executed": true, "macroId": "aB3dE5fG7hI9jK1l", "macroName": "Attack", "macroType": "script",
//      "result": { "hit": true, "roll": 18, "ac": 15, "damage": [{ "type": "slashing", "amount": 7 }], "hpBefore": 22, "hpAfter": 15 } } }
```

**Errors:** `Macro not found: <id>`, `Script macros are disabled. Enable "Allow Script Macros" in module settings to manage script-type macros via API.`, `args must be a JSON object`, `Macro "<name>" has a syntax error: <message>`, `Actor not found: <id>`, `Token not found on active scene: <id>`, `Macro "<name>" failed: <message>`.

---

#### Changes to existing commands (8.19.0)

**`dae.eval(` refusal.** With DAE active, `dae.eval(` inside a dice formula, a chat command or an inline roll runs JavaScript. Without **Allow Script Macros** in the module settings, the module therefore refuses any command (not only the macro commands) whose params contain that text anywhere. For macros this covers `create-macro` and `update-macro` with a `chat` macro whose `command` holds it, as well as any other string param. The error follows the script-macro wording: `Script macros are disabled: <path> makes DAE run JavaScript. Enable "Allow Script Macros" in module settings to write it via API.`

---

#### Hotbar commands

The hotbar is `User#hotbar`: 5 pages of 10 slots, numbered 1–50 (slots 1–10 are page 1, 11–20 page 2, and so on). The commands act on the GM user the module runs as, or on another user when `userId` is given (`null` or `''` means the GM). All four answer with the same snapshot, `HotbarSnapshot`, plus their own fields.

```typescript
interface HotbarSlot {
  slot: number;                   // 1–50
  page: number;                   // 1–5
  macroId: string;
  macroName: string | null;       // Null when the slot still holds the id of a deleted macro
  macroType: MacroType | null;
}

interface HotbarSnapshot {
  userId: string;
  userName: string;
  slots: HotbarSlot[];            // Only the slots that hold a macro, in slot order
}
```

---

#### get-hotbar

Read a user's hotbar.

**Params:**
```typescript
interface GetHotbarParams {
  userId?: string | null;         // Absent, null or '' = the GM user the module runs as
  page?: number;                  // 1–5: only that page's slots. Absent = every page
}
```

**Result:**
```typescript
interface GetHotbarResult extends HotbarSnapshot {
  page: number | null;            // The requested page; null for every page
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-hotbar", "params": { "page": 1 } }

// Response
{ "id": "1", "success": true, "data": { "userId": "usr1", "userName": "Gamemaster", "page": 1, "slots": [{ "slot": 1, "page": 1, "macroId": "mac123", "macroName": "Rest", "macroType": "script" }] } }
```

---

#### assign-hotbar-slot

Put a macro into a hotbar slot. The macro that was in the slot is replaced. The macro must exist (`Macro not found: <id>`). Without `slot` the first free slot is used, as the core picks it; when every slot is taken the call fails with `No free hotbar slot`.

**Params:**
```typescript
interface AssignHotbarSlotParams {
  macroId: string;
  slot?: number;                  // 1–50. Absent = the first free slot
  userId?: string | null;
}
```

**Result:**
```typescript
interface AssignHotbarSlotResult extends HotbarSnapshot {
  slot: number;
  replacedMacroId: string | null; // What the slot held before; null when it was empty
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "assign-hotbar-slot", "params": { "macroId": "mac123", "slot": 2 } }

// Response
{ "id": "2", "success": true, "data": { "userId": "usr1", "userName": "Gamemaster", "slot": 2, "replacedMacroId": null, "slots": [{ "slot": 2, "page": 1, "macroId": "mac123", "macroName": "Rest", "macroType": "script" }] } }
```

---

#### move-hotbar-slot

Move the macro of `fromSlot` to `toSlot`. Whatever `toSlot` held moves to `fromSlot`, as a drag on the hotbar does. `fromSlot` must hold a macro (`Hotbar slot N is empty` otherwise) and differ from `toSlot`. A slot left over from a deleted macro cannot be moved (`Macro not found: <id>`), only cleared.

**Params:**
```typescript
interface MoveHotbarSlotParams {
  fromSlot: number;               // 1–50
  toSlot: number;                 // 1–50, different from fromSlot
  userId?: string | null;
}
```

**Result:**
```typescript
interface MoveHotbarSlotResult extends HotbarSnapshot {
  fromSlot: number;
  toSlot: number;
  macroId: string;
  swappedMacroId: string | null;  // The macro that was in toSlot and now sits in fromSlot; null when toSlot was empty
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "move-hotbar-slot", "params": { "fromSlot": 2, "toSlot": 11 } }

// Response
{ "id": "3", "success": true, "data": { "userId": "usr1", "userName": "Gamemaster", "fromSlot": 2, "toSlot": 11, "macroId": "mac123", "swappedMacroId": null, "slots": [{ "slot": 11, "page": 2, "macroId": "mac123", "macroName": "Rest", "macroType": "script" }] } }
```

---

#### clear-hotbar-slot

Empty a hotbar slot. Clearing an already empty slot is not an error.

**Params:**
```typescript
interface ClearHotbarSlotParams {
  slot: number;                   // 1–50
  userId?: string | null;
}
```

**Result:**
```typescript
interface ClearHotbarSlotResult extends HotbarSnapshot {
  slot: number;
  clearedMacroId: string | null;  // Null when the slot was already empty
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "clear-hotbar-slot", "params": { "slot": 11 } }

// Response
{ "id": "4", "success": true, "data": { "userId": "usr1", "userName": "Gamemaster", "slot": 11, "clearedMacroId": "mac123", "slots": [] } }
```

---

---

### Playlists & Sounds

#### get-playlists

**Params:** none (`{}`).

**Result:** `PlaylistSummary[]`
```typescript
interface PlaylistSummary {
  id: string;
  uuid: string;
  name: string;
  mode: 'disabled' | 'sequential' | 'shuffle' | 'simultaneous' | 'soundboard';
  channel: 'music' | 'environment' | 'interface' | null;
  fade: number | null;         // Fade duration in ms
  playing: boolean;
  description: string | null;
  folder: string | null;
  soundCount: number;
}
```

---

#### get-playlist

**Params:** `{ playlistId: string }`

**Result:** `PlaylistDetail` — `PlaylistSummary` plus `sounds`:
```typescript
interface PlaylistSoundSummary {
  id: string;
  name: string;
  path: string;
  playing: boolean;
  volume: number;    // 0-1
  repeat: boolean;
}
```

---

#### play-playlist / stop-playlist

**Params:** `{ playlistId: string }`

**Result:** `{ playing: true, playlistId: string, soundCount: number }` / `{ stopped: true, playlistId: string }`

---

#### play-sound-in-playlist / stop-sound-in-playlist

**Params:** `{ playlistId: string, soundId: string }`

**Result:** `{ playing: true, playlistId, soundId, soundName }` / `{ stopped: true, playlistId, soundId }`

---

#### play-sound-once

Play an audio file once, outside any playlist.

**Params:**
```typescript
interface PlaySoundOnceParams {
  src: string;          // Audio file path or URL
  volume?: number;      // 0-1, default 0.8
  loop?: boolean;       // default false
  broadcast?: boolean;  // Play for every connected client, default true
}
```

**Result:** `{ playing: true, src: string, broadcast: boolean }`

---

#### add-sound-to-playlist

**Params:**
```typescript
interface AddSoundToPlaylistParams {
  playlistId: string;
  name: string;
  path: string;
  volume?: number;
  repeat?: boolean;
  description?: string;
}
```

**Result:** `PlaylistSoundSummary` (see `get-playlist`).

---

#### create-playlist

Create a playlist. A `folderId` of a folder that does not exist is refused (`Folder not found: <id>`), one of a non-playlist folder with `Folder <id> holds <type> documents, not playlists`.

**Params:**
```typescript
type PlaylistMode = 'disabled' | 'sequential' | 'shuffle' | 'simultaneous' | 'soundboard';
type PlaylistChannel = 'music' | 'environment' | 'interface';
type PlaylistSorting = 'alphabetical' | 'manual';

interface CreatePlaylistParams {
  name: string;
  description?: string;
  mode?: PlaylistMode;          // Default sequential
  channel?: PlaylistChannel;    // Default music
  fade?: number;                // Fade in / out of its sounds in milliseconds, a positive integer
  sorting?: PlaylistSorting;    // Default alphabetical
  folderId?: string | null;     // A Playlist folder; absent, null or empty: the root
}
```

**Result:**
```typescript
interface PlaylistSnapshot extends PlaylistDetail {   // the get-playlist result
  folderId: string | null;
  sorting: PlaylistSorting;
  sounds: PlaylistSoundSnapshot[];
}

interface PlaylistSoundSnapshot extends PlaylistSoundSummary {   // { id, name, path, playing, volume, repeat }
  description: string | null;
  channel: PlaylistChannel | null;   // null: the sound plays on its playlist's channel
  fade: number | null;               // Milliseconds; null: the playlist's fade
  sort: number;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "create-playlist", "params": { "name": "Tavern", "mode": "shuffle", "fade": 2000 } }

// Response
{ "id": "1", "success": true, "data": { "id": "pl1", "uuid": "Playlist.pl1", "name": "Tavern", "mode": "shuffle", "channel": "music", "fade": 2000, "playing": false, "description": null, "folder": null, "soundCount": 0, "sounds": [], "folderId": null, "sorting": "alphabetical" } }
```

---

#### update-playlist

Partial update of a playlist. Changing the `mode` or `channel` stops the playlist, as the core does.

**Params:**
```typescript
interface UpdatePlaylistParams {
  playlistId: string;
  name?: string;
  description?: string | null;   // null clears it
  mode?: PlaylistMode;
  channel?: PlaylistChannel;
  fade?: number | null;          // A positive integer of milliseconds; null clears it
  sorting?: PlaylistSorting;
  folderId?: string | null;      // A Playlist folder; null moves the playlist to the root
}
```

**Result:** `PlaylistSnapshot` (see `create-playlist`).

**Example:**
```json
// Command
{ "id": "2", "type": "update-playlist", "params": { "playlistId": "pl1", "fade": null, "sorting": "manual" } }

// Response
{ "id": "2", "success": true, "data": { "id": "pl1", "uuid": "Playlist.pl1", "name": "Tavern", "mode": "shuffle", "channel": "music", "fade": null, "playing": false, "description": null, "folder": null, "soundCount": 0, "sounds": [], "folderId": null, "sorting": "manual" } }
```

---

#### delete-playlist

Delete a playlist with its sounds.

**Params:**
```typescript
interface DeletePlaylistParams {
  playlistId: string;
}
```

**Result:**
```typescript
interface DeletePlaylistResult {
  deleted: true;
  playlistId: string;
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "delete-playlist", "params": { "playlistId": "pl1" } }

// Response
{ "id": "3", "success": true, "data": { "deleted": true, "playlistId": "pl1" } }
```

---

#### update-playlist-sound

Partial update of a sound. `path` must be an audio file (`path must be an audio file (aac, flac, m4a, mid, mp3, ogg, opus, wav, webm): <path>`).

**Params:**
```typescript
interface UpdatePlaylistSoundParams {
  playlistId: string;
  soundId: string;
  name?: string;
  path?: string;                  // A new path restarts a playing sound
  description?: string | null;    // null clears it
  volume?: number;                // 0-1. A playing sound fades to it on every client
  repeat?: boolean;
  fade?: number | null;           // Milliseconds, an integer of 0 or more; null: the playlist's fade
  channel?: PlaylistChannel | null;   // null: the playlist's channel
  sort?: number;                  // An integer
}
```

**Result:**
```typescript
interface PlaylistSoundResult {
  playlistId: string;
  sound: PlaylistSoundSnapshot;   // See create-playlist
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "update-playlist-sound", "params": { "playlistId": "pl1", "soundId": "snd1", "volume": 0.4, "repeat": true } }

// Response
{ "id": "4", "success": true, "data": { "playlistId": "pl1", "sound": { "id": "snd1", "name": "Fire", "path": "sounds/fire.ogg", "playing": false, "volume": 0.4, "repeat": true, "description": null, "channel": null, "fade": null, "sort": 0 } } }
```

---

#### delete-playlist-sound

Delete one sound of a playlist.

**Params:**
```typescript
interface DeletePlaylistSoundParams {
  playlistId: string;
  soundId: string;
}
```

**Result:**
```typescript
interface DeletePlaylistSoundResult {
  deleted: true;
  playlistId: string;
  soundId: string;
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "delete-playlist-sound", "params": { "playlistId": "pl1", "soundId": "snd1" } }

// Response
{ "id": "5", "success": true, "data": { "deleted": true, "playlistId": "pl1", "soundId": "snd1" } }
```

---

#### play-next-in-playlist

Step a playing playlist to its next or previous sound. Only `sequential` and `shuffle` playlists step (`Playlist <id> plays in <mode> mode; only sequential and shuffle playlists step from sound to sound`); a playlist that is not playing is refused (`Playlist <id> is not playing`).

**Params:**
```typescript
interface PlayNextInPlaylistParams {
  playlistId: string;
  direction?: 'next' | 'previous';   // Default next
}
```

**Result:**
```typescript
interface PlayNextInPlaylistResult {
  playlistId: string;
  sound: PlaylistSoundSnapshot | null;   // The sound playing now
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "play-next-in-playlist", "params": { "playlistId": "pl1" } }

// Response
{ "id": "6", "success": true, "data": { "playlistId": "pl1", "sound": { "id": "snd2", "name": "Lute", "path": "sounds/lute.ogg", "playing": true, "volume": 0.5, "repeat": false, "description": null, "channel": null, "fade": null, "sort": 100000 } } }
```

---

#### import-playlist-sounds

Add several audio files to a playlist at once; each becomes a sound named after its file.

**Params:**
```typescript
interface ImportPlaylistSoundsParams {
  playlistId: string;
  paths: string[];   // 1-100 audio file paths (aac, flac, m4a, mid, mp3, ogg, opus, wav, webm)
}
```

**Result:**
```typescript
interface ImportPlaylistSoundsResult {
  playlistId: string;
  sounds: PlaylistSoundSnapshot[];   // The sounds created
  skipped: string[];                 // Requested paths that did not become a sound (not an audio file, or already in the playlist); a path given twice counts once
}
```

**Example:**
```json
// Command
{ "id": "7", "type": "import-playlist-sounds", "params": { "playlistId": "pl1", "paths": ["sounds/lute.ogg", "notes.txt"] } }

// Response
{ "id": "7", "success": true, "data": { "playlistId": "pl1", "sounds": [{ "id": "snd2", "name": "lute", "path": "sounds/lute.ogg", "playing": false, "volume": 0.5, "repeat": false, "description": null, "channel": null, "fade": null, "sort": 100000 }], "skipped": ["notes.txt"] } }
```

---

---

### World Time & Pause

#### get-world-time

**Params:** none. **Result:** `{ worldTime: number }` — game time in seconds.

#### advance-time

**Params:** `{ seconds: number }` — seconds to add to the world time. **Result:** `{ worldTime: number, advancedBy: number }`

#### set-world-time

**Params:** `{ worldTime: number }`. **Result:** `{ worldTime: number }`

#### pause-game / resume-game / get-pause-state

**Params:** none. **Result:** `{ paused: true }` / `{ paused: false }` / `{ paused: boolean }`

---

#### Changes to existing commands (8.19.0)

The calendar forms need **Foundry 13+** (`The world calendar requires Foundry 13 or newer` below that). The plain `seconds` / `worldTime` forms behave as before.

**`get-world-time`** result gained `date`:
```typescript
interface GetWorldTimeResult {
  worldTime: number;
  date?: CalendarDate;                // Foundry 13+: the world time on the world calendar
}
```

**`advance-time`** takes either `seconds` or a calendar `duration`, never both (`give either seconds or duration, not both`). Calendar units follow the world calendar (its day length, not 24 h).
```typescript
interface AdvanceTimeParams {
  seconds?: number;
  duration?: CalendarDuration;        // Foundry 13+. Parts are integers and may be negative; at least one part is required
}

interface AdvanceTimeResult {
  // ...existing fields (worldTime, advancedBy)...
  date?: CalendarDate;                // Foundry 13+
}
```

**`set-world-time`** takes either `worldTime` or a calendar `date`, never both (`give either worldTime or date, not both`). A date that does not exist in the calendar is refused (`Day N of month M does not exist in year Y`).
```typescript
interface SetWorldTimeParams {
  worldTime?: number;
  date?: CalendarDateInput;           // Foundry 13+
}

interface SetWorldTimeResult {
  // ...existing field (worldTime)...
  date?: CalendarDate;                // Foundry 13+
}
```

**Shared calendar shapes** (used by the commands above and below):
```typescript
// A world time read on the world calendar. Names are localized.
interface CalendarDate {
  worldTime: number;
  year: number;                       // Completed years since year 0, as the core counts and prints them (yearZero is not applied)
  month: number;                      // 1-based position in get-calendar's months
  monthName: string;
  day: number;                        // Day of the month, 1-based
  dayOfYear: number;                  // 1-based
  weekday: string;
  hour: number;
  minute: number;
  second: number;
  season: string | null;              // Null when no season covers the date
  leapYear: boolean;
  formatted: string;                  // The core's "timestamp" formatter (a system may replace it)
}

// A calendar date to resolve into a world time. month and day are 1-based; omitted time parts are 0.
interface CalendarDateInput {
  year: number;                       // Integer >= 0
  month: number;                      // Integer >= 1
  day: number;                        // Integer >= 1
  hour?: number;
  minute?: number;
  second?: number;
}

// A span of calendar time; each part is an integer and may be negative.
interface CalendarDuration {
  days?: number;
  hours?: number;
  minutes?: number;
  seconds?: number;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "advance-time", "params": { "duration": { "hours": 8 } } }

// Response
{ "id": "1", "success": true, "data": { "worldTime": 72000, "advancedBy": 28800, "date": { "worldTime": 72000, "year": 1, "month": 1, "monthName": "Hammer", "day": 1, "dayOfYear": 1, "weekday": "Sunday", "hour": 20, "minute": 0, "second": 0, "season": "Winter", "leapYear": false, "formatted": "Hammer 1, 20:00" } } }
```

---

#### get-calendar

Read the world calendar definition (`game.time.calendar`) together with the current date. Foundry 13+.

**Params:** none.

**Result:**
```typescript
interface GetCalendarResult {
  calendar: CalendarDefinitionInfo;
  now: CalendarDate;
}

interface CalendarDefinitionInfo {
  name: string;
  description: string | null;
  yearZero: number;
  firstWeekday: number;               // Index into weekdays of the weekday at world time 0
  leapYear: { leapStart: number; leapInterval: number } | null;
  months: CalendarMonthInfo[];
  weekdays: CalendarWeekdayInfo[];
  seasons: CalendarSeasonInfo[];
  daysPerYear: number;
  hoursPerDay: number;
  minutesPerHour: number;
  secondsPerMinute: number;
}

interface CalendarMonthInfo {
  name: string;
  abbreviation: string | null;
  ordinal: number;
  days: number;
  leapDays: number | null;            // Days in a leap year; null = the same as days
}

interface CalendarWeekdayInfo {
  name: string;
  abbreviation: string | null;
  ordinal: number;
}

// A season spans either ordinal months or days of the year (1-based); the other pair is null.
interface CalendarSeasonInfo {
  name: string;
  abbreviation: string | null;
  monthStart: number | null;
  monthEnd: number | null;
  dayStart: number | null;
  dayEnd: number | null;
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "get-calendar", "params": {} }

// Response (months, weekdays and seasons shortened)
{ "id": "2", "success": true, "data": { "calendar": { "name": "Gregorian", "description": null, "yearZero": 0, "firstWeekday": 0, "leapYear": { "leapStart": 0, "leapInterval": 4 }, "months": [{ "name": "January", "abbreviation": "Jan", "ordinal": 1, "days": 31, "leapDays": null }], "weekdays": [{ "name": "Sunday", "abbreviation": "Sun", "ordinal": 1 }], "seasons": [], "daysPerYear": 365, "hoursPerDay": 24, "minutesPerHour": 60, "secondsPerMinute": 60 }, "now": { "worldTime": 72000, "year": 0, "month": 1, "monthName": "January", "day": 1, "dayOfYear": 1, "weekday": "Sunday", "hour": 20, "minute": 0, "second": 0, "season": null, "leapYear": true, "formatted": "January 1, 20:00" } } }
```

---

#### get-time-difference

Measure the span between two moments, each given as a world time or a calendar date. Foundry 13+. Exactly one of `toWorldTime` / `toDate` is required; the start defaults to now, and `fromWorldTime` / `fromDate` are mutually exclusive. World times must be >= 0.

**Params:**
```typescript
interface GetTimeDifferenceParams {
  fromWorldTime?: number;
  fromDate?: CalendarDateInput;
  toWorldTime?: number;
  toDate?: CalendarDateInput;
}
```

**Result:**
```typescript
interface GetTimeDifferenceResult {
  from: CalendarDate;
  to: CalendarDate;
  seconds: number;                    // to minus from; negative when to is earlier
  duration: CalendarDurationBreakdown; // The absolute difference
}

interface CalendarDurationBreakdown {
  days: number;
  hours: number;
  minutes: number;
  seconds: number;
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "get-time-difference", "params": { "toDate": { "year": 0, "month": 1, "day": 3 } } }

// Response (from / to shortened)
{ "id": "3", "success": true, "data": { "from": { "worldTime": 72000 }, "to": { "worldTime": 172800 }, "seconds": 100800, "duration": { "days": 1, "hours": 4, "minutes": 0, "seconds": 0 } } }
```

---

---

### UI Helpers

#### notify

Show a Foundry notification on the GM's client.

**Params:**
```typescript
interface NotifyParams {
  message: string;
  type?: 'info' | 'warn' | 'error' | 'success';  // default "info"; "success" falls back to "info" on cores without it
  permanent?: boolean;                           // Stay until dismissed
}
```

**Result:** `{ shown: true, type: NotifyType }`

---

#### pan-canvas

Pan or zoom the GM's canvas (`canvas.animatePan`).

**Params:** `{ x?: number, y?: number, scale?: number, duration?: number }` — target pixels, zoom factor, animation length in ms.

**Result:** `{ panned: true }`

---

#### ping-location

Ping a point on the canvas for every connected user, like Foundry's long-press ping.

**Params:**
```typescript
interface PingLocationParams {
  x: number;
  y: number;
  style?: 'pulse' | 'arrow' | 'alert' | 'chevron';
  color?: string;
  duration?: number;   // ms
}
```

**Result:** `{ pinged: true, x: number, y: number }`

---

#### Changes to existing commands (8.19.0)

**`notify`** gained `console` and `notificationId`. The message is shown as given, cleaned of HTML, and is never read as a localization key.
```typescript
interface NotifyParams {
  // ...existing fields (message, type, permanent)...
  console?: boolean;            // Also log to the browser console (core default: true)
}

interface NotifyResult {
  // ...existing fields (shown, type)...
  notificationId?: number;      // Foundry 13+: the id remove-notification takes
}
```

**`ping-location`** result: `pinged` is `false` (instead of always `true`) when the core refused the ping, as it does for a point outside the canvas.

---

#### create-progress-notification

Show a progress bar notification on the GM's client. Foundry 13+ (`Progress notifications require Foundry 13 or newer` below that). The notification is shown in the GM's browser only; the message is cleaned of HTML.

**Params:**
```typescript
interface CreateProgressNotificationParams {
  message: string;              // Not empty
  type?: 'info' | 'warn' | 'error' | 'success';  // Default "info"
  pct?: number;                 // 0–1
  permanent?: boolean;          // Stays after reaching 100 % until removed
  console?: boolean;            // Also log to the browser console (core default: true)
}
```

**Result:**
```typescript
interface CreateProgressNotificationResult {
  notificationId: number;
  type: NotifyType;
  pct: number;
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "create-progress-notification", "params": { "message": "Importing map...", "pct": 0.1 } }

// Response
{ "id": "1", "success": true, "data": { "notificationId": 7, "type": "info", "pct": 0.1 } }
```

---

#### update-progress-notification

Change the message or progress of a notification made by `create-progress-notification`. Needs at least one of `message` and `pct`. At `pct` 1 a non-permanent notification closes half a second later. Foundry 13+. An unknown or already closed id fails with `Notification not found: <id>`.

**Params:**
```typescript
interface UpdateProgressNotificationParams {
  notificationId: number;       // Positive integer
  message?: string;
  pct?: number;                 // 0–1
}
```

**Result:**
```typescript
interface UpdateProgressNotificationResult {
  notificationId: number;
  pct: number | null;           // What was applied; null for a part that was not changed
  message: string | null;
  completed: boolean;           // True once pct reached 1
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "update-progress-notification", "params": { "notificationId": 7, "pct": 1 } }

// Response
{ "id": "2", "success": true, "data": { "notificationId": 7, "pct": 1, "message": null, "completed": true } }
```

---

#### remove-notification

Close a notification by id (from `notify` or `create-progress-notification`). Foundry 13+ (`Removing a notification requires Foundry 13 or newer` below that).

**Params:** `{ notificationId: number }`

**Result:** `{ removed: true, notificationId: number }`

**Example:**
```json
// Command
{ "id": "3", "type": "remove-notification", "params": { "notificationId": 7 } }

// Response
{ "id": "3", "success": true, "data": { "removed": true, "notificationId": 7 } }
```

---

#### measure-grid-path

Measure a path of waypoints on a scene's grid with the world's diagonal rule. No canvas is needed; the scene need not be the viewed one. Foundry 12+ (`Grid measurement and snapping require Foundry 12 or newer`); waypoint `elevation` needs Foundry 13+.

**Params:**
```typescript
interface MeasureGridPathParams {
  sceneId?: string | null;      // Absent, null or '' = the active scene
  waypoints: GridPathWaypoint[]; // 2–100 waypoints
}

interface GridPathWaypoint {
  x: number;                    // Scene pixels
  y: number;
  elevation?: number;           // Grid units (Foundry 13+)
  teleport?: boolean;           // Jump to this waypoint: its segment is measured but costs nothing
}
```

**Result:**
```typescript
interface MeasureGridPathResult extends GridPathMeasurement {
  sceneId: string;
  gridType: SceneGridType;
  units: string;                // Distance unit of the scene, e.g. "ft"
  diagonalRule: GridDiagonalRule | null;  // Null on a gridless scene
  segments: GridPathMeasurement[];
}

interface GridPathMeasurement {
  distance: number;             // Grid units
  cost: number;                 // Movement cost of the direct path (the distance unless teleported)
  spaces: number;               // Grid spaces moved; always 0 on a gridless scene
  diagonals: number;
  euclidean: number;            // Straight-line length in grid units
}

type GridDiagonalRule = 'equidistant' | 'exact' | 'approximate' | 'rectilinear' | 'alternating1' | 'alternating2' | 'illegal';
```

**Example:**
```json
// Command
{ "id": "4", "type": "measure-grid-path", "params": { "waypoints": [{ "x": 100, "y": 100 }, { "x": 400, "y": 400 }] } }

// Response
{ "id": "4", "success": true, "data": { "sceneId": "scn123", "gridType": "square", "units": "ft", "diagonalRule": "equidistant", "distance": 15, "cost": 15, "spaces": 3, "diagonals": 3, "euclidean": 21.2, "segments": [{ "distance": 15, "cost": 15, "spaces": 3, "diagonals": 3, "euclidean": 21.2 }] } }
```

---

#### snap-to-grid

Snap a point to a scene's grid. Foundry 12+.

**Params:**
```typescript
interface SnapToGridParams {
  sceneId?: string | null;      // Absent, null or '' = the active scene
  x: number;
  y: number;
  mode: GridSnappingMode | GridSnappingMode[];  // One mode or several (the nearest candidate of any wins; at least one)
  resolution?: number;          // Subdivisions of a grid space, a positive integer (default 1)
}

type GridSnappingMode =
  | 'center' | 'edgeMidpoint' | 'vertex'
  | 'topLeftVertex' | 'topRightVertex' | 'bottomLeftVertex' | 'bottomRightVertex'
  | 'corner' | 'topLeftCorner' | 'topRightCorner' | 'bottomLeftCorner' | 'bottomRightCorner'
  | 'sideMidpoint' | 'topSideMidpoint' | 'bottomSideMidpoint' | 'leftSideMidpoint' | 'rightSideMidpoint';
```

**Result:** `{ sceneId: string, x: number, y: number }`

**Example:**
```json
// Command
{ "id": "5", "type": "snap-to-grid", "params": { "x": 130, "y": 170, "mode": "center" } }

// Response
{ "id": "5", "success": true, "data": { "sceneId": "scn123", "x": 150, "y": 150 } }
```

---

#### get-canvas-view

Read the GM's own view of the canvas: the viewed scene, the view center, zoom and the visible area. Fails with `Canvas is not ready: no scene is drawn on the GM client` when no scene is drawn.

**Params:** none.

**Result:**
```typescript
interface GetCanvasViewResult {
  sceneId: string;
  sceneName: string;
  x: number;                    // View center in scene pixels
  y: number;
  scale: number;
  visibleArea: { x: number; y: number; width: number; height: number };
  levelId?: string | null;      // Foundry 14+: the viewed scene level
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "get-canvas-view", "params": {} }

// Response
{ "id": "6", "success": true, "data": { "sceneId": "scn123", "sceneName": "Tavern", "x": 2000, "y": 1500, "scale": 1, "visibleArea": { "x": 1000, "y": 900, "width": 2000, "height": 1200 } } }
```

---

#### show-scrolling-text

Show scrolling text over a point of the GM's canvas. The core does not broadcast it, so players never see it.

**Params:**
```typescript
interface ShowScrollingTextParams {
  x: number;                    // Scene pixels
  y: number;
  text: string;                 // Plain text, 1–200 characters
  color?: string;               // #rrggbb (a short #rgb form is expanded)
  fontSize?: number;            // Pixels, whole number 8–128
  anchor?: 'center' | 'top' | 'bottom' | 'left' | 'right';
  direction?: 'center' | 'top' | 'bottom' | 'left' | 'right';  // Direction the text scrolls in (default top)
  duration?: number;            // Milliseconds, whole number 200–10000 (default 2000)
  jitter?: number;              // Random offset of the start position, 0–1
}
```

**Result:**
```typescript
interface ShowScrollingTextResult {
  shown: boolean;               // False when the world setting "Scrolling Status Text" is off
  sceneId: string;
  x: number;
  y: number;
}
```

**Example:**
```json
// Command
{ "id": "7", "type": "show-scrolling-text", "params": { "x": 1500, "y": 1200, "text": "-8 HP", "color": "#ff0000" } }

// Response
{ "id": "7", "success": true, "data": { "shown": true, "sceneId": "scn123", "x": 1500, "y": 1200 } }
```

---

---

### Ambient Lights

Ambient light sources of a scene. Out-of-range values are rejected, not clamped; unknown keys are ignored. `sceneId` is optional everywhere: absent, `null` or `''` means the active scene. Foundry 12+ and 14+ attributes are marked below; they are refused on older cores (`… requires Foundry 12 or newer`) and omitted from their results.

Shared shapes (the `LightEmission` block is reused by token lights):

```typescript
type LightColoration =
  | 'legacy' | 'luminance' | 'internal-halo' | 'external-halo' | 'color-burn' | 'internal-burn'
  | 'external-burn' | 'low-absorption' | 'high-absorption' | 'invert-absorption' | 'natural-light'
  | 'natural-attenuation' | 'adaptive-attenuation';  // the last two: Foundry 14+

interface LightAnimation {
  type: string | null;   // key of CONFIG.Canvas.lightAnimations (torch, flame, pulse, …) or, for a darkness source, of CONFIG.Canvas.darknessAnimations (magicalGloom, roiling, hole, denseSmoke); null = not animated
  speed: number;         // integer 0–10
  intensity: number;     // integer 1–10
  reverse: boolean;
}

interface LightEmission {
  dim: number;           // dim radius in distance units, ≥ 0
  bright: number;        // bright radius in distance units, ≥ 0
  angle: number;         // emission angle 0–360 (360 = all around)
  color: string | null;  // #rrggbb; null = uncolored
  alpha: number;         // color intensity 0–1
  coloration: LightColoration | null;  // null = technique code unknown to the module
  luminosity: number;    // 0–1
  attenuation: number;   // 0–1
  saturation: number;    // −1–1
  contrast: number;      // −1–1
  shadows: number;       // 0–1
  animation: LightAnimation;
  darkness: { min: number; max: number };  // scene darkness (0–1) between which the source is active; min ≤ max
  negative?: boolean;    // darkness source (removes light). Foundry 12+
  priority?: number;     // which source wins where several overlap, integer ≥ 0. Foundry 12+
}

interface LightSummary extends LightEmission {
  id: string;
  x: number; y: number;  // pixels
  elevation?: number;    // distance units. Foundry 12+
  rotation: number;      // direction of a cone (angle < 360), degrees, normalized into [0, 360)
  walls: boolean;        // walls block the light
  vision: boolean;       // the light also gives vision
  hidden: boolean;       // switched off
  name?: string | null;  // Foundry 14+
  locked?: boolean;      // Foundry 14+
  levels?: string[];     // scene level ids; empty = every level. Foundry 14+
}

interface LightResult extends LightSummary { sceneId: string }

// What a caller may set (all optional; nested objects are partial, an omitted key keeps its value)
interface LightAttributes {
  dim?: number; bright?: number; angle?: number;
  color?: string | null;                 // #rrggbb or #rgb; null removes the color
  alpha?: number; coloration?: LightColoration; luminosity?: number; attenuation?: number;
  saturation?: number; contrast?: number; shadows?: number;
  animation?: { type?: string | null; speed?: number; intensity?: number; reverse?: boolean };  // type: null stops the animation
  darkness?: { min?: number; max?: number };  // the resulting range must keep min ≤ max
  negative?: boolean; priority?: number;  // Foundry 12+
  elevation?: number;                     // Foundry 12+
  rotation?: number; walls?: boolean; vision?: boolean; hidden?: boolean;
  name?: string | null;                   // null or '' removes the name. Foundry 14+
  locked?: boolean;                       // Foundry 14+
  levels?: string[];                      // replaces the set; every id must be a level of the scene. Foundry 14+
}
```

Errors: `Light not found: <id>`, `Failed to create light`, `Unknown <light|darkness> animation: <type>. Known: …`, `Darkness range min (a) may not exceed max (b)`, `Unknown scene level: <id>`.

---

#### get-lights

List the ambient lights of a scene.

**Params:**
```typescript
interface GetLightsParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetLightsResult {
  sceneId: string;
  lights: LightSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-lights", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "lights": [{ "id": "lgt123", "x": 1200, "y": 800, "dim": 40, "bright": 20, "angle": 360, "color": "#ff9329", "alpha": 0.5, "coloration": "legacy", "luminosity": 0.5, "attenuation": 0.5, "saturation": 0, "contrast": 0, "shadows": 0, "animation": { "type": "torch", "speed": 5, "intensity": 5, "reverse": false }, "darkness": { "min": 0, "max": 1 }, "rotation": 0, "walls": true, "vision": false, "hidden": false }] } }
```

---

#### create-light

Place an ambient light. Only the position is required; omitted attributes take the core defaults.

**Params:**
```typescript
interface CreateLightParams extends LightAttributes {
  sceneId?: string | null;
  x: number;   // pixels
  y: number;
}
```

**Result:** `LightResult`

**Example:**
```json
// Command
{ "id": "2", "type": "create-light", "params": { "x": 1200, "y": 800, "dim": 40, "bright": 20, "color": "#ff9329", "animation": { "type": "torch", "speed": 5, "intensity": 5 } } }

// Response
{ "id": "2", "success": true, "data": { "id": "lgt123", "sceneId": "scn123", "x": 1200, "y": 800, "dim": 40, "bright": 20, "...": "..." } }
```

---

#### update-light

Change a light; only the given attributes change.

**Params:**
```typescript
interface UpdateLightParams extends LightAttributes {
  sceneId?: string | null;
  lightId: string;
  x?: number;
  y?: number;
}
```

**Result:** `LightResult`

**Example:**
```json
// Command
{ "id": "3", "type": "update-light", "params": { "lightId": "lgt123", "hidden": true } }

// Response
{ "id": "3", "success": true, "data": { "id": "lgt123", "sceneId": "scn123", "hidden": true, "...": "..." } }
```

---

#### delete-light

Delete an ambient light.

**Params:**
```typescript
interface DeleteLightParams {
  sceneId?: string | null;
  lightId: string;
}
```

**Result:**
```typescript
interface DeleteLightResult {
  deleted: true;
  lightId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "delete-light", "params": { "lightId": "lgt123" } }

// Response
{ "id": "4", "success": true, "data": { "deleted": true, "lightId": "lgt123", "sceneId": "scn123" } }
```

---

### Ambient Sounds

Ambient sound sources of a scene, plus two broadcast helpers that touch no document. `sceneId` is optional: absent, `null` or `''` means the active scene. Out-of-range values are rejected, not clamped.

An audio `path` / `src` is one file, relative to the Foundry data root or a URL, ending in `.aac`, `.flac`, `.m4a`, `.mid`, `.mp3`, `.ogg`, `.opus`, `.wav` or `.webm` (a `?query` may follow). Wildcards and base64 `data:` URIs are rejected.

```typescript
interface AmbientSoundEffect {
  type: string | null;   // key of CONFIG.soundEffects (core: lowpass, highpass, reverb, plus modules); null = no effect
  intensity: number;     // integer 1–10
}

interface AmbientSoundSummary {
  id: string;
  x: number; y: number;  // pixels
  elevation?: number;    // distance units. Foundry 12+
  radius: number;        // audible radius in distance units, ≥ 0
  path: string | null;   // null = no file
  repeat: boolean;       // loop the file
  volume: number;        // 0–1
  walls: boolean;        // walls block the sound; when false it passes through, with muffledEffect behind a wall
  easing: boolean;       // volume fades with distance
  hidden: boolean;       // switched off
  darkness: { min: number; max: number };  // scene darkness (0–1) between which the sound is active; min ≤ max
  baseEffect?: AmbientSoundEffect;         // Foundry 12+
  muffledEffect?: AmbientSoundEffect;      // heard through a wall. Foundry 12+
  name?: string | null;                    // Foundry 14+
  locked?: boolean;                        // Foundry 14+
  levels?: string[];                       // scene level ids; empty = every level. Foundry 14+
}

interface AmbientSoundResult extends AmbientSoundSummary { sceneId: string }

// What a caller may set (nested objects are partial)
interface AmbientSoundAttributes {
  elevation?: number;                                   // Foundry 12+
  repeat?: boolean; volume?: number; walls?: boolean; easing?: boolean; hidden?: boolean;
  darkness?: { min?: number; max?: number };            // the resulting range must keep min ≤ max
  baseEffect?: { type?: string | null; intensity?: number };   // Foundry 12+; type: null removes the effect
  muffledEffect?: { type?: string | null; intensity?: number };
  name?: string | null;                                 // null or '' removes it. Foundry 14+
  locked?: boolean;                                     // Foundry 14+
  levels?: string[];                                    // replaces the set; every id must be a level of the scene. Foundry 14+
}
```

Errors: `Ambient sound not found: <id>`, `Failed to create ambient sound`, `Unknown sound effect: <type>. Known: …`, `Darkness range min (a) may not exceed max (b)`, `Unknown scene level: <id>`, `Sound effects require Foundry 12 or newer`.

---

#### get-ambient-sounds

List the ambient sounds of a scene.

**Params:**
```typescript
interface GetAmbientSoundsParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetAmbientSoundsResult {
  sceneId: string;
  ambientSounds: AmbientSoundSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-ambient-sounds", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "ambientSounds": [{ "id": "snd123", "x": 900, "y": 600, "radius": 30, "path": "sounds/ambience/tavern.mp3", "repeat": true, "volume": 0.5, "walls": true, "easing": true, "hidden": false, "darkness": { "min": 0, "max": 1 } }] } }
```

---

#### create-ambient-sound

Place an ambient sound.

**Params:**
```typescript
interface CreateAmbientSoundParams extends AmbientSoundAttributes {
  sceneId?: string | null;
  x: number;
  y: number;
  radius: number;   // distance units, > 0
  path: string;     // audio file, see above
}
```

**Result:** `AmbientSoundResult`

**Example:**
```json
// Command
{ "id": "2", "type": "create-ambient-sound", "params": { "x": 900, "y": 600, "radius": 30, "path": "sounds/ambience/tavern.mp3", "repeat": true, "volume": 0.5 } }

// Response
{ "id": "2", "success": true, "data": { "id": "snd123", "sceneId": "scn123", "x": 900, "y": 600, "radius": 30, "...": "..." } }
```

---

#### update-ambient-sound

Change an ambient sound; only the given attributes change.

**Params:**
```typescript
interface UpdateAmbientSoundParams extends AmbientSoundAttributes {
  sceneId?: string | null;
  ambientSoundId: string;
  x?: number;
  y?: number;
  radius?: number;        // > 0
  path?: string | null;   // same rules as on create; null detaches the file
}
```

**Result:** `AmbientSoundResult`

**Example:**
```json
// Command
{ "id": "3", "type": "update-ambient-sound", "params": { "ambientSoundId": "snd123", "volume": 0.8, "muffledEffect": { "type": "lowpass", "intensity": 5 } } }

// Response
{ "id": "3", "success": true, "data": { "id": "snd123", "sceneId": "scn123", "volume": 0.8, "...": "..." } }
```

---

#### delete-ambient-sound

Delete an ambient sound.

**Params:**
```typescript
interface DeleteAmbientSoundParams {
  sceneId?: string | null;
  ambientSoundId: string;
}
```

**Result:**
```typescript
interface DeleteAmbientSoundResult {
  deleted: true;
  ambientSoundId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "delete-ambient-sound", "params": { "ambientSoundId": "snd123" } }

// Response
{ "id": "4", "success": true, "data": { "deleted": true, "ambientSoundId": "snd123", "sceneId": "scn123" } }
```

---

#### play-sound-at-position

Play a one-shot sound at a point of the canvas on every connected client; it leaves no document behind. Each client plays it on the scene it is viewing and hears it according to its own tokens' positions. Needs a scene open on the GM's canvas (`Positional sounds need a scene open on the GM's canvas`) and the canvas enabled in the GM's browser. When `sceneId` is given and is not the scene on the GM's canvas the command is refused. `elevation` needs Foundry 13+, effects Foundry 12+.

**Params:**
```typescript
interface PlaySoundAtPositionParams {
  src: string;            // audio file, see above
  x: number;              // origin in pixels
  y: number;
  elevation?: number;     // distance units, default 0 (Foundry 14: base elevation of each client's viewed level). Foundry 13+
  radius: number;         // audible radius in distance units, > 0
  volume?: number;        // 0–1, default 1
  easing?: boolean;       // default true
  walls?: boolean;        // default true; when false passes through walls, with muffledEffect behind one
  gmAlways?: boolean;     // GM clients hear it at full volume wherever their tokens are; default true
  baseEffect?: { type: string; intensity?: number };   // Foundry 12+; type from CONFIG.soundEffects, intensity integer 1–10 (default 5)
  muffledEffect?: { type: string; intensity?: number };
  sceneId?: string | null;   // guard only: refused unless this scene is on the GM's canvas
}
```

**Result:**
```typescript
interface PlaySoundAtPositionResult {
  broadcast: true;
  src: string;
  sceneId: string;        // the scene open on the GM's canvas
  x: number;
  y: number;
  radius: number;
  gmPlayback: 'done' | 'inaudible' | 'deferred' | 'failed';
  // done: played in the GM's browser too; inaudible: GM out of earshot (only with gmAlways: false);
  // deferred: browser audio locked until the GM's first click or key press; failed: the GM's browser could not load the file
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "play-sound-at-position", "params": { "src": "sounds/effects/thunder.ogg", "x": 1500, "y": 900, "radius": 60 } }

// Response
{ "id": "5", "success": true, "data": { "broadcast": true, "src": "sounds/effects/thunder.ogg", "sceneId": "scn123", "x": 1500, "y": 900, "radius": 60, "gmPlayback": "done" } }
```

---

#### preload-sound

Ask every connected client to load an audio file into its cache, so a later playback starts without delay. Refused when the Foundry version has no audio preloading.

**Params:**
```typescript
interface PreloadSoundParams {
  src: string;   // audio file, see above
}
```

**Result:**
```typescript
interface PreloadSoundResult {
  broadcast: true;
  src: string;
  gmPreload: 'done' | 'deferred' | 'failed';   // what happened in the GM's own browser
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "preload-sound", "params": { "src": "sounds/effects/thunder.ogg" } }

// Response
{ "id": "6", "success": true, "data": { "broadcast": true, "src": "sounds/effects/thunder.ogg", "gmPreload": "done" } }
```

---

### Tiles

Tiles of a scene (Foundry 12+; older cores answer `Tile commands require Foundry 12 or newer`). `sceneId` is optional: absent, `null` or `''` means the active scene. Out-of-range values are rejected, not clamped. There is no overhead flag since Foundry 12: a tile whose `elevation` is at or above the scene's foreground elevation (Foundry 14: the top of its level) is drawn above tokens.

```typescript
type TileTextureFit = 'fill' | 'contain' | 'cover' | 'width' | 'height';
// fade: the whole tile fades; radial: a circle around the token is revealed; vision: what the token sees is revealed;
// surface: revealed along the occluded surfaces (Foundry 14+)
type TileOcclusionMode = 'fade' | 'radial' | 'vision' | 'surface';

interface TileSummary {
  id: string;
  name?: string | null;     // Foundry 14+
  x: number; y: number;     // top-left corner, whole pixels
  width: number; height: number;   // whole pixels
  elevation: number;        // distance units
  sort: number;             // integer stacking order among tiles of the same elevation
  rotation: number;         // degrees clockwise, normalized into 0–360
  alpha: number;            // 0–1
  hidden: boolean;          // GM only
  locked: boolean;
  texture: {
    src: string | null;     // image or video path relative to the data root, or a URL
    tint: string;           // #rrggbb multiplied into the image; #ffffff = untinted
    scaleX: number; scaleY: number;    // negative mirrors
    anchorX: number; anchorY: number;  // 0.5 = centered
    fit: TileTextureFit;
    alphaThreshold: number; // 0–1: pixels more transparent than this do not count as the tile
    offsetX?: number; offsetY?: number;  // whole pixels. Foundry 12–13 only
    rotation?: number;                   // degrees. Foundry 12–13 only
  };
  restrictions: { light: boolean; weather: boolean };  // block lights / weather beneath; both together = a roof
  occlusion: { modes: TileOcclusionMode[]; alpha: number };  // [] = never fades; Foundry 12–13 hold at most one mode; alpha 0–1 while occluded
  video: { loop: boolean; autoplay: boolean; volume: number };  // ignored for an image; volume 0–1
  levels?: string[];        // scene level ids; empty = every level. Foundry 14+
}

interface TileResult extends TileSummary { sceneId: string }

// What a caller may set; nested objects are partial
interface TileAttributes {
  elevation?: number; sort?: number; rotation?: number; alpha?: number; hidden?: boolean; locked?: boolean;
  texture?: {
    src?: string | null;    // null removes the image
    tint?: string; scaleX?: number; scaleY?: number; anchorX?: number; anchorY?: number;
    fit?: TileTextureFit; alphaThreshold?: number;
    offsetX?: number; offsetY?: number; rotation?: number;  // Foundry 12–13 only: refused on 14+
  };
  restrictions?: { light?: boolean; weather?: boolean };
  occlusion?: {
    modes?: TileOcclusionMode[];  // replaces the modes; [] turns occlusion off. Several modes or 'surface': Foundry 14+
    alpha?: number;
  };
  video?: { loop?: boolean; autoplay?: boolean; volume?: number };
  name?: string | null;     // Foundry 14+ only; null removes it
  levels?: string[];        // Foundry 14+ only; replaces the levels, [] = every level
}
```

Errors: `Tile not found: <id>`, `Failed to create tile`, `Tile names require Foundry 14 or newer`, `Tile levels require Foundry 14 or newer`, `Tile texture offset and rotation are not available in Foundry 14 or newer`, `Several occlusion modes at once require Foundry 14 or newer`, `The surface occlusion mode requires Foundry 14 or newer`.

---

#### get-tiles

List the tiles of a scene.

**Params:**
```typescript
interface GetTilesParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetTilesResult {
  sceneId: string;
  tiles: TileSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-tiles", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "tiles": [{ "id": "til123", "x": 400, "y": 400, "width": 800, "height": 600, "elevation": 0, "sort": 0, "rotation": 0, "alpha": 1, "hidden": false, "locked": false, "texture": { "src": "tiles/roof.webp", "tint": "#ffffff", "scaleX": 1, "scaleY": 1, "anchorX": 0.5, "anchorY": 0.5, "fit": "fill", "alphaThreshold": 0 }, "restrictions": { "light": false, "weather": false }, "occlusion": { "modes": [], "alpha": 0 }, "video": { "loop": true, "autoplay": true, "volume": 0 } }] } }
```

---

#### create-tile

Place a tile. Without `sort` the core puts the new tile on top of the others.

**Params:**
```typescript
interface CreateTileParams extends TileAttributes {
  sceneId?: string | null;
  x: number;
  y: number;
  width: number;    // pixels, > 0
  height: number;
}
```

**Result:** `TileResult`

**Example:**
```json
// Command
{ "id": "2", "type": "create-tile", "params": { "x": 400, "y": 400, "width": 800, "height": 600, "texture": { "src": "tiles/roof.webp" }, "occlusion": { "modes": ["fade"], "alpha": 0.2 } } }

// Response
{ "id": "2", "success": true, "data": { "id": "til123", "sceneId": "scn123", "x": 400, "y": 400, "width": 800, "height": 600, "...": "..." } }
```

---

#### update-tile

Change a tile; only the given attributes change.

**Params:**
```typescript
interface UpdateTileParams extends TileAttributes {
  sceneId?: string | null;
  tileId: string;
  x?: number;
  y?: number;
  width?: number;
  height?: number;
}
```

**Result:** `TileResult`

**Example:**
```json
// Command
{ "id": "3", "type": "update-tile", "params": { "tileId": "til123", "hidden": true } }

// Response
{ "id": "3", "success": true, "data": { "id": "til123", "sceneId": "scn123", "hidden": true, "...": "..." } }
```

---

#### delete-tile

Delete a tile.

**Params:**
```typescript
interface DeleteTileParams {
  sceneId?: string | null;
  tileId: string;
}
```

**Result:**
```typescript
interface DeleteTileResult {
  deleted: true;
  tileId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "delete-tile", "params": { "tileId": "til123" } }

// Response
{ "id": "4", "success": true, "data": { "deleted": true, "tileId": "til123", "sceneId": "scn123" } }
```

---

### Drawings

Drawings of a scene (Foundry 12+; older cores answer `Drawing commands require Foundry 12 or newer`). `sceneId` is optional: absent, `null` or `''` means the active scene. Out-of-range values are rejected, not clamped. Drawing ids are 16-character document ids.

```typescript
type DrawingShapeType = 'rectangle' | 'ellipse' | 'polygon';   // a freehand line is a polygon with bezierFactor > 0
type DrawingFillType = 'none' | 'solid' | 'pattern';           // pattern tiles fill.texture over the shape

interface DrawingSummary {
  id: string;
  name?: string | null;          // Foundry 14+
  authorId: string | null;       // owning user
  x: number; y: number;          // top-left of the bounding box, pixels
  shape: {
    type: DrawingShapeType | null;  // null = a shape the canvas does not draw
    width: number; height: number;  // bounding box, whole pixels (extent of the points for a polygon)
    points: number[];               // polygon vertices relative to (x, y), flat [x0, y0, x1, y1, …]; empty otherwise
  };
  elevation: number;             // distance units
  sort: number;                  // integer stacking order; higher on top
  rotation: number;              // degrees clockwise, normalized into 0–360
  bezierFactor: number;          // polygon smoothing 0–0.5 (0 = straight)
  fill: { type: DrawingFillType; color: string; alpha: number; texture: string | null };   // color #rrggbb, alpha 0–1
  stroke: { width: number; color: string; alpha: number };   // width in whole pixels, 0 = no outline
  text: {
    content: string | null;      // centered in the shape, wrapped at its width; null = no text
    fontFamily: string | null;   // null = core default font
    fontSize: number;            // integer 8–256
    color: string;               // #rrggbb
    alpha: number;               // 0–1
  };
  hidden: boolean;               // GM only
  locked: boolean;
  interface: boolean;            // drawn on the interface layer, above the scene and its lighting
  levels?: string[];             // scene level ids; empty = every level. Foundry 14+
}

interface DrawingResult extends DrawingSummary { sceneId: string }

// What a caller may set; nested objects are partial
interface DrawingAttributes {
  elevation?: number; sort?: number; rotation?: number; bezierFactor?: number;
  fill?: { type?: DrawingFillType; color?: string; alpha?: number; texture?: string | null };  // texture: null removes the pattern image
  stroke?: { width?: number; color?: string; alpha?: number };
  text?: { content?: string | null; fontFamily?: string | null; fontSize?: number; color?: string; alpha?: number };  // content null or '' removes the text; fontFamily null = default font
  hidden?: boolean; locked?: boolean; interface?: boolean;
  name?: string | null;          // Foundry 14+ only; null removes it
  levels?: string[];             // Foundry 14+ only; replaces the levels, [] = every level
}

type DrawingShapeInput =
  | { type: 'rectangle' | 'ellipse'; width: number; height: number }   // pixels, ≥ 1
  | { type: 'polygon'; points: number[] };                              // flat list, at least 4 numbers, even count
```

Polygon points are relative to (x, y); the module normalizes them like the core's drawing tools do: the bounding box moves to start at (0, 0), x / y shift by the same amount, and width / height become the extent of the points.

Errors: `Drawing not found: <id>`, `Failed to create drawing`, `User not found: <id>`, `Drawing names require Foundry 14 or newer`, `Drawing levels require Foundry 14 or newer`; shape errors such as `A polygon needs points`, `Only a polygon takes points`, `A rectangle needs a width and a height`, `A polygon's width and height follow its points; set points instead`.

---

#### get-drawings

List the drawings of a scene.

**Params:**
```typescript
interface GetDrawingsParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetDrawingsResult {
  sceneId: string;
  drawings: DrawingSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-drawings", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "drawings": [{ "id": "drw1234567890abc", "authorId": "usr123", "x": 300, "y": 200, "shape": { "type": "rectangle", "width": 400, "height": 80, "points": [] }, "elevation": 0, "sort": 0, "rotation": 0, "bezierFactor": 0, "fill": { "type": "none", "color": "#ffffff", "alpha": 0.5, "texture": null }, "stroke": { "width": 0, "color": "#ffffff", "alpha": 1 }, "text": { "content": "Tavern", "fontFamily": null, "fontSize": 48, "color": "#ffffff", "alpha": 1 }, "hidden": false, "locked": false, "interface": false }] } }
```

---

#### create-drawing

Create a drawing. It must show something (visible text, a fill or an outline) on a shape larger than its outline, otherwise it is refused. Omitted attributes take the core defaults: an 8 px outline and the fill / outline color of the author, no fill, no text; without `sort` the drawing goes on top.

**Text label recipe:** a text label on the map is a rectangle with no outline and a text, e.g. `shape: { type: "rectangle", width: 400, height: 80 }`, `stroke: { width: 0 }`, `text: { content: "Tavern", fontSize: 48 }`.

**Params:**
```typescript
interface CreateDrawingParams extends DrawingAttributes {
  sceneId?: string | null;
  x: number;
  y: number;
  shape: DrawingShapeInput;
  authorId?: string;   // owning user; defaults to the current (GM) user
}
```

**Result:** `DrawingResult`

**Example:**
```json
// Command
{ "id": "2", "type": "create-drawing", "params": { "x": 300, "y": 200, "shape": { "type": "rectangle", "width": 400, "height": 80 }, "stroke": { "width": 0 }, "text": { "content": "Tavern", "fontSize": 48 } } }

// Response
{ "id": "2", "success": true, "data": { "id": "drw1234567890abc", "sceneId": "scn123", "x": 300, "y": 200, "...": "..." } }
```

---

#### update-drawing

Change a drawing; only the given attributes change.

**Params:**
```typescript
interface UpdateDrawingParams extends DrawingAttributes {
  sceneId?: string | null;
  drawingId: string;
  x?: number;
  y?: number;
  // Partial: an omitted key keeps its value. A rectangle or ellipse takes width / height; a polygon takes points
  // (normalized as on create, which moves x / y). Turning a drawing into a polygon needs points.
  shape?: { type?: DrawingShapeType; width?: number; height?: number; points?: number[] };
}
```

**Result:** `DrawingResult`

**Example:**
```json
// Command
{ "id": "3", "type": "update-drawing", "params": { "drawingId": "drw1234567890abc", "text": { "content": "The Rusty Tankard" } } }

// Response
{ "id": "3", "success": true, "data": { "id": "drw1234567890abc", "sceneId": "scn123", "...": "..." } }
```

---

#### delete-drawing

Delete a drawing.

**Params:**
```typescript
interface DeleteDrawingParams {
  sceneId?: string | null;
  drawingId: string;
}
```

**Result:**
```typescript
interface DeleteDrawingResult {
  deleted: true;
  drawingId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "delete-drawing", "params": { "drawingId": "drw1234567890abc" } }

// Response
{ "id": "4", "success": true, "data": { "deleted": true, "drawingId": "drw1234567890abc", "sceneId": "scn123" } }
```

---

### Measured Templates

Measured templates (areas of effect) of a scene. Foundry 12–13 only: Foundry 14 merged measured templates into regions, so these commands are refused there (`Measured templates are not available in Foundry 14 or newer; use regions`; older than 12: `Measured template commands require Foundry 12 or newer`). Use the Regions commands on 14. `sceneId` is optional: absent, `null` or `''` means the active scene.

```typescript
type MeasuredTemplateType = 'circle' | 'cone' | 'rectangle' | 'ray';

interface MeasuredTemplateSummary {
  id: string;
  authorId: string | null;     // owning user
  type: MeasuredTemplateType;
  x: number; y: number;        // origin in whole pixels: circle center, cone apex, ray start, a rectangle corner
  elevation: number;           // distance units
  sort: number;                // integer stacking order; higher on top
  distance: number;            // ≥ 0: circle radius, cone / ray length, rectangle diagonal
  direction: number;           // degrees, 0 = east, clockwise, normalized into 0–360 (rectangle: angle of its diagonal)
  angle: number;               // cone opening 0–360; ignored by other types
  width: number;               // ray width in distance units; ignored by other types
  borderColor: string;         // #rrggbb
  fillColor: string;           // #rrggbb
  texture: string | null;      // image or video path / URL shown inside the area
  hidden: boolean;             // GM only
}

interface MeasuredTemplateResult extends MeasuredTemplateSummary { sceneId: string }

interface MeasuredTemplateAttributes {
  elevation?: number; sort?: number; direction?: number; angle?: number; width?: number;
  borderColor?: string; fillColor?: string;
  texture?: string | null;     // null removes the image
  hidden?: boolean;
}
```

Errors: `Template not found: <id>`, `Failed to create template`, `User not found: <id>`.

---

#### get-templates

List the measured templates of a scene.

**Params:**
```typescript
interface GetTemplatesParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetTemplatesResult {
  sceneId: string;
  templates: MeasuredTemplateSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-templates", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "templates": [{ "id": "tpl123", "authorId": "usr123", "type": "circle", "x": 1000, "y": 700, "elevation": 0, "sort": 0, "distance": 20, "direction": 0, "angle": 90, "width": 5, "borderColor": "#000000", "fillColor": "#ff0000", "texture": null, "hidden": false }] } }
```

---

#### create-template

Place a measured template. Omitted attributes follow the core's template tools: a cone opens at `CONFIG.MeasuredTemplate.defaults.angle` (53.13 degrees unless the game system changes it), a ray is `defaults.width` grid squares wide, the fill takes the author's color, the border is black, and without `sort` the template goes on top.

**Params:**
```typescript
interface CreateTemplateParams extends MeasuredTemplateAttributes {
  sceneId?: string | null;
  type: MeasuredTemplateType;
  x: number;
  y: number;
  distance: number;    // distance units, > 0
  authorId?: string;   // owning user; defaults to the current (GM) user
}
```

**Result:** `MeasuredTemplateResult`

**Example:**
```json
// Command
{ "id": "2", "type": "create-template", "params": { "type": "circle", "x": 1000, "y": 700, "distance": 20, "fillColor": "#ff0000" } }

// Response
{ "id": "2", "success": true, "data": { "id": "tpl123", "sceneId": "scn123", "type": "circle", "distance": 20, "...": "..." } }
```

---

#### update-template

Change a measured template; only the given attributes change.

**Params:**
```typescript
interface UpdateTemplateParams extends MeasuredTemplateAttributes {
  sceneId?: string | null;
  templateId: string;
  type?: MeasuredTemplateType;
  x?: number;
  y?: number;
  distance?: number;
}
```

**Result:** `MeasuredTemplateResult`

**Example:**
```json
// Command
{ "id": "3", "type": "update-template", "params": { "templateId": "tpl123", "distance": 30 } }

// Response
{ "id": "3", "success": true, "data": { "id": "tpl123", "sceneId": "scn123", "distance": 30, "...": "..." } }
```

---

#### delete-template

Delete a measured template.

**Params:**
```typescript
interface DeleteTemplateParams {
  sceneId?: string | null;
  templateId: string;
}
```

**Result:**
```typescript
interface DeleteTemplateResult {
  deleted: true;
  templateId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "delete-template", "params": { "templateId": "tpl123" } }

// Response
{ "id": "4", "success": true, "data": { "deleted": true, "templateId": "tpl123", "sceneId": "scn123" } }
```

---

### Regions

Scene regions and their behaviors (Foundry 12+; v11 answers `Regions require Foundry 12 or newer`). `sceneId` is optional everywhere: absent, `null` or `''` means the active scene. Wrong types, values outside an enum and out-of-range numbers are rejected; unknown keys are ignored. Fields marked "Foundry 14+" are refused on older cores (`Region … requires Foundry 14 or newer`) and omitted from their results.

Errors: `Region not found: <id>`, `Failed to create region`, `Region behavior not found: <id>`, `Failed to create region behavior`, `Token not found: <id>`, `Level not found: <id>`, `Macro not found: <uuid>`, `Region behavior type '<type>' is not registered in this world (registered: …)`.

#### Shapes

Lengths are pixels, rotations degrees clockwise (normalized into 0–360). Optional fields have the documented defaults and are always present in results.

```typescript
interface RegionPoint { x: number; y: number }
interface RegionGridCell { row: number; column: number }   // integer grid offsets

interface RegionShapeBase {
  hole?: boolean;   // cuts this shape out of the shapes listed before it; default false
}

interface RegionRectangleShape extends RegionShapeBase {
  type: 'rectangle';
  x: number; y: number;
  width: number; height: number;   // > 0
  rotation?: number;               // default 0
  anchorX?: number;                // where (x, y) sits as a fraction of the width, 0 = left edge. Foundry 14+
  anchorY?: number;                // as anchorX, of the height. Foundry 14+
  gridBased?: boolean;             // snapped to the covered grid spaces; default false. Foundry 14+
}
interface RegionCircleShape extends RegionShapeBase {
  type: 'circle'; x: number; y: number; radius: number;   // radius > 0
  gridBased?: boolean;             // Foundry 14+
}
interface RegionEllipseShape extends RegionShapeBase {
  type: 'ellipse'; x: number; y: number; radiusX: number; radiusY: number;   // > 0
  rotation?: number; gridBased?: boolean;   // gridBased: Foundry 14+
}
interface RegionPolygonShape extends RegionShapeBase {
  type: 'polygon';
  points: RegionPoint[];           // at least 3
  origin?: RegionPoint | null;     // null = derived by the core. Foundry 14+
}

// Foundry 14+ shapes
interface RegionConeShape extends RegionShapeBase {
  type: 'cone'; x: number; y: number;   // x, y = apex
  radius: number;                       // > 0
  angle: number;                        // > 0 and ≤ 360, limited by curvature
  rotation?: number;                    // axis direction, default 0
  curvature?: 'round' | 'flat' | 'semicircle';   // default round; flat ≤ 90°, semicircle ≤ 180°, round ≤ 360°
  gridBased?: boolean;
}
interface RegionRingShape extends RegionShapeBase {   // a band around the circle of radius
  type: 'ring'; x: number; y: number;
  radius: number;        // > 0
  innerWidth: number;    // ≥ 0, inwards from radius
  outerWidth: number;    // ≥ 0, outwards from radius
  gridBased?: boolean;
}
interface RegionLineShape extends RegionShapeBase {   // a ray from (x, y)
  type: 'line'; x: number; y: number; length: number; width: number;   // > 0
  rotation?: number; gridBased?: boolean;
}
interface RegionTokenShape extends RegionShapeBase {  // a token footprint
  type: 'token';
  x: number; y: number;            // top-left corner, whole pixels
  width: number; height: number;   // grid spaces, > 0
  shape: 'ellipse-1' | 'ellipse-2' | 'trapezoid-1' | 'trapezoid-2' | 'rectangle-1' | 'rectangle-2';
}
interface RegionGridShape extends RegionShapeBase {   // a set of grid spaces
  type: 'grid'; cells: RegionGridCell[];
  origin?: RegionPoint | null;     // null = derived by the core
}
interface RegionEmanationShape extends RegionShapeBase {   // everything within radius of base
  type: 'emanation';
  base: RegionRectangleShape | RegionCircleShape | RegionEllipseShape | RegionConeShape
      | RegionLineShape | RegionPolygonShape | RegionTokenShape | RegionGridShape;
  radius: number;        // ≥ 0
  gridBased?: boolean;
}

type RegionShape =
  | RegionRectangleShape | RegionCircleShape | RegionEllipseShape | RegionPolygonShape
  | RegionConeShape | RegionRingShape | RegionLineShape | RegionTokenShape | RegionGridShape | RegionEmanationShape;
```

On Foundry 12–13 only `rectangle`, `circle`, `ellipse` and `polygon` exist (without the Foundry 14+ options).

#### Region document

```typescript
type RegionVisibility = 'layer' | 'gamemaster' | 'always' | 'observer' | 'layer-unlocked';
// layer: only on the Regions layer; gamemaster: always for GMs; always: everyone;
// observer (users with Observer permission) and layer-unlocked (on the layer while unlocked): Foundry 14+
type RegionHighlightMode = 'shapes' | 'coverage';                      // true shapes or covered grid spaces. Foundry 14+
type RegionRestrictionType = 'light' | 'darkness' | 'sight' | 'sound' | 'move';   // Foundry 14+

interface RegionBase {
  id: string;
  name: string;
  color: string;                                       // #rrggbb
  shapes: RegionShape[];
  elevation: {
    bottom: number | null;                             // null = unbounded below
    top: number | null;                                // null = unbounded above; never below bottom
    topInclusive?: boolean;                            // top itself is inside. Foundry 14+ (older cores always include it)
  };
  visibility: RegionVisibility | null;                 // null = code unknown to the module
  locked: boolean;
  levelIds?: string[];                                 // scene level ids; empty = every level. Foundry 14+
  restriction?: { enabled: boolean; type: RegionRestrictionType; priority: number };   // wall restriction; priority integer ≥ 0. Foundry 14+
  attachedTokenId?: string | null;                     // token the region moves with. Foundry 14+
  highlightMode?: RegionHighlightMode;                 // Foundry 14+
  displayMeasurements?: boolean;                       // Foundry 14+
  hidden?: boolean;                                    // hidden from players. Foundry 14+
}

interface RegionBehaviorSummary {
  id: string;
  name: string;
  type: string;       // core id (teleportToken, …) or "<package>.<name>" of a system / module type
  disabled: boolean;
}
interface RegionBehaviorDetail extends RegionBehaviorSummary { config: RegionBehaviorConfig }

interface RegionSummary extends RegionBase { behaviors: RegionBehaviorSummary[] }
interface RegionDetail extends RegionBase { behaviors: RegionBehaviorDetail[] }
interface RegionResult extends RegionDetail { sceneId: string }

// What a caller may set on a region (Foundry 14+ fields are refused on older cores)
interface RegionAttributes {
  color?: string;                                      // #rrggbb
  shapes?: RegionShape[];                              // replaces all shapes
  elevation?: { bottom?: number | null; top?: number | null; topInclusive?: boolean };   // partial on update; null = unbounded
  visibility?: RegionVisibility;
  locked?: boolean;
  levelIds?: string[];                                 // must name levels of the scene
  restriction?: { enabled?: boolean; type?: RegionRestrictionType; priority?: number };  // partial on update
  attachedTokenId?: string | null;                     // must name a token of the scene; null detaches
  highlightMode?: RegionHighlightMode;
  displayMeasurements?: boolean;
  hidden?: boolean;
}
```

#### Behavior types and configs

Core behavior types (Foundry 13 and 14; the last three are Foundry 14+): `adjustDarknessLevel`, `displayScrollingText`, `executeMacro`, `executeScript`, `modifyMovementCost`, `pauseGame`, `suppressWeather`, `teleportToken`, `toggleBehavior`, `applyActiveEffect`, `changeLevel`, `defineSurface`. Systems and modules may register more; a type must be registered in the running world. The registered list comes from `game.documentTypes`, so it differs per generation; an unregistered type is refused with the list.

`config` is the type's settings. Core types are validated field by field: on create omitted fields take the core defaults, on update omitted fields are kept, and a type change starts from the defaults. `suppressWeather` has no settings (`{}`). A type registered by a game system or module takes an opaque object (its stored `system` data) validated by the core.

```typescript
type RegionEventName =
  | 'regionBoundary' | 'regionAnimation' | 'behaviorActivated' | 'behaviorDeactivated' | 'behaviorViewed' | 'behaviorUnviewed'
  | 'tokenEnter' | 'tokenExit' | 'tokenMoveIn' | 'tokenMoveOut' | 'tokenMoveWithin' | 'tokenAnimateIn' | 'tokenAnimateOut'
  | 'tokenTurnStart' | 'tokenTurnEnd' | 'tokenRoundStart' | 'tokenRoundEnd';   // regionAnimation: Foundry 14+; events the world lacks are refused

interface RegionAdjustDarknessLevelConfig {
  mode: 'override' | 'brighten' | 'darken';   // override sets darkness to modifier; brighten / darken scale it; default override
  modifier: number;                           // 0–1, default 0
}
interface RegionDisplayScrollingTextConfig {
  events: RegionEventName[];                  // subset of tokenAnimateIn, tokenAnimateOut, tokenTurnStart, tokenTurnEnd, tokenRoundStart, tokenRoundEnd
  text: string;
  color: string;                              // #rrggbb, default #ffffff
  visibility: 'gamemaster' | 'observer' | 'anyone';   // default anyone
  once: boolean;                              // disable after firing once
}
interface RegionExecuteMacroConfig {
  events: RegionEventName[];
  macroUuid: string | null;                   // Macro UUID (world or compendium); null = none
  everyone: boolean;                          // run on every client, not only the triggering user's
}
interface RegionExecuteScriptConfig {
  events: RegionEventName[];
  source: string;                             // body of an async function; must compile
}
interface RegionModifyMovementCostConfig {
  // per movement action that has its own terrain difficulty (walk, fly, swim, burrow, … as the world configures them):
  // 0–5 in steps of 0.25; null = impassable for that action. Partial on update; unknown actions are refused
  difficulties: Record<string, number | null>;
}
interface RegionPauseGameConfig { once: boolean }
interface RegionTeleportTokenConfig {
  destinationUuids: string[];                 // absolute UUIDs of destination Regions; Foundry 13 and older keep at most one
  choice: boolean;                            // let the moving user choose whether to teleport
  placement?: 'random' | 'center' | 'relative';   // Foundry 14+, default random
  snap?: boolean;                             // Foundry 14+, default true
  revealed?: boolean;                         // Foundry 14+
  dialog?: { revealed: string | null; unrevealed: string | null };   // Foundry 14+; null = default text; partial on update
  transition?: { type: string | null; duration: number };            // Foundry 14+; type a key of CONFIG.Canvas.sceneTransitions or null; duration ms, integer 500–10000 in steps of 100; partial on update
}
interface RegionToggleBehaviorConfig {
  events: RegionEventName[];                  // subset of tokenEnter, tokenExit, tokenMoveIn, tokenMoveOut, tokenTurnStart, tokenTurnEnd, tokenRoundStart, tokenRoundEnd
  enableUuids: string[];                      // absolute UUIDs of RegionBehaviors to enable
  disableUuids: string[];                     // to disable; disjoint from enableUuids
}
interface RegionApplyActiveEffectConfig { effectUuids: string[] }     // Foundry 14+; effects applied while a token is inside
interface RegionChangeLevelConfig { movementActions: string[] }       // Foundry 14+; ids of CONFIG.Token.movement.actions except displace
interface RegionDefineSurfaceConfig {                                 // Foundry 14+
  placement: 'bottom' | 'top' | 'both';       // default bottom
  light: boolean; move: boolean; sight: boolean; sound: boolean;
  occlusion: boolean; exposure: boolean; culling: boolean;
}

type RegionBehaviorConfig =
  | RegionAdjustDarknessLevelConfig | RegionDisplayScrollingTextConfig | RegionExecuteMacroConfig
  | RegionExecuteScriptConfig | RegionModifyMovementCostConfig | RegionPauseGameConfig
  | RegionTeleportTokenConfig | RegionToggleBehaviorConfig | RegionApplyActiveEffectConfig
  | RegionChangeLevelConfig | RegionDefineSurfaceConfig | Record<string, unknown>;
```

**Script opt-in rules.** Both script-carrying behaviors share the module setting **Allow Script Macros** (read on every check):
- `executeScript` runs JavaScript in the clients. Creating one, changing one (including its config) or turning another behavior into one is refused while the setting is off: `Script macros are disabled. Enable "Allow Script Macros" in module settings to manage executeScript region behaviors via API.` `source` must compile.
- `executeMacro` runs a Macro on token events. A new or changed `macroUuid` must resolve to a Macro (`Macro not found: <uuid>`), and if it is a script macro and the setting is off the command is refused: `Script macros are disabled. Enable "Allow Script Macros" in module settings to manage script-type macros via API.` An unchanged target (a name or `disabled` edit) is not checked again.

---

#### get-regions

List the regions of a scene with their behaviors in summary form (no `config`).

**Params:**
```typescript
interface GetRegionsParams {
  sceneId?: string | null;
}
```

**Result:**
```typescript
interface GetRegionsResult {
  sceneId: string;
  regions: RegionSummary[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-regions", "params": {} }

// Response
{ "id": "1", "success": true, "data": { "sceneId": "scn123", "regions": [{ "id": "reg123", "name": "Trap", "color": "#ff0000", "shapes": [{ "type": "rectangle", "x": 400, "y": 400, "width": 200, "height": 200, "rotation": 0, "hole": false }], "elevation": { "bottom": null, "top": null }, "visibility": "layer", "locked": false, "behaviors": [{ "id": "bhv123", "name": "", "type": "pauseGame", "disabled": false }] }] } }
```

---

#### get-region

Get one region with the full configuration of every behavior.

**Params:**
```typescript
interface GetRegionParams {
  sceneId?: string | null;
  regionId: string;
}
```

**Result:** `RegionResult`

**Example:**
```json
// Command
{ "id": "2", "type": "get-region", "params": { "regionId": "reg123" } }

// Response
{ "id": "2", "success": true, "data": { "id": "reg123", "sceneId": "scn123", "name": "Trap", "behaviors": [{ "id": "bhv123", "name": "", "type": "pauseGame", "disabled": false, "config": { "events": [], "once": true } }], "...": "..." } }
```

---

#### create-region

Create a region. Behaviors are added separately with `create-region-behavior`.

**Params:**
```typescript
interface CreateRegionParams extends RegionAttributes {
  sceneId?: string | null;
  name: string;   // non-blank
}
```

**Result:** `RegionResult`

**Example:**
```json
// Command
{ "id": "3", "type": "create-region", "params": { "name": "Trap", "color": "#ff0000", "shapes": [{ "type": "rectangle", "x": 400, "y": 400, "width": 200, "height": 200 }] } }

// Response
{ "id": "3", "success": true, "data": { "id": "reg123", "sceneId": "scn123", "name": "Trap", "behaviors": [], "...": "..." } }
```

---

#### update-region

Change a region; only the given attributes change (`shapes` replaces all shapes, `elevation` and `restriction` are partial).

**Params:**
```typescript
interface UpdateRegionParams extends RegionAttributes {
  sceneId?: string | null;
  regionId: string;
  name?: string;   // non-blank
}
```

**Result:** `RegionResult`

**Example:**
```json
// Command
{ "id": "4", "type": "update-region", "params": { "regionId": "reg123", "elevation": { "bottom": 0, "top": 10 } } }

// Response
{ "id": "4", "success": true, "data": { "id": "reg123", "sceneId": "scn123", "elevation": { "bottom": 0, "top": 10 }, "...": "..." } }
```

---

#### delete-region

Delete a region together with its behaviors.

**Params:**
```typescript
interface DeleteRegionParams {
  sceneId?: string | null;
  regionId: string;
}
```

**Result:**
```typescript
interface DeleteRegionResult {
  deleted: true;
  regionId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "delete-region", "params": { "regionId": "reg123" } }

// Response
{ "id": "5", "success": true, "data": { "deleted": true, "regionId": "reg123", "sceneId": "scn123" } }
```

---

#### create-region-behavior

Add a behavior to a region. `type` must be registered in the world. `executeScript` and script-macro `executeMacro` behaviors follow the script opt-in rules above.

**Params:**
```typescript
interface CreateRegionBehaviorParams {
  sceneId?: string | null;
  regionId: string;
  type: string;                    // core type or "<package>.<name>"
  name?: string;                   // default ''
  disabled?: boolean;
  config?: RegionBehaviorConfig;   // omitted fields take the core defaults
}
```

**Result:**
```typescript
interface RegionBehaviorResult extends RegionBehaviorDetail {
  sceneId: string;
  regionId: string;
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "create-region-behavior", "params": { "regionId": "reg123", "type": "displayScrollingText", "config": { "events": ["tokenEnter"], "text": "Click!", "color": "#ff0000" } } }

// Response
{ "id": "6", "success": true, "data": { "id": "bhv456", "sceneId": "scn123", "regionId": "reg123", "name": "", "type": "displayScrollingText", "disabled": false, "config": { "events": ["tokenEnter"], "text": "Click!", "color": "#ff0000", "visibility": "anyone", "once": false } } }
```

---

#### update-region-behavior

Change a behavior. Changing `type` replaces the whole config (omitted fields take the new type's defaults); otherwise omitted config fields are kept.

**Params:**
```typescript
interface UpdateRegionBehaviorParams {
  sceneId?: string | null;
  regionId: string;
  behaviorId: string;
  type?: string;
  name?: string;
  disabled?: boolean;
  config?: RegionBehaviorConfig;
}
```

**Result:** `RegionBehaviorResult`

**Example:**
```json
// Command
{ "id": "7", "type": "update-region-behavior", "params": { "regionId": "reg123", "behaviorId": "bhv456", "disabled": true } }

// Response
{ "id": "7", "success": true, "data": { "id": "bhv456", "sceneId": "scn123", "regionId": "reg123", "disabled": true, "...": "..." } }
```

---

#### delete-region-behavior

Remove a behavior from a region.

**Params:**
```typescript
interface DeleteRegionBehaviorParams {
  sceneId?: string | null;
  regionId: string;
  behaviorId: string;
}
```

**Result:**
```typescript
interface DeleteRegionBehaviorResult {
  deleted: true;
  behaviorId: string;
  regionId: string;
  sceneId: string;
}
```

**Example:**
```json
// Command
{ "id": "8", "type": "delete-region-behavior", "params": { "regionId": "reg123", "behaviorId": "bhv456" } }

// Response
{ "id": "8", "success": true, "data": { "deleted": true, "behaviorId": "bhv456", "regionId": "reg123", "sceneId": "scn123" } }
```

---

#### get-region-tokens

List the tokens the core records as inside a region (each token's `_regions`). The core refreshes that record asynchronously after a token moves or the region changes, so a change made a moment ago may not show yet.

**Params:**
```typescript
interface GetRegionTokensParams {
  sceneId?: string | null;
  regionId: string;
}
```

**Result:**
```typescript
interface GetRegionTokensResult {
  sceneId: string;
  regionId: string;
  tokens: { id: string; name: string }[];
}
```

**Example:**
```json
// Command
{ "id": "9", "type": "get-region-tokens", "params": { "regionId": "reg123" } }

// Response
{ "id": "9", "success": true, "data": { "sceneId": "scn123", "regionId": "reg123", "tokens": [{ "id": "tok123", "name": "Goblin" }] } }
```

---

#### test-region-point

Test whether a point is inside a region's shapes and elevation range (`RegionDocument#testPoint`). On Foundry 14 a wall-restricted region whose clipped shape no GM client has computed yet is refused (`Region <id> is restricted by walls and its shape has not been computed yet; …`); `Region point tests are not available in this Foundry client` when the client lacks the API.

**Params:**
```typescript
interface TestRegionPointParams {
  sceneId?: string | null;
  regionId: string;
  x: number;           // pixels
  y: number;
  elevation?: number;  // distance units, default 0
}
```

**Result:**
```typescript
interface TestRegionPointResult {
  sceneId: string;
  regionId: string;
  x: number;
  y: number;
  elevation: number;
  inside: boolean;
}
```

**Example:**
```json
// Command
{ "id": "10", "type": "test-region-point", "params": { "regionId": "reg123", "x": 450, "y": 450 } }

// Response
{ "id": "10", "success": true, "data": { "sceneId": "scn123", "regionId": "reg123", "x": 450, "y": 450, "elevation": 0, "inside": true } }
```

---

### Cards

Card stacks are the core `Cards` documents: decks, hands and piles. A deck holds the cards; a hand or a pile receives cards drawn or dealt from a deck. Card operations (`shuffle-cards`, `deal-cards`, `draw-cards`, `pass-cards`, `play-card`, `discard-card`, `recall-cards`) post the core's chat notification unless `chatNotification: false`. Data that automation modules would run as code (in `system` or `flags` of a card) needs **Allow Script Macros** like every other write.

**Shared shapes:**
```typescript
type CardStackType = 'deck' | 'hand' | 'pile';
type CardDrawMode = 'top' | 'bottom' | 'random';   // From the top of the stack (lowest sort), from the bottom, or at random

interface CardFaceSummary {
  name: string | null;
  text: string;                       // HTML
  img: string | null;
}

interface CardSummary {
  id: string;
  name: string;                       // The card's own name, also while it lies face down
  description: string;
  type: string;                       // "base", or a card type the game system defines
  suit: string;
  value: number | null;
  faces: CardFaceSummary[];
  face: number | null;                // Index of the face shown; null when the card lies face down
  faceUp: boolean;
  back: CardFaceSummary;
  img: string;                        // The image shown now
  drawn: boolean;                     // In a deck: the card is out, in a hand or a pile
  originId: string | null;            // The stack the card came from and goes back to on a recall
  sort: number;                       // Integer; a lower value lies nearer the top
  system: Record<string, unknown>;    // Opaque game-system data
  flags: Record<string, unknown>;
}

interface CardStackSummary {
  id: string;
  uuid: string;
  name: string;
  type: string;                       // "deck", "hand" or "pile", or a type the game system defines
  img: string | null;
  folderId: string | null;
  folderName: string | null;
  ownerIds: string[];                 // Users with owner permission on the stack
  cardCount: number;                  // Every card in the stack, a deck's cards that are out included
  availableCount: number;             // Cards that can be dealt or drawn from it
  drawnCount: number | null;          // A deck's cards that are out in hands or piles; null for a hand or a pile
}

interface CardStackDetails extends CardStackSummary {
  description: string;
  cards: CardSummary[];               // Top first (ascending sort)
}

// A face or the back of a card. Absent fields take the core defaults; null clears a field.
interface CardFaceInput {
  name?: string | null;
  text?: string | null;               // HTML
  img?: string | null;
}

interface CardResult {
  stackId: string;
  card: CardSummary;
}

interface CardMoveSummary {
  cardId: string;
  name: string;
  fromStackId: string | null;         // Null when no stack held the card before
  toStackId: string | null;           // Null when no stack holds it now
}

// What an operation moved, read from the stacks as the core left them, and the counts of every stack involved.
interface CardOperationResult {
  moved: CardMoveSummary[];
  stacks: CardStackSummary[];
}

// Options of every card operation
interface CardMoveOptions {
  faceDown?: boolean;                 // true lays the cards face down, false turns them face up on their first face; absent keeps each card's face
  chatNotification?: boolean;         // Post the core's chat notification of the action. Default true
}
```

---

#### get-card-stacks

List the card stacks of the world, optionally of one type.

**Params:** `{ type?: CardStackType }`

**Result:** `{ cardStacks: CardStackSummary[] }`

**Example:**
```json
// Command
{ "id": "1", "type": "get-card-stacks", "params": { "type": "deck" } }

// Response
{ "id": "1", "success": true, "data": { "cardStacks": [{ "id": "stk1", "uuid": "Cards.stk1", "name": "Deck of Many Things", "type": "deck", "img": null, "folderId": null, "folderName": null, "ownerIds": [], "cardCount": 22, "availableCount": 22, "drawnCount": 0 }] } }
```

---

#### get-card-stack

Read one stack with all its cards.

**Params:** `{ stackId: string }`

**Result:** `CardStackDetails`

**Example:**
```json
// Command
{ "id": "2", "type": "get-card-stack", "params": { "stackId": "stk1" } }
```

---

#### create-card-stack

Create a stack, empty or filled from a core preset. `type` is required unless `preset` is given. An unknown preset fails with `Unknown card preset: <preset>; available presets: ...`; a preset of another type with `Card preset <preset> makes a <type>, not a <type>`.

**Params:**
```typescript
interface CreateCardStackParams {
  name: string;
  type?: CardStackType;               // Required unless preset is given; then it defaults to the preset's type and must match it
  preset?: string;                    // A core preset (CONFIG.Cards.presets): "pokerDark" or "pokerLight" (a standard 52-card deck), or a preset a module adds. The other params override the preset's name, image and description
  description?: string;
  img?: string;
  folderId?: string | null;           // A folder of card stacks; absent, null or '' = the directory root
}
```

**Result:** `CardStackDetails`

**Example:**
```json
// Command
{ "id": "3", "type": "create-card-stack", "params": { "name": "Poker Deck", "preset": "pokerLight" } }
```

---

#### update-card-stack

Rename, re-describe, re-image or move a stack.

**Params:**
```typescript
interface UpdateCardStackParams {
  stackId: string;
  name?: string;
  description?: string | null;        // null clears it
  img?: string;
  folderId?: string | null;           // null or '' moves the stack to the directory root
}
```

**Result:** `CardStackDetails`

**Example:**
```json
// Command
{ "id": "4", "type": "update-card-stack", "params": { "stackId": "stk1", "name": "Fate Deck" } }
```

---

#### delete-card-stack

Delete a stack. The core first recalls the stack's cards (a hand's cards back to their decks, a deck's cards out of hands and piles) and posts that in chat.

**Params:**
```typescript
interface DeleteCardStackParams {
  stackId: string;
  chatNotification?: boolean;         // false skips the recall message: Foundry 14+ only, refused on older cores (`Deleting a card stack without a chat notification requires Foundry 14 or newer`). Default true
}
```

**Result:**
```typescript
interface DeleteCardStackResult {
  deleted: true;
  stackId: string;
  moved: CardMoveSummary[];           // What the recall moved
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "delete-card-stack", "params": { "stackId": "stk1" } }

// Response
{ "id": "5", "success": true, "data": { "deleted": true, "stackId": "stk1", "moved": [] } }
```

---

#### create-card

Add a card to a stack. A card type the game system does not define fails with `Unknown card type: <type>; available types: ...`.

**Params:**
```typescript
interface CreateCardParams {
  stackId: string;
  name: string;
  type?: string;                      // Default "base"; else a card type the game system defines
  description?: string;
  suit?: string;
  value?: number | null;
  faces?: CardFaceInput[];            // Default: one face with the core's default image
  face?: number | null;               // Index of the face shown, or null for face down. Default 0 when the card has a face, else null
  back?: CardFaceInput;
  sort?: number;                      // Integer. Default 0
  system?: Record<string, unknown>;
  flags?: Record<string, unknown>;
}
```

**Result:** `CardResult`

**Example:**
```json
// Command
{ "id": "6", "type": "create-card", "params": { "stackId": "stk1", "name": "The Fool", "suit": "major", "value": 0 } }
```

---

#### update-card

Change a card. `faces` replaces the whole list; `back`, `system` and `flags` are merged into the stored objects.

**Params:**
```typescript
interface UpdateCardParams {
  stackId: string;
  cardId: string;
  name?: string;
  description?: string | null;        // null clears it
  suit?: string | null;               // null clears it
  value?: number | null;
  faces?: CardFaceInput[];            // Replaces the whole list
  face?: number | null;
  back?: CardFaceInput;               // Merged field by field into the stored back
  sort?: number;
  system?: Record<string, unknown>;   // Merged into the stored object
  flags?: Record<string, unknown>;
}
```

**Result:** `CardResult`

**Example:**
```json
// Command
{ "id": "7", "type": "update-card", "params": { "stackId": "stk1", "cardId": "crd1", "value": 1 } }
```

---

#### delete-card

Remove a card from a stack.

**Params:** `{ stackId: string, cardId: string }`

**Result:** `{ deleted: true, stackId: string, cardId: string }`

**Example:**
```json
// Command
{ "id": "8", "type": "delete-card", "params": { "stackId": "stk1", "cardId": "crd1" } }

// Response
{ "id": "8", "success": true, "data": { "deleted": true, "stackId": "stk1", "cardId": "crd1" } }
```

---

#### shuffle-cards

Shuffle a stack and reset the order of its cards.

**Params:** `{ stackId: string } & CardMoveOptions`

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "9", "type": "shuffle-cards", "params": { "stackId": "stk1", "chatNotification": false } }
```

---

#### deal-cards

Deal cards from a stack (usually a deck) to hands or piles, one card to each destination in turn. A deck cannot be a destination (`Cards can only be dealt to a hand or a pile; ... is a deck`); asking for more cards than are available fails with `Not enough cards in <stack>: N requested, M available`.

**Params:**
```typescript
interface DealCardsParams extends CardMoveOptions {
  stackId: string;                    // The stack dealt from
  toStackIds: string[];               // Hands or piles, no duplicates, at least one; each gets `count` cards
  count?: number;                     // Cards per destination, >= 1. Default 1
  drawMode?: CardDrawMode;            // Default "top"
}
```

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "10", "type": "deal-cards", "params": { "stackId": "stk1", "toStackIds": ["hnd1", "hnd2"], "count": 2 } }

// Response
{ "id": "10", "success": true, "data": { "moved": [{ "cardId": "crd1", "name": "The Fool", "fromStackId": "stk1", "toStackId": "hnd1" }], "stacks": [] } }
```

---

#### draw-cards

Make a hand or a pile draw cards from another stack (usually a deck). Only a hand or a pile can draw (`Only a hand or a pile can draw cards; ... is a deck`).

**Params:**
```typescript
interface DrawCardsParams extends CardMoveOptions {
  stackId: string;                    // The hand or pile that draws
  fromStackId: string;                // The stack drawn from
  count?: number;                     // >= 1. Default 1
  drawMode?: CardDrawMode;            // Default "top"
}
```

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "11", "type": "draw-cards", "params": { "stackId": "hnd1", "fromStackId": "stk1", "count": 3, "drawMode": "random" } }
```

---

#### pass-cards

Pass chosen cards from one stack to another. A card passed to the deck it came from goes back into it; a deck passing its own cards to another deck copies them; other cards cannot go into a deck (`Card <id> cannot go into deck ...: a deck only takes back its own cards`).

**Params:**
```typescript
interface PassCardsParams extends CardMoveOptions {
  stackId: string;
  toStackId: string;                  // Any other stack
  cardIds: string[];                  // Cards of stackId, no duplicates, at least one
}
```

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "12", "type": "pass-cards", "params": { "stackId": "hnd1", "toStackId": "hnd2", "cardIds": ["crd1"] } }
```

---

#### play-card

Play a card from a stack onto a hand or a pile. Fails with `The play moved no card: a module or the game system prevented it` when a module vetoes the move.

**Params:**
```typescript
interface PlayCardParams extends CardMoveOptions {
  stackId: string;
  cardId: string;
  toStackId: string;                  // A hand or a pile
}
```

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "13", "type": "play-card", "params": { "stackId": "hnd1", "cardId": "crd1", "toStackId": "pil1" } }
```

---

#### discard-card

Same params and result as `play-card` (`PlayCardParams`); the core words the chat message as a discard.

**Params:** `PlayCardParams`

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "14", "type": "discard-card", "params": { "stackId": "hnd1", "cardId": "crd1", "toStackId": "pil1" } }
```

---

#### recall-cards

Take cards back: a deck takes all its cards back from every stack; a hand or a pile returns its cards to their decks.

**Params:** `{ stackId: string } & CardMoveOptions`

**Result:** `CardOperationResult`

**Example:**
```json
// Command
{ "id": "15", "type": "recall-cards", "params": { "stackId": "stk1" } }
```

---

#### flip-card

Turn a card over. A face index outside the card's faces fails with `Face N is out of range: ...`; `next` on the last face or `previous` face down are refused.

**Params:**
```typescript
interface FlipCardParams {
  stackId: string;
  cardId: string;
  face?: number | null | 'next' | 'previous';  // A face index, null to lay the card face down, or "next" / "previous" to step through its faces. Absent: the core's flip, face down when a face is shown, else the first face
}
```

**Result:** `CardResult`

**Example:**
```json
// Command
{ "id": "16", "type": "flip-card", "params": { "stackId": "hnd1", "cardId": "crd1", "face": 0 } }
```

---

#### show-card

Post a card in chat.

**Params:**
```typescript
interface ShowCardParams {
  stackId: string;
  cardId: string;
  whisperTo?: string[];               // User ids to whisper to; absent or empty = a public message
}
```

**Result:** `{ stackId: string, cardId: string, messageId: string }`

**Example:**
```json
// Command
{ "id": "17", "type": "show-card", "params": { "stackId": "hnd1", "cardId": "crd1", "whisperTo": ["usr2"] } }

// Response
{ "id": "17", "success": true, "data": { "stackId": "hnd1", "cardId": "crd1", "messageId": "msg1" } }
```

---

---

### Users

Read the world's users and change their profile. Roles are restricted on purpose: the API can ban, demote or promote players, but it cannot create gamemasters or touch existing ones.

**Shared shapes:**
```typescript
type UserRoleName = 'none' | 'player' | 'trusted' | 'assistant' | 'gamemaster';   // "none" is a banned user

interface UserSummary {
  id: string;
  name: string;
  role: UserRoleName;
  isGM: boolean;                      // True for the assistant and gamemaster roles
  isSelf: boolean;                    // True for the user this module runs as: the GM whose browser hosts it
  active: boolean;                    // Connected to the world right now
  color: string | null;               // "#rrggbb"
  avatar: string | null;              // The user's own avatar, else their character's image, else the default token
  pronouns: string | null;
  character: { id: string; name: string } | null;     // The actor assigned as the user's character
  viewedScene: { id: string; name: string } | null;   // The scene the user's client shows; null for an offline user or one viewing no scene
  targetTokenIds: string[];           // Tokens the user has targeted. Tracked only on the scene this GM client views, so empty for a user looking at another scene
}

interface UserDetails extends UserSummary {
  permissions: string[];              // Names of the core permissions (CONST.USER_PERMISSIONS, e.g. "TOKEN_CREATE") the user effectively holds: role defaults with the user's overrides applied
}
```

---

#### get-users

List the users of the world.

**Params:** `{ activeOnly?: boolean }` — only users connected right now. Default `false`.

**Result:** `{ users: UserSummary[] }`

**Example:**
```json
// Command
{ "id": "1", "type": "get-users", "params": { "activeOnly": true } }

// Response
{ "id": "1", "success": true, "data": { "users": [{ "id": "usr1", "name": "Gamemaster", "role": "gamemaster", "isGM": true, "isSelf": true, "active": true, "color": "#ff6400", "avatar": null, "pronouns": null, "character": null, "viewedScene": { "id": "scn123", "name": "Tavern" }, "targetTokenIds": [] }] } }
```

---

#### get-user

Read one user with their effective permissions. Unknown id: `User not found: <id>`.

**Params:** `{ userId: string }`

**Result:** `UserDetails`

**Example:**
```json
// Command
{ "id": "2", "type": "get-user", "params": { "userId": "usr2" } }
```

---

#### update-user

Change a user's name, color, pronouns, character or role. Only the given keys change. A `characterId` that is not an actor fails with `Actor not found: <id>`.

**Role rules:**
- Only `none` (banned), `player` and `trusted` can be assigned; `assistant` and `gamemaster` are refused (`Role 'gamemaster' cannot be assigned through the API; only none, player and trusted can`).
- The role of the user this module runs as cannot be changed (`The role of the user this module runs as cannot be changed through the API`).
- The role of an assistant or gamemaster cannot be changed (`User <id> is a gamemaster; the role of an assistant or gamemaster cannot be changed through the API`).
- The core logs a connected user out when their role changes.

**Params:**
```typescript
interface UpdateUserParams {
  userId: string;
  name?: string;                      // Must not be blank
  color?: string;                     // The full "#rrggbb" form (a short "#rgb" is rejected, the core would rewrite it to a different color)
  pronouns?: string | null;           // null or '' clears the pronouns
  characterId?: string | null;        // The actor to assign as the user's character; null unassigns it
  role?: UserRoleName;                // See the role rules
}
```

**Result:** `UserDetails`

**Example:**
```json
// Command
{ "id": "3", "type": "update-user", "params": { "userId": "usr2", "role": "trusted", "characterId": "act123" } }
```

---

---

### Settings

List, read and write registered game settings (`game.settings`) of the core, the game system and modules. Safety rules:
- **The bridge's own settings are invisible.** The settings of `foundry-api-bridge` (API key, connection URLs, the script macro switch) are not listed and cannot be read or written (`The settings of 'foundry-api-bridge' belong to the API bridge itself and cannot be read or changed through the API`).
- **Credentials are refused.** A setting whose key contains `apikey`, `secret`, `password`, `passwd`, `credential`, `accesstoken`, `authtoken` or `privatekey` (case and separators ignored), or whose default or stored value holds such a property name (e.g. `turn.password` in `core.rtcWorldSettings`), is listed with `access: "none"` and refused on read and write (`Setting <id> looks like a credential and cannot be read or changed through the API` or `Setting <id> holds a credential (<path>) and cannot be read or changed through the API`). A written value that carries such a property is refused too.
- **`core.permissions` is read-only** (`Setting core.permissions is read-only through the API`): who may do what is decided in Foundry.
- `set-setting` checks the value against the setting's type, `choices` and `range` before it reaches the core, because the core casts a plainly typed value without validating it (`"false"` would become `true`) and clamps numbers silently. A bad value fails with `Invalid value for setting <id>: <reason>`.
- The module never reloads anything. A reload is due only when `changed` and `requiresReload` are both true.

**Shared shapes:**
```typescript
type SettingScopeName = 'world' | 'client' | 'user';
type SettingValueTypeName = 'string' | 'number' | 'boolean' | 'array' | 'object' | 'unknown';
type SettingAccessLevel = 'read-write' | 'read-only' | 'none';

interface SettingSummary {
  id: string;                         // "<namespace>.<key>"
  namespace: string;                  // "core", the game system id or a module id
  key: string;
  name: string | null;                // Localized where a translation is loaded
  hint: string | null;
  scope: SettingScopeName;            // world: one value for everyone. user (Foundry 13+): one value per user; this API reads and writes the GM user the module runs as. client: the local storage of the GM browser hosting the module
  config: boolean;                    // Shown in the Configure Settings dialog; false for a value a package keeps for itself
  valueType: SettingValueTypeName;    // "unknown" when registered without a type or with a custom class
  choices: { value: string | number; label: string }[] | null;   // The allowed values, when the setting is a choice
  range: { min: number | null; max: number | null; step: number | null } | null;  // The bounds of a numeric setting
  nullable: boolean;                  // Whether null is a value set-setting accepts
  requiresReload: boolean;            // A change takes effect only after a reload (of every client for a world setting, of the GM browser otherwise)
  access: SettingAccessLevel;         // What this API may do with the value
}

interface SettingDetails extends SettingSummary {
  value: unknown;                     // Plain JSON; a data-model value is given as its source object
  default: unknown;                   // The registered default, as plain JSON
}
```

---

#### get-settings

List registered settings (metadata only, no values).

**Params:**
```typescript
interface GetSettingsParams {
  namespace?: string | null;          // Only the settings of this namespace
  scope?: SettingScopeName | null;
}
```

**Result:** `{ settings: SettingSummary[] }`

**Example:**
```json
// Command
{ "id": "1", "type": "get-settings", "params": { "namespace": "core", "scope": "world" } }

// Response (one entry shown)
{ "id": "1", "success": true, "data": { "settings": [{ "id": "core.defaultToken", "namespace": "core", "key": "defaultToken", "name": "Default Token Configuration", "hint": null, "scope": "world", "config": false, "valueType": "object", "choices": null, "range": null, "nullable": false, "requiresReload": false, "access": "read-write" }] } }
```

---

#### get-setting

Read one setting with its current and default value. Unknown setting: `Setting not found: <namespace>.<key>`.

**Params:** `{ namespace: string, key: string }`

**Result:** `SettingDetails`

**Example:**
```json
// Command
{ "id": "2", "type": "get-setting", "params": { "namespace": "core", "key": "fontSize" } }
```

---

#### set-setting

Write a setting. `value` is plain JSON of the setting's `valueType`, one of its `choices` and inside its `range` when it has them; `null` only where `nullable` is true. The core then validates a field- or model-typed value in depth. See the safety rules above.

**Params:**
```typescript
interface SetSettingParams {
  namespace: string;
  key: string;
  value: unknown;                     // Required; null is a value
}
```

**Result:**
```typescript
interface SetSettingResult extends SettingDetails {
  previousValue: unknown;
  changed: boolean;                   // False when the setting already held this value
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "set-setting", "params": { "namespace": "core", "key": "fontSize", "value": 6 } }
```

---

---

### Documents

Commands that address any document by its **uuid** (`Actor.abc123`, `Actor.abc123.Item.def456`, `JournalEntry.j1.JournalEntryPage.p1`, `Compendium.world.monsters.Actor.pk1`): ownership, flags, sort order, name search and export / import. Unknown uuid: `Document not found: <uuid>`. Compendium documents are readable here but never writable; a write to one fails with `Compendium documents are read-only here: <uuid>` (use the compendium commands). Writes that would store data automation modules run as code (a flag, an imported macro) need **Allow Script Macros** like every other write.

**Shared shapes:**
```typescript
interface DocumentReference {
  uuid: string;
  documentType: string;               // The core document name: "Actor", "JournalEntryPage", "Folder", ...
  id: string;
  name: string | null;                // Null for documents without a name (walls, tiles, ...)
  packId: string | null;              // The compendium pack holding the document; null for world documents
  parentUuid: string | null;          // The parent of an embedded document (an actor's item, a journal's page); null for primary documents
}

// "inherit" (defer to the parent document) applies to embedded documents only, e.g. journal pages;
// "none" hides the document; "owner" lets the user edit it.
type DocumentOwnershipLevel = 'inherit' | 'none' | 'limited' | 'observer' | 'owner';
```

---

#### get-document-ownership

Read the ownership stored on a document.

**Params:** `{ uuid: string }`

**Result:**
```typescript
interface DocumentOwnershipResult extends DocumentReference {
  defaultLevel: DocumentOwnershipLevel;   // A user without an entry gets this level; a GM is always owner
  users: {
    userId: string;
    userName: string | null;          // Null for an entry of a user who no longer exists
    level: DocumentOwnershipLevel;
  }[];                                // Explicit per-user entries only
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "get-document-ownership", "params": { "uuid": "Actor.abc123" } }

// Response
{ "id": "1", "success": true, "data": { "uuid": "Actor.abc123", "documentType": "Actor", "id": "abc123", "name": "Goblin", "packId": null, "parentUuid": null, "defaultLevel": "none", "users": [{ "userId": "usr2", "userName": "Alice", "level": "owner" }] } }
```

---

#### set-document-ownership

Change the ownership of a world document. Give `defaultLevel`, `users` or both (`Nothing to change: give defaultLevel and/or users` otherwise). Unlisted users keep their entries. `inherit` is refused on primary documents (`Ownership level 'inherit' applies only to embedded documents (such as journal pages); <type> is a primary document`); a user id that does not exist fails with `User not found: <id>`; a document type without ownership fails with `<type> documents have no ownership: <uuid>`.

**Params:**
```typescript
interface SetDocumentOwnershipParams {
  uuid: string;                       // A world document whose type has ownership: Actor, Item, JournalEntry and its pages, RollTable, Scene, Cards, Macro, Playlist, CombatantGroup; Region on Foundry 14
  defaultLevel?: DocumentOwnershipLevel;
  users?: Record<string, DocumentOwnershipLevel | null>;   // User id -> level. null removes the user's entry so defaultLevel applies
}
```

**Result:** `DocumentOwnershipResult` (the ownership after the change)

**Example:**
```json
// Command
{ "id": "2", "type": "set-document-ownership", "params": { "uuid": "Actor.abc123", "users": { "usr2": "observer" } } }
```

---

#### get-document-flags

Read the flags of a document, of one scope or of all.

**Params:**
```typescript
interface GetDocumentFlagsParams {
  uuid: string;
  scope?: string | null;              // One flag scope ("core", "world", the system id or a module id); absent = every scope
}
```

**Result:**
```typescript
interface GetDocumentFlagsResult extends DocumentReference {
  scope: string | null;
  flags: Record<string, unknown>;     // The flags of scope ({} when it has none), or every scope keyed by scope name
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "get-document-flags", "params": { "uuid": "Actor.abc123", "scope": "world" } }

// Response
{ "id": "3", "success": true, "data": { "uuid": "Actor.abc123", "documentType": "Actor", "id": "abc123", "name": "Goblin", "packId": null, "parentUuid": null, "scope": "world", "flags": { "mood": "angry" } } }
```

---

#### set-document-flag

Set one flag of a world document. The key may be a dotted path (`a.b`). Limits and refusals:
- The value is any JSON up to **64 KiB** (`The flag value is N bytes as JSON, over the limit of 65536 bytes`).
- `scope` must be `core`, `world`, the world's system id or an active module id (`Flag scope "<scope>" is not valid or not currently active (valid scopes: ...)`).
- Key segments may not be empty, start with `-=` or `==` (core update operators) or be `__proto__`, `prototype` or `constructor` (`Invalid flag key "<key>": <reason>`).
- An object value is merged into an existing object flag (the core's `setFlag`); unset the flag first to replace it.

**Params:**
```typescript
interface SetDocumentFlagParams {
  uuid: string;                       // A world document
  scope: string;
  key: string;
  value: unknown;                     // Required; null is a value
}
```

**Result:**
```typescript
interface SetDocumentFlagResult extends DocumentReference {
  scope: string;
  key: string;
  value: unknown;                     // The value now stored
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "set-document-flag", "params": { "uuid": "Actor.abc123", "scope": "world", "key": "mood", "value": "angry" } }
```

---

#### unset-document-flag

Remove one flag of a world document.

**Params:** `{ uuid: string, scope: string, key: string }`

**Result:**
```typescript
interface UnsetDocumentFlagResult extends DocumentReference {
  unset: true;
  scope: string;
  key: string;
  existed: boolean;                   // False when there was no such flag (nothing changed)
}
```

**Example:**
```json
// Command
{ "id": "5", "type": "unset-document-flag", "params": { "uuid": "Actor.abc123", "scope": "world", "key": "mood" } }

// Response
{ "id": "5", "success": true, "data": { "uuid": "Actor.abc123", "documentType": "Actor", "id": "abc123", "name": "Goblin", "packId": null, "parentUuid": null, "unset": true, "scope": "world", "key": "mood", "existed": true } }
```

---

#### sort-document

Move a world document before or after a sibling in the manual sort order. The sibling must be of the same type in the same folder (sidebar documents, folders) or under the same parent (embedded documents); otherwise `<uuid> and <targetUuid> are not siblings: ...`. A document cannot be sorted relative to itself. Types without a sort order fail with `<type> documents have no sort order: <uuid>`.

**Params:**
```typescript
interface SortDocumentParams {
  uuid: string;                       // A world document with a sort order: a sidebar document, a folder, or an embedded one (item, page, card, tile, ...)
  targetUuid: string;
  position: 'before' | 'after';
}
```

**Result:**
```typescript
// Only visible where the container sorts manually; an alphabetically sorted folder ignores sort.
interface SortDocumentResult extends DocumentReference {
  sort: number;
  targetUuid: string;
  position: 'before' | 'after';
}
```

**Example:**
```json
// Command
{ "id": "6", "type": "sort-document", "params": { "uuid": "Actor.abc123", "targetUuid": "Actor.def456", "position": "before" } }
```

---

#### search-documents

Look up documents by name in the core document index (`game.documentIndex`). This is a name lookup, not a full-text search: it never looks into descriptions, journal text or system data. Foundry 13 and older match the query as a prefix of the whole name (`gob` finds "Goblin Boss", `boss` does not); Foundry 14 matches every word of the query as a prefix of some word of the name (`boss gob` finds it; one-letter words are ignored). Case is ignored. The index holds world documents with their embedded items, pages, cards and sounds, and the index entries of compendium packs.

**Params:**
```typescript
interface SearchDocumentsParams {
  query: string;                      // Trimmed, 1–200 characters
  documentTypes?: SearchableDocumentType[];   // Default: every indexed type
  source?: 'all' | 'world' | 'compendiums';   // Default "all"
  limit?: number;                     // Most matches per document type, 1–100, default 10
}

type SearchableDocumentType =
  | 'ActiveEffect'                    // Indexed on Foundry 14 only
  | 'Actor' | 'Card' | 'Cards' | 'Item' | 'JournalEntry' | 'JournalEntryPage'
  | 'Macro' | 'Playlist' | 'PlaylistSound' | 'RollTable' | 'Scene';
```

**Result:**
```typescript
interface SearchDocumentsResult {
  query: string;
  results: DocumentSearchHit[];
}

interface DocumentSearchHit {
  uuid: string;
  id: string;
  name: string;
  documentType: string;
  subtype: string | null;             // The document's own type ("npc", "weapon", "text", ...); null for untyped documents
  packId: string | null;
  folderId: string | null;            // The sidebar folder, or the pack folder of a compendium entry; null at the root and for embedded documents
  parentUuid: string | null;
}
```

**Example:**
```json
// Command
{ "id": "7", "type": "search-documents", "params": { "query": "gob", "documentTypes": ["Actor"], "source": "world" } }

// Response
{ "id": "7", "success": true, "data": { "query": "gob", "results": [{ "uuid": "Actor.abc123", "id": "abc123", "name": "Goblin Boss", "documentType": "Actor", "subtype": "npc", "packId": null, "folderId": null, "parentUuid": null }] } }
```

---

#### export-document

Export a document as the data the core's "Export Data" writes: the document without id, sort, explicit user ownership and state, with `_stats.exportSource`. Works for world, compendium and actor-owned documents of a transferable type: `Actor`, `Cards`, `Item`, `JournalEntry`, `Macro`, `Playlist`, `RollTable`, `Scene`. `User`, `Setting`, `ChatMessage` and `FogExploration` are never exported (`<type> documents cannot be exported or imported (allowed: ...)`). The data may not exceed **8 MiB** as JSON (`The exported <type> is N bytes as JSON, over the limit of 8388608 bytes`).

**Params:** `{ uuid: string }`

**Result:**
```typescript
interface ExportDocumentResult extends DocumentReference {
  data: Record<string, unknown>;
}
```

**Example:**
```json
// Command
{ "id": "8", "type": "export-document", "params": { "uuid": "Actor.abc123" } }
```

---

#### import-document

Create a world document from exported data (see `export-document`). The new document gets a fresh id, no sort, and default ownership `none` with the GM as owner. Older core versions are migrated by the server; data from a newer core is refused (`Could not import <type>: <detail>`). The data may not exceed **8 MiB**.

Imported data that runs JavaScript (a script macro, or a scene region behavior that runs a script) is refused without **Allow Script Macros** (`Script macros are disabled. Enable "Allow Script Macros" in module settings to import documents that run scripts (found: ...).`); other script carriers fail with the usual script-carrier refusal.

**Params:**
```typescript
interface ImportDocumentParams {
  documentType: 'Actor' | 'Cards' | 'Item' | 'JournalEntry' | 'Macro' | 'Playlist' | 'RollTable' | 'Scene';
  data: Record<string, unknown>;      // Exported document data
  folderId?: string | null;           // A folder of the same document type (`Folder not found: <id>` / `Folder <id> holds <type> documents, not <type>`); absent = the sidebar root
}
```

**Result:**
```typescript
interface ImportDocumentResult extends DocumentReference {
  folderId: string | null;
}
```

**Example:**
```json
// Command
{ "id": "9", "type": "import-document", "params": { "documentType": "Item", "data": { "name": "Rope", "type": "loot" } } }

// Response
{ "id": "9", "success": true, "data": { "uuid": "Item.new123", "documentType": "Item", "id": "new123", "name": "Rope", "packId": null, "parentUuid": null, "folderId": null } }
```

---

---

### Files

Browse the Foundry file storage and upload images, audio and video into the current world's directory. Writing is deliberately narrow: only the `data` source, only strictly inside `worlds/<world id>/…`, never inside the world's `data` / `packs` database folders, and only media file types.

Paths in results are as the core reports them: relative to the source root with URL-encoded segments for `data` / `public`, full URLs for `s3`; they work as document image or sound paths. Input paths accept the URL-encoded form too; `..` and `.` segments are rejected.

**Limits and refusals:**
- Directory and path inputs: at most 1024 characters; `create-directory` segments are decoded once and `..`, `.`, `\`, `%`, control characters and `<>:"|?*` are rejected.
- Write paths outside the current world fail with `Path '<path>' is outside the current world's directory; files may only be written under worlds/<world id>/`; the world directory itself and its `data` / `packs` folders are refused.
- `upload-file` accepts raster images (`apng`, `avif`, `bmp`, `gif`, `jpeg`, `jpg`, `png`, `tiff`, `webp`), audio (`aac`, `flac`, `m4a`, `mid`, `mp3`, `ogg`, `opus`, `wav`, `webm`) and video (`m4v`, `mp4`, `ogv`, `webm`). SVG, HTML, text, JSON, fonts and 3D models are refused (`Files of type '<ext>' may not be uploaded; allowed: ...`), because the server would serve them from the Foundry origin.
- A file name is one segment of at most 200 characters, not starting with a dot.
- Content: base64 (standard alphabet, whitespace ignored), at most **20 MB** decoded (`The file is N bytes; the limit is 20971520 bytes`).
- An existing file is an error unless `overwrite: true` (`File already exists: <path>; pass overwrite: true to replace it`).

---

#### browse-files

List a directory of a file source.

**Params:**
```typescript
interface BrowseFilesParams {
  source?: 'data' | 'public' | 's3';  // Default "data". "public" is the core's own assets (read-only); "s3" needs a bucket configured on the server (`File storage 's3' is not available on this server` otherwise)
  path?: string;                      // Directory relative to the source root, "/"-separated; absent or empty = the root
  bucket?: string;                    // "s3" only: the bucket to list. Without it an s3 browse lists the buckets as directories
  extensions?: string[];              // Only files with these extensions ("png" or ".png", case-insensitive, at most 50); directories are always listed
  wildcard?: boolean;                 // The last segment of path is a glob pattern ("*", "?", "[...]") matched against the names in its directory
}
```

**Result:**
```typescript
interface BrowseFilesResult {
  source: 'data' | 'public' | 's3';
  path: string;                       // The directory the core listed, as it reports it (URL-encoded segments)
  bucket: string | null;              // "s3" only; null otherwise
  directories: string[];
  files: string[];
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "browse-files", "params": { "path": "worlds/my-campaign/maps", "extensions": ["webp"] } }

// Response
{ "id": "1", "success": true, "data": { "source": "data", "path": "worlds/my-campaign/maps", "bucket": null, "directories": [], "files": ["worlds/my-campaign/maps/cave.webp"] } }
```

---

#### create-directory

Create a directory in the `data` source inside the current world's directory. The parent must exist (`Directory not found: <path>`); an existing directory fails with `Directory already exists: <path>`.

**Params:**
```typescript
interface CreateDirectoryParams {
  path: string;                       // Strictly inside worlds/<world id>/ and outside its data / packs folders. Segments are decoded once
}
```

**Result:**
```typescript
interface CreateDirectoryResult {
  source: 'data';
  path: string;                       // The created directory, URL-encoded per segment
}
```

**Example:**
```json
// Command
{ "id": "2", "type": "create-directory", "params": { "path": "worlds/my-campaign/maps" } }

// Response
{ "id": "2", "success": true, "data": { "source": "data", "path": "worlds/my-campaign/maps" } }
```

---

#### upload-file

Upload a file into an existing directory of the current world. See "Limits and refusals" above.

**Params:**
```typescript
interface UploadFileParams {
  directory: string;                  // Target directory in the data source: the world's directory or one inside it, under the same rules as create-directory. It must exist
  fileName: string;                   // With extension, one segment, not starting with a dot
  content: string;                    // The file content in base64, at most 20 MB decoded
  overwrite?: boolean;                // Replace a file of the same name. Default false
}
```

**Result:**
```typescript
interface UploadFileResult {
  source: 'data';
  path: string;                       // The stored path the core reported, usable as a document image or sound path
  size: number;                       // Decoded size in bytes
  overwritten: boolean;               // An existing file of the same name was replaced
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "upload-file", "params": { "directory": "worlds/my-campaign/maps", "fileName": "cave.png", "content": "iVBORw0KGgo..." } }

// Response
{ "id": "3", "success": true, "data": { "source": "data", "path": "worlds/my-campaign/maps/cave.png", "size": 48213, "overwritten": false } }
```

---

---

### Player Dialogs

Ask a connected player a question in a Foundry dialog (yes / no, free input, or a choice of buttons) and collect the answer. The flow is asynchronous: `ask-user` returns at once with status `pending`; poll `get-user-answer` until the status leaves `pending`.

**Limits and behaviour:**
- Only a connected user can be asked (`User <name> (<id>) is not connected; only a connected user can be asked`).
- At most **5 pending questions per user** and **100 questions in all** (`User <id> already has 5 pending questions; wait for an answer or cancel one with cancel-user-question`, `Too many open questions (limit 100); ...`).
- Questions live in the memory of the GM browser: a reload forgets them, and a settled question is forgotten 30 minutes after it settled (`Question not found: <requestId>`).
- Text is plain text: HTML is shown as typed, a blank line starts a paragraph.
- The core cannot close a dialog on another user's screen: after a timeout or a cancel the player still sees it and a late answer is ignored.

**Shared shapes:**
```typescript
type UserQuestionKind = 'confirm' | 'prompt' | 'choice';

// pending: waiting for the player. answered: the player submitted the dialog. dismissed: they closed it without answering.
// timeout: no answer in time. cancelled: cancel-user-question stopped the wait. failed: the core refused the question or the reply was not a valid answer.
type UserQuestionStatus = 'pending' | 'answered' | 'dismissed' | 'timeout' | 'cancelled' | 'failed';

type UserQuestionAnswer =
  | { kind: 'confirm'; confirmed: boolean }
  | { kind: 'prompt'; value: string | number | null }      // A text answer is cut at 1000 characters; an empty number field reads as null
  | { kind: 'choice'; index: number; label: string };      // index into the asked choices

interface UserQuestion {
  requestId: string;
  userId: string;
  userName: string;
  kind: UserQuestionKind;
  title: string;
  status: UserQuestionStatus;
  askedAt: number;                    // Epoch milliseconds
  expiresAt: number;                  // When the wait ends, epoch milliseconds
  settledAt: number | null;           // When the status left pending; null while pending
  answer: UserQuestionAnswer | null;  // Set when the status is answered
  error: string | null;               // Why the question failed; null unless the status is failed
}
```

---

#### ask-user

Ask a connected user a question. The params are a union on `kind`; every kind shares the base fields.

**Params:**
```typescript
interface AskUserBaseParams {
  userId: string;                     // The user to ask; they must be connected
  title: string;                      // Window title, plain text, at most 100 characters
  content: string;                    // Plain text, at most 2000 characters
  timeoutSeconds?: number;            // How long to wait, 10–1800 seconds; default 300
}

type AskUserParams =
  | (AskUserBaseParams & {
      kind: 'confirm';                // Yes / no buttons
      yesLabel?: string;              // At most 40 characters; default the core's "Yes"
      noLabel?: string;               // At most 40 characters; default the core's "No"
    })
  | (AskUserBaseParams & {
      kind: 'prompt';                 // One input field and a confirm button
      inputType?: 'text' | 'number';  // Default "text"
      inputLabel?: string;            // At most 100 characters
      defaultValue?: string | number; // Pre-filled value: a string (at most 1000 characters) for text, a finite number for number
    })
  | (AskUserBaseParams & {
      kind: 'choice';                 // One button per choice
      choices: string[];              // 2–10 distinct labels, plain text, at most 60 characters each
    });
```

**Result:** `UserQuestion` (status `pending`)

**Example:**
```json
// Command
{ "id": "1", "type": "ask-user", "params": { "userId": "usr2", "kind": "choice", "title": "The door", "content": "Do you open it?", "choices": ["Open", "Leave"] } }

// Response
{ "id": "1", "success": true, "data": { "requestId": "q1", "userId": "usr2", "userName": "Alice", "kind": "choice", "title": "The door", "status": "pending", "askedAt": 1767225600000, "expiresAt": 1767225900000, "settledAt": null, "answer": null, "error": null } }
```

---

#### get-user-answer

Read the current state of a question. Unknown or forgotten id: `Question not found: <requestId>`.

**Params:** `{ requestId: string }`

**Result:** `UserQuestion`

**Example:**
```json
// Command
{ "id": "2", "type": "get-user-answer", "params": { "requestId": "q1" } }

// Response
{ "id": "2", "success": true, "data": { "requestId": "q1", "userId": "usr2", "userName": "Alice", "kind": "choice", "title": "The door", "status": "answered", "askedAt": 1767225600000, "expiresAt": 1767225900000, "settledAt": 1767225630000, "answer": { "kind": "choice", "index": 0, "label": "Open" }, "error": null } }
```

---

#### cancel-user-question

Stop waiting for a question. Cancelling an already settled question changes nothing.

**Params:** `{ requestId: string }`

**Result:**
```typescript
interface CancelUserQuestionResult {
  question: UserQuestion;
  cancelled: boolean;                 // This call stopped a pending question; false when it had already settled
  remoteDialogClosed: boolean;        // Always false: the core cannot close a dialog on another user's screen; their answer is ignored
}
```

**Example:**
```json
// Command
{ "id": "3", "type": "cancel-user-question", "params": { "requestId": "q1" } }
```

---

---

### Events

Instead of polling, a server can subscribe to game events and receive them as pushed messages. Subscriptions are **per channel** (`MCP` and `API` are separate), so each connection chooses its own events. The four commands below manage the subscription; they work only over a connection (`Event subscriptions need a server connection: send this command over the MCP or API channel` otherwise).

#### The pushed event message

An event is a message Foundry sends to the server on its own, with no `id` because it answers no command. It is sent only on a channel that subscribed to it.

```typescript
interface EventMessage {
  type: 'event';
  event: string;                      // A name from get-event-types, e.g. "token-moved"
  data: Record<string, unknown>;      // The payload of that event (table below)
  ts: number;                         // Epoch milliseconds when the event happened (for a coalesced event: its last change)
  seq: number;                        // Per channel, from 1, for every event queued for that channel; restarts after the channel reconnects. A gap means the rate guard dropped events
}
```

```json
{ "type": "event", "event": "token-moved", "data": { "tokenId": "tok1", "sceneId": "scn123", "name": "Goblin", "actorId": "act1", "x": 500, "y": 300, "elevation": 0, "userId": "usr1" }, "ts": 1767225600000, "seq": 42 }
```

**Subscription lifecycle.**
- `subscribe-events` adds names to the channel's current subscription (`['*']` = all events); `unsubscribe-events` removes names, or everything when `events` is absent or contains `'*'`. Removing a name from `['*']` leaves every other name subscribed.
- A subscription lives as long as the connection. When a channel disconnects, its subscription, queue and counters are discarded; after reconnecting the server must subscribe again and `seq` starts from 1.
- Foundry hooks are watched only for the union of what the channels asked for, so with no subscriber nothing is hooked.

**Rate guard.** Events are never sent from inside a Foundry hook; each channel has a queue of 200 events and at most 10 events leave every 100 ms (about 100 events per second). When the queue is full the oldest event is dropped and counted in `dropped`; the dropped event leaves a gap in `seq`. `get-event-subscriptions` shows `queued`, `dropped` and `lastSeq`.

**Coalescing.** Bursts are merged into one event carrying the latest data: `token-moved` of one token within 400 ms, `targets-changed` of one user within 150 ms. A `token-deleted` flushes the waiting `token-moved` of that token first.

**Payload conventions.** Payloads are small snapshots (ids, names, what changed), never a whole document or game-system data. Every key is always present; an unknown value is `null` (except `level` of `token-moved`). `userId` is the user whose change caused the event. `changedKeys` lists changed top-level document keys, sorted.

#### Event names and payloads

| Event | Fires when | Payload fields |
|---|---|---|
| `combat-started` | A combat encounter began (round 0 → 1) | `combatId`, `sceneId`, `round`, `turn` (index in the turn order, or null), `combatant` (`{ combatantId, name, actorId, tokenId }` whose turn it is, or null), `userId` |
| `combat-round-changed` | The round changed, forward or back | as `combat-started` plus `previousRound` |
| `combat-turn-changed` | The turn passed to another combatant within the round | as `combat-started` plus `previousTurn`, `previousCombatantId` |
| `combat-ended` | An encounter was ended (deleted) | `combatId`, `sceneId`, `round`, `userId` |
| `token-created` | A token was placed on a scene | `tokenId`, `sceneId`, `name`, `actorId`, `x`, `y`, `elevation`, `hidden`, `userId` |
| `token-moved` | A token changed position or elevation (coalesced, 400 ms) | `tokenId`, `sceneId`, `name`, `actorId`, `x`, `y`, `elevation`, `level` (scene level, Foundry 14+ only, omitted before), `userId` |
| `token-updated` | A token changed in another way than its position | `tokenId`, `sceneId`, `name`, `actorId`, `changedKeys`, `userId` |
| `token-deleted` | A token was removed from a scene | `tokenId`, `sceneId`, `name`, `actorId`, `userId` |
| `actor-created` | A world actor was created | `actorId`, `name`, `type`, `userId` |
| `actor-updated` | A world actor or an unlinked token's actor changed | `actorId`, `name`, `type`, `tokenId` and `sceneId` (set for the synthetic actor of an unlinked token), `changedKeys`, `userId` |
| `actor-deleted` | A world actor was deleted | `actorId`, `name`, `type`, `userId` |
| `item-created` | An item was created in the world or added to an actor | `itemId`, `name`, `type`, `actorId` (owner, null for a world item), `tokenId` (set when the owner is an unlinked token's actor), `userId` |
| `item-updated` | An item changed | as `item-created` plus `changedKeys` |
| `item-deleted` | An item was deleted or removed from an actor | as `item-created` |
| `journal-created` | A journal entry was created | `journalId`, `name`, `userId` |
| `journal-updated` | A journal entry or one of its pages was changed, added or removed | `journalId`, `name`, `changedKeys` (`["pages"]` when it comes from a page), `page` (`{ pageId, name, change: "created" \| "updated" \| "deleted", changedKeys }`, null when the entry itself changed), `userId` |
| `journal-deleted` | A journal entry was deleted | `journalId`, `name`, `userId` |
| `scene-created` | A scene was created | `sceneId`, `name`, `userId` |
| `scene-updated` | A scene changed (`active` is reported by `scene-activated`) | `sceneId`, `name`, `changedKeys`, `userId` |
| `scene-deleted` | A scene was deleted | `sceneId`, `name`, `userId` |
| `scene-activated` | A scene became the active scene | `sceneId`, `name`, `userId` |
| `scene-viewed` | The GM's canvas now shows a scene | `sceneId`, `name` |
| `chat-message-created` | A chat message was posted | `messageId`, `authorId`, `speaker` (`{ alias, actorId, tokenId, sceneId }`), `whisper` (user ids, empty for a public message), `blind`, `hasRolls`, `preview` (plain text of the content or flavor, at most 300 characters) |
| `user-connected` | A user joined the game session | `userId`, `name`, `isGM` |
| `user-disconnected` | A user left the game session | `userId`, `name`, `isGM` |
| `game-paused` | The game was paused | `paused` (`true`) |
| `game-resumed` | The game was resumed | `paused` (`false`) |
| `world-time-changed` | The world time changed | `worldTime` (seconds), `delta` (seconds added, negative when set back), `userId` |
| `targets-changed` | A user's targeted tokens changed (coalesced, 150 ms) | `userId`, `userName`, `sceneId`, `tokenIds` (the whole target set after the change) |

---

#### subscribe-events

Add events to the subscription of the channel the command arrived on. An unknown name fails with `unknown event '<name>'; valid events: ...`.

**Params:**
```typescript
interface SubscribeEventsParams {
  events: string[];                   // At least one: names from get-event-types, or ["*"] for all. Added to the current subscription
}
```

**Result:**
```typescript
// The subscription of the channel the command arrived on
interface EventSubscriptionResult {
  channel: string;                    // "MCP" or "API"
  events: string[];                   // ["*"] for all events, else the subscribed names; empty when not subscribed
  queued: number;                     // Events waiting to be sent on this channel
  dropped: number;                    // Events dropped by the rate guard since the channel subscribed
  lastSeq: number;                    // seq of the last event queued for this channel; 0 before the first
}
```

**Example:**
```json
// Command
{ "id": "1", "type": "subscribe-events", "params": { "events": ["token-moved", "combat-turn-changed"] } }

// Response
{ "id": "1", "success": true, "data": { "channel": "MCP", "events": ["combat-turn-changed", "token-moved"], "queued": 0, "dropped": 0, "lastSeq": 0 } }
```

---

#### unsubscribe-events

Remove events from the subscription of this channel. Without `events`, or with `["*"]`, every event is removed.

**Params:**
```typescript
interface UnsubscribeEventsParams {
  events?: string[];                  // Names to stop; absent (or ["*"]) stops all
}
```

**Result:** `EventSubscriptionResult`

**Example:**
```json
// Command
{ "id": "2", "type": "unsubscribe-events", "params": { "events": ["token-moved"] } }

// Response
{ "id": "2", "success": true, "data": { "channel": "MCP", "events": ["combat-turn-changed"], "queued": 0, "dropped": 0, "lastSeq": 17 } }
```

---

#### get-event-subscriptions

Read the subscription and the queue counters of this channel.

**Params:** none.

**Result:** `EventSubscriptionResult`

**Example:**
```json
// Command
{ "id": "3", "type": "get-event-subscriptions", "params": {} }

// Response
{ "id": "3", "success": true, "data": { "channel": "MCP", "events": ["*"], "queued": 2, "dropped": 0, "lastSeq": 120 } }
```

---

#### get-event-types

List every event name with a one-line description (the table above).

**Params:** none.

**Result:**
```typescript
interface GetEventTypesResult {
  eventTypes: { name: string; description: string }[];
}
```

**Example:**
```json
// Command
{ "id": "4", "type": "get-event-types", "params": {} }

// Response (shortened)
{ "id": "4", "success": true, "data": { "eventTypes": [{ "name": "combat-started", "description": "A combat encounter began (round 0 → 1); carries the combatant whose turn it is." }] } }
```

---

---

### Pathfinder 2e (PF2e)

PF2e commands run only when the **world's game system is `pf2e`**. Each is a fully separate implementation from the D&D 5e commands. Calling a `pf2e/*` command in a non-PF2e world (or a `dnd5e/*` / legacy bare command in a PF2e world) returns `Operation '<command>' is not supported by game system '<world-system>'`. PF2e API verified against pf2e **7.12.2**.

#### Rolls

`pf2e/roll-skill`, `pf2e/roll-save`, `pf2e/roll-perception` — actor checks via the PF2e Statistic API. Each returns the standard `RollResult` (degree of success → `isCritical` on a critical success, `isFumble` on a critical failure). PF2e has no bare ability checks, so there is no `pf2e/roll-ability`.

```typescript
interface RollSkillParams {
  actorId: string;
  skill: string;       // one of the 16 PF2e slugs: acrobatics, arcana, athletics, crafting,
                       // deception, diplomacy, intimidation, medicine, nature, occultism,
                       // performance, religion, society, stealth, survival, thievery
  showInChat?: boolean;
}

interface Pf2eRollSaveParams {
  actorId: string;
  save: "fortitude" | "reflex" | "will";
  showInChat?: boolean;
}

interface RollPerceptionParams {
  actorId: string;
  showInChat?: boolean;
}
```

`dnd5e/roll-perception` (and the neutral `roll-perception`) also exist for D&D 5e, rolling the `prc` skill.

**Example:**
```json
{ "id": "10", "type": "pf2e/roll-skill", "params": { "actorId": "abc", "skill": "acrobatics" } }
{ "id": "11", "type": "pf2e/roll-save",  "params": { "actorId": "abc", "save": "reflex" } }
```

#### Conditions

```typescript
interface SetConditionParams { actorId: string; slug: string; value?: number; }  // valued → exact value
interface ConditionSlugParams { actorId: string; slug: string; }                  // remove / increase / decrease
interface GetConditionsParams { actorId: string; }
```

- `pf2e/set-condition` — apply or set a condition; for valued conditions `value` sets the exact value.
- `pf2e/increase-condition` / `pf2e/decrease-condition` — raise/lower a valued condition by 1 (decrease removes at 0).
- `pf2e/remove-condition` — remove the condition entirely.
- `pf2e/get-conditions` — list the actor's active conditions with their values.

43 supported slugs (e.g. `frightened`, `prone`, `clumsy`, `sickened`, `slowed`); `persistent-damage` and `malevolence` are not supported. 12 are valued: frightened, clumsy, drained, enfeebled, sickened, stupefied, slowed, stunned, doomed, dying, wounded, cursebound.

**Result** (set / increase / decrease):
```typescript
interface ConditionMutationResult {
  actorId: string;
  condition: { slug: string; name: string; value: number | null; active: boolean } | null;
}
```

#### Strikes (weapon attacks)

```typescript
interface ListStrikesParams { actorId: string; }
interface RollStrikeParams { actorId: string; slug: string; mapIncrease?: 0 | 1 | 2; showInChat?: boolean; }
interface RollStrikeDamageParams { actorId: string; slug: string; critical?: boolean; showInChat?: boolean; }
```

- `pf2e/list-strikes` — available strikes (`slug`, `label`, `ready`, variant labels).
- `pf2e/roll-strike` — attack roll; `mapIncrease` selects the multiple-attack-penalty step (0 = none, 1 = −5, 2 = −10). Returns `RollResult` with degree-of-success flags.
- `pf2e/roll-strike-damage` — damage roll; `critical: true` rolls critical damage.

#### Item use

PF2e has no generic "use item", so entry points are per item type.

```typescript
interface UseConsumableParams { actorId: string; itemId: string; quantity?: number; }            // potions, elixirs, scrolls…
interface CastSpellParams { actorId: string; spellId: string; rank?: number; showInChat?: boolean; }  // rank = heightened level 1–10
interface PostItemParams { actorId: string; itemId: string; showInChat?: boolean; }               // post any item card to chat
```

- `pf2e/use-consumable` — consume a consumable (decrements uses/quantity, posts to chat, applies embedded effects). Returns remaining uses/quantity.
- `pf2e/cast-spell` — cast a spell via its spellcasting entry, with optional heightened `rank`.
- `pf2e/post-item` — post any item's card to chat (returns the chat message id).

#### Compendium search

`pf2e/filter-compendium-actors`, `pf2e/filter-compendium-items` — specification search over compendium packs with a PF2e-native filter surface. Data paths verified against pf2e 7.12.2.

```typescript
interface Pf2eFilterCompendiumActorsParams {
  packIds?: string[];      // Explicit Actor packs; omitted → all Actor packs (bestiaries)
  name?: string;
  type?: string[];         // "army" | "character" | "familiar" | "hazard" | "loot" | "npc" | "party" | "vehicle"
  level?: { min?: number; max?: number };   // Negative creature levels are valid (e.g. min: -1)
  traits?: string[];       // ALL listed traits must be present, e.g. ["undead", "incorporeal"]
  rarity?: string[];       // "common" | "uncommon" | "rare" | "unique"
  size?: string[];         // "tiny" | "sm" | "med" | "lg" | "huge" | "grg"
  maxHp?: { min?: number; max?: number };
  ac?: { min?: number; max?: number };
  limit?: number;          // 1..200, default 50
  offset?: number;
}

interface Pf2eFilterCompendiumItemsParams {
  packIds?: string[];
  name?: string;
  type?: string[];         // All 25 PF2e item types: "feat", "spell", "equipment", "weapon", "ancestry", …
  level?: { min?: number; max?: number };   // Item/feat level; spell rank for spells
  traits?: string[];       // ALL-of
  rarity?: string[];
  category?: string[];     // Feat category: "class", "skill", "general", "ancestry", …
  traditions?: string[];   // ANY-of, spells: "arcane" | "divine" | "occult" | "primal"
  priceGold?: { min?: number; max?: number };  // Price normalized to gp from the {pp,gp,sp,cp} coins object
  limit?: number;
  offset?: number;
}
```

Both return `{ results: { id, name, level, packId, uuid }[], total, hasMore }` — entries carry `level` (the primary PF2e content-selection axis) and are sorted by level → name → id.

```json
{ "id": "1", "type": "pf2e/filter-compendium-items",
  "params": { "type": ["feat"], "level": { "min": 1, "max": 4 }, "traits": ["fighter"], "category": ["class"] } }
```

---

### Savage Worlds Adventure Edition (SWADE)

SWADE commands run only when the **world's game system is `swade`** (since 8.16.0, verified against swade **6.0.4** on Foundry v14). Each is a separate implementation under `src/systems/swade/`; calling a `swade/*` command in another world returns `Operation '<command>' is not supported by game system '<world-system>'`. Every actor-bound command addresses a world actor by `actorId` or one token's actor by `tokenId` (+ optional `sceneId`, default the active scene), so an unlinked token takes the hit alone; results echo `actorId` and, when given, `tokenId`. Errors: `Actor not found: <id>`, `Token not found on active scene: <id>`, `Scene not found: <id>`, `Skill not found: <name or id>`, `Item not found: <id>`, `Item is not a weapon: <id>`, `Either actorId or tokenId is required`.

#### Trait rolls

`swade/roll-attribute` and `swade/roll-skill` build the roll through the system (`actor.rollAttribute` / `rollSkill` / `makeUnskilledAttempt` with `suppressChat`), so the RollDialog never opens; the system still adds its own modifiers (wounds, fatigue, Distracted, conviction, global modifiers).

```typescript
interface SwadeActorTargetParams {
  actorId?: string;   // either this …
  tokenId?: string;   // … or this (one token's actor)
  sceneId?: string;   // default: active scene
}

interface SwadeRollAttributeParams extends SwadeActorTargetParams {
  attribute: "agility" | "smarts" | "spirit" | "strength" | "vigor";
  modifier?: number;
  modifierLabel?: string;
  targetNumber?: number;   // default 4
  ignoreWounds?: boolean;
  showInChat?: boolean;    // default false; true posts the system's own card
}

interface SwadeRollSkillParams extends SwadeActorTargetParams {
  skill: string;           // skill item id OR name (case-insensitive)
  unskilled?: boolean;     // roll d4−2 when the actor lacks the skill (else "Skill not found")
  modifier?: number; modifierLabel?: string; targetNumber?: number; ignoreWounds?: boolean; showInChat?: boolean;
}

interface SwadeTraitRollResult {
  actorId: string; tokenId?: string;
  trait: string;                 // "vigor", the skill name, or "Unskilled"
  total: number;                 // kept die + modifiers
  formula: string;
  dice: { type: string; results: number[]; total: number; wild: boolean; kept: boolean }[];  // every die incl. explosions
  modifiers: { label: string; value: number | string }[];
  modifierTotal: number;         // total − kept die
  targetNumber: number;
  successes: number;             // −1 critical failure, 0 failure, 1 success, 2+ raises
  outcome: "critical-failure" | "failure" | "success" | "raise";
  raises: number;
  isCriticalFailure: boolean;
  wildDie: boolean;              // a wild die was in the pool (Wild Cards)
  isCritical: boolean;           // raises > 0
  isFumble: boolean;             // isCriticalFailure
  messageId?: string;            // when showInChat
}
```

**Example:**
```json
{ "id": "1", "type": "swade/roll-attribute", "params": { "actorId": "abc", "attribute": "vigor", "targetNumber": 6 } }
{ "id": "2", "type": "swade/roll-skill", "params": { "tokenId": "tok1", "skill": "Notice", "modifier": -2, "showInChat": true } }
```

#### Attack and damage

`swade/roll-attack` rolls the weapon's skill (`system.actions.trait`; unskilled when the actor lacks it) with the weapon passed to the system, which adds its default attack modifiers (range, cover, illumination, prone) for the **GM's current targets** — target with `set-token-target` first. A melee attack on `targetTokenId` uses the target's Parry as the target number. No ammo is consumed.

```typescript
interface SwadeRollAttackParams extends SwadeActorTargetParams {
  itemId: string;            // weapon item id
  targetTokenId?: string;
  targetNumber?: number;     // explicit > target's Parry (melee) > 4
  modifier?: number; modifierLabel?: string; showInChat?: boolean;
}

interface SwadeAttackRollResult extends SwadeTraitRollResult {
  weapon: { id: string; name: string; damage: string; ap: number; range: string; isMelee: boolean };
  target?: { tokenId: string; actorId: string; name: string; parry: number };
  hit: boolean;              // successes >= 1
}

interface SwadeRollDamageParams extends SwadeActorTargetParams {   // swade/roll-damage
  itemId: string;
  raise?: boolean;           // adds the weapon's bonus damage die (default +1d6x)
  modifier?: number | string;
  modifierLabel?: string;
  ap?: number;               // overrides the weapon's AP
  targetTokenId?: string;    // preview (never apply) the damage rule against that token
  showInChat?: boolean;
}

interface SwadeDamageRollResult {
  actorId: string; tokenId?: string;
  weapon: { id: string; name: string };
  total: number; formula: string;
  dice: { type: string; results: number[]; total: number; wild: false; kept: true }[];
  ap: number; isHeavyWeapon: boolean; raiseDamageIncluded: boolean;
  versusTarget?: SwadeDamagePreview;
  isCritical: false; isFumble: false;
  messageId?: string;
}
```

#### Damage and soak

`swade/apply-damage` applies the Toughness rule (as the system's damage applicator computes it): AP eats armor, a hit without a raise Shakes, every raise is a Wound, a second Shaken becomes a Wound unless the actor has the `hardy` flag, the Wound Cap setting limits Wounds to 4, Wounds past the maximum Incapacitate; vehicles are never Shaken. `apply: false` previews without touching the actor.

```typescript
interface SwadeApplyDamageParams extends SwadeActorTargetParams {
  damage: number;            // >= 0
  ap?: number;               // default 0
  isHeavyWeapon?: boolean;
  apply?: boolean;           // default true
}

interface SwadeDamagePreview {
  toughness: number; armor: number; apApplied: number; effectiveToughness: number;
  excess: number;                     // damage − effectiveToughness (may be negative)
  outcome: "none" | "shaken" | "wounded";
  woundsInflicted: number;            // after the wound cap
  doubleShaken: boolean;
  wouldIncapacitate: boolean;
}

interface SwadeApplyDamageResult extends SwadeDamagePreview {
  actorId: string; tokenId?: string; applied: boolean;
  shakenBefore: boolean; shakenAfter: boolean;
  woundsBefore: number; woundsAfter: number; woundsMax: number;
  incapacitated: boolean;
  canSoak: boolean;                   // applied && woundsInflicted > 0 && wild card && bennies > 0
}

interface SwadeSoakParams extends SwadeActorTargetParams {   // swade/soak
  wounds: number;            // >= 1, the wounds just inflicted
  spendBenny?: boolean;      // default true ("No bennies left: <name>" when empty)
  modifier?: number; modifierLabel?: string;
  clearIncapacitated?: boolean;   // also clear Incapacitated on a full soak
  showInChat?: boolean;
}

interface SwadeSoakResult {
  actorId: string; tokenId?: string;
  roll: SwadeTraitRollResult;         // the Vigor roll (soak bonus included)
  woundsSoaked: number; woundsRemaining: number; woundsAfter: number;
  bennySpent: boolean; benniesLeft: number;
  shakenRemoved: boolean;             // full soak also removes Shaken
}
```

Only Wild Cards can soak (`Only Wild Cards can soak: <name>`).

**Example:**
```json
{ "id": "3", "type": "swade/apply-damage", "params": { "tokenId": "gob3", "damage": 12, "ap": 2 } }
{ "id": "4", "type": "swade/soak", "params": { "actorId": "abc", "wounds": 1 } }
```

#### Bennies

```typescript
interface SwadeBenniesParams extends SwadeActorTargetParams {   // swade/bennies
  gm?: true;                          // the GM's bennies on game.user instead of an actor's
  action: "spend" | "give" | "refresh";
}

interface SwadeBenniesResult {
  owner: "actor" | "gm"; actorId?: string; tokenId?: string;
  action: "spend" | "give" | "refresh";
  before: number; after: number; max?: number;
}
```

#### Statuses

`swade/set-status` toggles one of the 32 status ids the system registers through `actor.toggleActiveEffect`; linked statuses (Stunned → Distracted, Prone, Vulnerable; Bound → Entangled, Distracted; Entangled → Vulnerable) come from the system and appear in `statuses`.

```typescript
interface SwadeSetStatusParams extends SwadeActorTargetParams {
  status: "shaken" | "incapacitated" | "dead" | "aiming" | "berserk" | "wild-attack" | "defending" | "holding"
        | "bound" | "entangled" | "frightened" | "distracted" | "encumbered" | "prone" | "stunned" | "vulnerable"
        | "bleeding-out" | "diseased" | "heart-attack" | "on-fire" | "poisoned" | "cover-shield" | "cover" | "reach"
        | "torch" | "burrowing" | "flying" | "invisible" | "blind" | "cold-bodied" | "smite" | "protection";
  active: boolean;
  overlay?: boolean;
}

interface SwadeSetStatusResult { actorId: string; tokenId?: string; status: string; active: boolean; statuses: string[] }
```

#### Sheet summary

`swade/get-actor-summary` `{ actorId | tokenId, sceneId? }` is a side-effect-free normalized read of the sheet. Sections an actor type lacks are omitted (vehicles have no attributes, skills or bennies; groups carry almost nothing).

```typescript
interface SwadeActorSummary {
  actorId: string; tokenId?: string; name: string;
  type: "character" | "npc" | "vehicle" | "group"; wildcard: boolean;
  attributes?: Record<"agility" | "smarts" | "spirit" | "strength" | "vigor", { die: number; modifier: number; wildDie: number }>;
  skills?: { id: string; name: string; die: number; modifier: number; wildDie: number; attribute: string }[];
  derived?: { parry: number; toughness: number; armor: number; size: number; pace: number; runningDie: string | null };
  bennies?: { value: number; max: number };
  wounds?: { value: number; max: number; ignored: number; penalty: number };   // penalty from calcWoundPenalties()
  fatigue?: { value: number; max: number; penalty: number };                  // calcFatiguePenalties()
  powerPoints?: Record<string, { value: number; max: number }>;
  status: { shaken: boolean; stunned: boolean; distracted: boolean; vulnerable: boolean; entangled: boolean; bound: boolean; incapacitated: boolean; active: string[] };
  conviction?: { value: number; active: boolean };
  rank?: string;
  initiative?: { levelHeaded: boolean; improvedLevelHeaded: boolean; quick: boolean; hesitant: boolean };
  weapons: { id: string; name: string; damage: string; ap: number; rof: number; range: string; parry: number; minStr: string; trait: string; traitMod: string; dmgMod: string; equipStatus: number; shots: number; currentShots: number; isMelee: boolean; isHeavyWeapon: boolean }[];
  powers: { id: string; name: string; pp: number; arcane: string; rank: string; range: string; duration: string; damage: string }[];
  vehicle?: { toughness: number; armor: number; wounds: { value: number; max: number }; handling: number; topSpeed: { value: number; unit: string }; outOfControl: boolean; wrecked: boolean };
}
```

#### Action cards

`swade/get-action-cards` `{ combatId? }` (default: the active combat, else `No active combat`) lists the cards the combat dealt. The neutral `roll-initiative` / `roll-all-initiative` draw action cards in a SWADE world; `initiative` is `cardValue + suitValue / 10`.

```typescript
interface SwadeActionCardsResult {
  combatId: string; round: number; turn: number;
  combatants: {
    combatantId: string; name: string; actorId: string | null; tokenId: string | null;
    initiative: number | null; cardValue: number | null; suitValue: number | null; cardString: string | null;
    hasJoker: boolean; roundHeld: number | null; turnLost: boolean; isGroupLeader: boolean; isDefeated: boolean;
  }[];
}
```

### Call of Cthulhu 7th Edition (CoC7)

CoC7 commands run only when the **world's game system is `CoC7`** (capitals; the wire prefix stays lowercase `coc7/`). Since 8.17.0, verified against CoC7 **8.16** on Foundry 12–14. Each is a separate implementation under `src/systems/coc7/`; calling a `coc7/*` command in another world returns `Operation '<command>' is not supported by game system '<world-system>'`. Every actor-bound command addresses a world actor by `actorId` or one token's actor by `tokenId` (+ optional `sceneId`, default the active scene); results echo `actorId` and, when given, `tokenId`.

The system keeps its check classes internal (`CoC7Check`, `CoC7DicePool`, `CoC7SanCheckCard`), so the module rolls the d100 pool itself through Foundry's `Roll` (`1d10` unit, one `d10` per tens die; Dice So Nice animates them) and resolves it with a port of `CoC7DicePool`. `showInChat` therefore posts the **module's own card** (title, threshold with difficulty, the dice, the total, the outcome; the `Roll` objects attached), not the system's; `blind: true` whispers it to the GMs. Damage, hit points, Luck, conditions and bouts of madness go through the system's public Actor API.

Errors: `Either actorId or tokenId is required`, `Actor not found: <id>`, `Token not found on active scene: <id>` / `Token not found on scene <sceneId>: <id>`, `Token has no actor: <id>`, `Scene not found: <id>`, `No active scene`, `Skill not found: <skill>`, `Weapon not found: <itemId>`, `Item is not a weapon: <name>`, `Weapon has no skill: <name>`, `Weapon has no damage for range: <band>`, `Actor has no characteristics: <name>`, `Actor has no sanity: <name>`, `Actor has no luck: <name>`, `Actor has no hit points: <name>`, `Actor has no conditions: <name>`, `Actor type is not supported: container`, `bonusDice and penaltyDice are exclusive`, `Either damage or heal is required`, `damage and heal are exclusive`, `amount must be at least 1 for spend and add`, `Not enough Luck: has <n>, needs <amount>`, `Bout of Madness table is not configured`, `Target token not found: <id>`.

#### Shared shapes

```typescript
interface Coc7ActorTargetParams {
  actorId?: string;   // either this …
  tokenId?: string;   // … or a token's actor (an unlinked token takes the hit alone)
  sceneId?: string;   // scene of the token; default the active scene
}

type Coc7DifficultyWire = 'unknown' | 'regular' | 'hard' | 'extreme' | 'critical';

interface Coc7CheckOptions {
  difficulty?: Coc7DifficultyWire;   // default: the world setting defaultCheckDifficulty
  bonusDice?: number;                // 0–2, exclusive with penaltyDice
  penaltyDice?: number;              // 0–2, exclusive with bonusDice
  flatDiceModifier?: number;         // added to the rolled number (house rule)
  flatThresholdModifier?: number;    // added to the threshold (house rule)
  blind?: boolean;                   // whisper the card to GMs
  showInChat?: boolean;              // post the module's card; default false
}

interface Coc7CheckResult {
  actorId: string; tokenId?: string;
  kind: 'skill' | 'characteristic' | 'attribute' | 'weapon';
  name: string;                      // skill name, STR … EDU, Idea, Know, Luck, Sanity
  threshold: number;                 // the value rolled against, before flatThresholdModifier
  difficulty: Coc7DifficultyWire;    // effective difficulty
  thresholds: { regular: number; hard: number; extreme: number; fumbleFrom: number };  // upper bounds, 0 = level absent; fumble from 96 or 100
  dice: { tens: { value: number; kept: boolean }[]; unit: number; bonusDice: number; penaltyDice: number };  // tens 0…90 (0 = 00)
  total: number;                     // 1–100 after flatDiceModifier
  successLevel: number;              // −99 fumble, 0 failure, 1 regular, 2 hard, 3 extreme, 4 critical
  outcome: 'fumble' | 'failure' | 'regular' | 'hard' | 'extreme' | 'critical';
  isSuccess: boolean | null;         // successLevel >= difficulty; null when the difficulty is unknown
  isCritical: boolean; isFumble: boolean;
  luckRequired: { regular: number; hard: number; extreme: number };  // Luck that would raise the roll to each level
  canPush: boolean;                  // a failed, pushable roll: call again for the pushed roll
  markedForDevelopment: boolean;     // the skill got its development tick
  messageId?: string;
}
```

#### Checks

**`coc7/roll-skill`** — `Coc7ActorTargetParams & Coc7CheckOptions & { skill: string }` → `Coc7CheckResult`. `skill` is a skill item id, a name (`Spot Hidden`, `Fighting (Brawl)`, case-insensitive) or a CoC ID (`i.skill.dodge`). Threshold = `item.system.value`. `canPush` needs the skill's push property, a failure and no fumble. The development tick (`system.flags.developement`) is set on a rolled success (no bonus or penalty dice) when `xpEnabled`, the difficulty is known, the roll is not blind and the skill allows XP.

**`coc7/roll-characteristic`** — `… & { characteristic: 'str' | 'con' | 'siz' | 'dex' | 'app' | 'int' | 'pow' | 'edu' | 'idea' | 'know' }` → `Coc7CheckResult`. `idea` rolls INT (name `Idea`), `know` rolls EDU (`Know`); otherwise `name` is the upper-case key. No development tick.

**`coc7/roll-attribute`** — `… & { attribute: 'luck' | 'sanity' }` → `Coc7CheckResult`. A plain Luck or SAN roll without any loss (the loss flow is `coc7/sanity-check`). Sanity is never pushable.

```json
{ "type": "coc7/roll-skill", "params": { "actorId": "abc123", "skill": "Spot Hidden", "bonusDice": 1, "showInChat": true } }
```

#### Attacks and damage

**`coc7/roll-attack`** — `Coc7ActorTargetParams & Coc7CheckOptions & { itemId: string; alternativeSkill?: boolean }` → `Coc7AttackRollResult`. `itemId` is a weapon item id or name. The check runs against the weapon's main skill, or the alternative skill (burst, automatic fire, thrown) with `alternativeSkill: true`. No target is resolved and no ammo is consumed.

```typescript
interface Coc7AttackRollResult extends Coc7CheckResult {
  weapon: {
    id: string; name: string;
    skill: { id: string; name: string; value: number };
    ranged: boolean; malfunction?: number; impaling: boolean;
    damage: { normal: string; long?: string; extreme?: string };   // damage bonus already applied, e.g. "1d6+1d4"
  };
  isMalfunction: boolean;   // total >= weapon.malfunction
  impale: boolean;          // extreme or critical success with an impaling weapon
}
```

**`coc7/roll-damage`** — `Coc7ActorTargetParams & { itemId: string; range?: 'normal' | 'long' | 'extreme'; successLevel?: 'regular' | 'hard' | 'extreme'; targetTokenId?: string; showInChat?: boolean }` → `Coc7DamageRollResult`. The formula is the band's damage plus the damage bonus (`addb` → the actor's full `db`, `ahdb` → half of it as the system's `halfDB` computes it). `successLevel: 'extreme'` maximizes the formula; an impaling weapon then adds a normal damage roll on top (the system leaves the damage bonus out of that extra roll). `targetTokenId` previews the total against the target's armor, a number or a rolled formula; nothing is applied. `showInChat` posts the Foundry roll with the flavor `<weapon> damage (<band>)`.

```typescript
interface Coc7DamageRollResult {
  actorId: string; tokenId?: string;
  weapon: { id: string; name: string };
  range: 'normal' | 'long' | 'extreme';
  formula: string;
  damageBonus: string;      // the term appended: "+1d4", "+1D2", "-1" or ""
  impale: boolean; maximized: boolean;
  dice: { formula: string; results: number[]; total: number }[];
  total: number;
  versusTarget?: { tokenId: string; name: string; armor: number; armorFormula?: string; wouldInflict: number };
  messageId?: string;
}
```

**`coc7/apply-damage`** — `Coc7ActorTargetParams & { damage?: number; heal?: number; ignoreArmor?: boolean; armor?: string | number }` → `Coc7ApplyDamageResult`. Exactly one of `damage` (≥ 1, before armor) or `heal` (≥ 1, capped at the maximum). Damage goes through the system's `actor.dealDamage` (armor subtracted unless `ignoreArmor`; `armor` overrides the sheet's value; Major Wound at damage ≥ half the maximum, with Prone; Unconscious / Dying at 0 HP; Dead at damage ≥ the maximum; under the pulp rule a CON check card instead). Healing goes through `setHp`. Vehicles have no hit points here.

```typescript
interface Coc7Conditions { criticalWounds: boolean; unconscious: boolean; dying: boolean; dead: boolean; prone: boolean; tempoInsane: boolean; indefInsane: boolean }

interface Coc7ApplyDamageResult {
  actorId: string; tokenId?: string;
  applied: number;          // damage that went through armor
  armorAbsorbed: number;
  healed: number;
  hpBefore: number; hpAfter: number; hpMax: number;
  majorWound: boolean; unconscious: boolean; dying: boolean; dead: boolean;
  conditions: Coc7Conditions;
}
```

#### Sanity

**`coc7/sanity-check`** — `Coc7ActorTargetParams & { lossPassed: string | number; lossFailed: string | number; reason?: string; difficulty?: Coc7DifficultyWire; bonusDice?: number; penaltyDice?: number; apply?: boolean; showInChat?: boolean }` → `Coc7SanityCheckResult`. The system's SAN check card flow without the card: the SAN roll (against `attribs.san.value`), then the loss — `lossPassed` on a success, `lossFailed` on a failure, the maximum of `lossFailed` on a fumble — capped by what the `reason` (a creature name) can still inflict (`maxLossToSanReason`), halved for a Mythos hardened investigator. `apply` (default true) writes what the system's `setSan` would, without its spend-Luck dialog: SAN, `dailyLoss`, the reason's running total, Temporary Insanity at 5+ in one go, Indefinite Insanity when `dailyLoss` reaches a `dailyLimit` above 0. Immune during a Bout of Madness (`immune: 'bout'`) or when the reason is exhausted (`'reason'`).

```typescript
interface Coc7SanityCheckResult {
  actorId: string; tokenId?: string;
  roll: Coc7CheckResult;                 // kind 'attribute', name 'Sanity'
  immune: 'none' | 'bout' | 'reason';
  lossFormula: string; lossRolled: number;
  lossApplied: number;                   // after the per-reason cap and Mythos hardening
  limitedByReason: boolean; mythosHardened: boolean;
  applied: boolean;                      // false with apply: false (sanAfter / dailyLoss are then projections)
  sanBefore: number; sanAfter: number; sanMax: number;
  dailyLoss: number; dailyLimit: number;
  temporaryInsanity: boolean;            // lost 5+ at once: an INT roll decides the bout of madness
  indefiniteInsanity: boolean; permanentInsanity: boolean;
  luckOfferSkipped: boolean;             // the pulp rule "Luck halves SAN loss" is on and was not offered
  messageId?: string;
}
```

**`coc7/bout-of-madness`** — `Coc7ActorTargetParams & { realTime?: boolean; duration?: number }` → `Coc7BoutOfMadnessResult`. `realTime` (default true) draws from the world's real-time bout table (rounds), `false` from the summary table (hours); an unset table (`'none'`) or one that does not resolve answers `Bout of Madness table is not configured`. Calls the system's `actor.enterBoutOfMadness`, which rolls the table, adds the drawn phobia or mania as a status item and sets Temporary Insanity for a real-time bout.

```typescript
interface Coc7BoutOfMadnessResult {
  actorId: string; tokenId?: string;
  name: string; description: string;    // the table result, enriched HTML flattened to text
  phobia: boolean; mania: boolean;
  realTime: boolean; duration: number;
  tempoInsane: boolean;
}
```

#### Luck, conditions and the sheet

**`coc7/luck`** — `Coc7ActorTargetParams & { action: 'spend' | 'set' | 'add'; amount: number }` → `{ actorId, tokenId?, action, before, after }`. `spend` goes through `spendLuck` (refused with `Not enough Luck: has <n>, needs <amount>`), `set` and `add` through `setLuck` (capped at 99). `amount` is an integer ≥ 0 (≥ 1 for `spend` / `add`).

**`coc7/set-condition`** — `Coc7ActorTargetParams & { condition: 'criticalWounds' | 'unconscious' | 'dying' | 'dead' | 'prone' | 'tempoInsane' | 'indefInsane'; active: boolean; realTime?: boolean; duration?: number }` → `{ actorId, tokenId?, conditions: Coc7Conditions, statuses: { id, name, phobia, mania }[] }`. `active: true` calls `conditionsSet` (with `realTime` / `duration`, which only matter for `tempoInsane`), `false` calls `conditionsUnset`; the system creates or deletes the status effect when status icons are enabled and sets the sheet flag otherwise. `statuses` lists the actor's phobia and mania items.

**`coc7/get-actor-summary`** — `Coc7ActorTargetParams` → `Coc7ActorSummary` (read-only).

```typescript
interface Coc7ActorSummary {
  id: string; name: string; type: string;
  characteristics: { key: 'str' | 'con' | 'siz' | 'dex' | 'app' | 'int' | 'pow' | 'edu'; label: string; value: number; half: number; fifth: number }[];
  attributes?: {                       // absent for vehicles
    hp: { value: number; max: number }; mp: { value: number; max: number };
    sanity: { value: number; max: number; dailyLoss: number; dailyLimit: number; mythosHardened: boolean };
    luck: number; mov: number; db: string; build: number; armor: string;
  };
  conditions: Coc7Conditions;
  statuses: { id: string; name: string; phobia: boolean; mania: boolean }[];
  skills: { id: string; name: string; value: number; half: number; fifth: number; base: string; specialization?: string; push: boolean; fighting: boolean; firearm: boolean; special: boolean; rare: boolean; development: boolean }[];   // sorted by name
  weapons: { id: string; name: string; skill?: { id; name; value }; alternativeSkill?: { id; name; value }; ranged: boolean; damage: { normal: string; long?: string; extreme?: string }; range: { normal: string; long?: string; extreme?: string }; usesPerRound: string; bullets?: number; ammo?: number; malfunction?: number; impaling: boolean; properties: string[] }[];
  spells: { id: string; name: string; costs: { hitPoints: string; magicPoints: string; sanity: string; power: string; others: string } }[];
  infos: { occupation: string; age: string; archetype?: string; organization?: string };
  creditRating?: number;               // the Credit Rating skill value when present
  creature?: { sanLoss: { passed: string; failed: string }; attacksPerRound: string };   // npc / creature
  vehicle?: { hp?: number; mov?: number; build?: number; armor?: number; crew: string; armed: boolean };
}
```

Containers answer `Actor type is not supported: container`.

#### Out of scope

Opposed and combined rolls, melee defense resolution, maneuvers, multiple-target or automatic fire, reload and ammunition, pushing as a system state (the agent re-rolls; `canPush` says when), the development phase, chases, the spend-Luck offer of the pulp SAN rule, Idea-roll clue handling, the system's own chat cards.

---

### Pathfinder 1st Edition (PF1)

PF1 commands run only when the **world's game system is `pf1`**. Two lines of the system are supported by the same commands: pf1 **11.x** on Foundry 12–13 (since 8.20.0, verified against the pf1 11.11 sources and live on Foundry 13.351) and pf1 **12.x** on Foundry 14 (since 8.22.0, written against the pf1 12.0 and 12.1 sources and **not yet verified in a live world**). Where the two differ it is said below. Each is a separate implementation under `src/systems/pf1/`; calling a `pf1/*` command in another world returns `Operation '<command>' is not supported by game system '<world-system>'`. pf1 13 and later are refused with `<command> supports pf1 11.x and 12.x; this world runs pf1 <version>`. Every actor-bound command addresses a world actor by `actorId` or one token's actor by `tokenId` (+ optional `sceneId`, default the active scene); results echo `actorId` and, when given, `tokenId`.

Checks and item use go through the system's own Actor and Item API (`rollAbilityTest`, `rollSkill`, `rollSavingThrow`, `rollCL`, `rollConcentration`, `ItemPF#use`, `applyDamage`, `setConditions`; on pf1 12 `system.rollAbility` and the spellcasting profile's `rollCasterLevel` / `rollConcentration`) with its dialogs skipped, so changes, conditional modifiers, wound thresholds, context notes, charges, spell slots and ammunition all apply as on the sheet. `showInChat` (default false) posts the **system's own card**; without it the roll is still fully evaluated by the system, only not posted.

`pf1/apply-damage`, `pf1/set-condition` and `pf1/use-item` run one at a time per actor (an unlinked token counts as its own actor): the system reads HP, charges and ammunition before writing them, so parallel calls on one actor would otherwise overwrite each other. Calls on different actors still run in parallel. Core commands that write the same actor (`update-actor`, effects, items) are not ordered against them.

Errors: `Either actorId or tokenId is required`, `Actor not found: <id>`, `Token not found on active scene: <id>` / `Token not found on scene <sceneId>: <id>`, `Token has no actor: <id>`, `Scene not found: <id>`, `No active scene`, `Actor has no ability scores: <name>`, `Actor has no saving throws: <name>`, `Actor has no skills: <name>`, `Skill not found: <skill>. …`, `Spellbook not in use: <id>. Spellbooks in use on <name>: …` (pf1 12: `Spellcasting profile not found: <id>. Profiles on <name>: …`), `Several items are named <name>: <ids>. Pass the item id`, `Item not found: <ref>`, `Action not found on <item>: <id>. Actions: …`, `Item cannot be used: <reason>` (no permission, disabled, not enough quantity, not enough charges or spell slots, no ammunition selected, not enough ammunition, action type not allowed, and on pf1 12 the spell is not prepared), `<item> does not use ammunition`, on pf1 12 `<item> has no actions to use` and `Too many targets for <item>: the action takes at most <n> and <m> are targeted. Target at most <n> tokens first`, `Item use was refused or cancelled …`, `Roll was cancelled …`, `Actor has no hit points: <name>`, `Exactly one of damage or heal is required`, `ratio and reduction apply to damage only`, `Unknown PF1 condition: <id>. Valid conditions: …`.

#### Shared shapes

```typescript
interface Pf1ActorTargetParams {
  actorId?: string;   // either this …
  tokenId?: string;   // … or a token's actor (an unlinked token takes the hit alone)
  sceneId?: string;   // scene of the token; default the active scene
}

type Pf1RollModeWire = 'publicroll' | 'gmroll' | 'blindroll' | 'selfroll';

interface Pf1CheckOptionsParams extends Pf1ActorTargetParams {
  bonus?: string | number;   // extra formula: 2, "1d4[Bless]"
  dc?: number;               // fills isSuccess
  takeX?: 10 | 20;           // Take 10 / Take 20
  rollMode?: Pf1RollModeWire;
  showInChat?: boolean;      // post the system's card; default false
}

interface Pf1RollResult {
  total: number;
  formula: string;
  dice: { type: string; count: number; results: number[] }[];   // kept results, dice nested in sizeRoll(…) included
}

interface Pf1D20RollResult extends Pf1RollResult {
  natural: number | null;    // the kept d20, or the Take 10/20 value; null without a d20
  isStatic: boolean;         // Take 10 / Take 20
}

interface Pf1CheckResult extends Pf1D20RollResult {
  actorId: string; tokenId?: string;
  kind: 'ability' | 'skill' | 'save' | 'caster-level' | 'concentration';
  id: string;                // str, per, crf.alchemy, fort, primary … (pf1 12: perception, craft.alchemy, the profile identifier)
  name: string;              // Strength, Perception, Craft (Alchemy), Fortitude, the spellbook's name
  dc?: number;
  isSuccess?: boolean;       // total ≥ dc; saves also succeed on a natural 20 and fail on a natural 1
  isNat20: boolean; isNat1: boolean;   // never on Take 10/20
  messageId?: string;
}

interface Pf1HealthStateWire {
  hp: { value: number; max: number; temp: number; nonlethal: number };
  vigor?: { value: number; max: number; temp: number };   // only under Wounds & Vigor
  wounds?: { value: number; max: number };                // only under Wounds & Vigor
}
```

#### Checks

**`pf1/roll-ability`** — `Pf1CheckOptionsParams & { ability: 'str' | 'dex' | 'con' | 'int' | 'wis' | 'cha' }` → `Pf1CheckResult`.

**`pf1/roll-skill`** — `Pf1CheckOptionsParams & { skill: string }` → `Pf1CheckResult`. `skill` is a skill id (`per`, `acr`, `crf.alchemy`) or, case-insensitively, the sheet name (`Perception`, `Craft (Alchemy)`, or the bare sub-skill name). pf1 12 renamed every id (`perception`, `acrobatics`, `craft.alchemy`, `knowledge.planes`); there the new ids are the ones reported, and the old ones are still accepted and mapped by the system's own table. `pf1/get-actor-summary` lists every skill with its id.

**`pf1/roll-save`** — `Pf1CheckOptionsParams & { save: 'fort' | 'ref' | 'will' }` → `Pf1CheckResult`. With a `dc`, a natural 20 always succeeds and a natural 1 always fails (Core Rulebook, Saving Throws), a rule the system leaves to the GM.

**`pf1/roll-caster-level`**, **`pf1/roll-concentration`** — `Pf1CheckOptionsParams & { spellbook?: string }` → `Pf1CheckResult`. On pf1 11 `spellbook` is `primary` (default), `secondary`, `tertiary` or `spelllike`; it must be in use, and the error lists the ones that are. On pf1 12 it is the identifier of a spellcasting profile: `primary` on an actor migrated from pf1 11, the class tag (`wizard`) on one made in pf1 12. Left out, an actor's only profile is used; with several the error lists them. `pf1/get-actor-summary` reports the identifiers under `spellbooks`.

```json
{ "type": "pf1/roll-skill", "params": { "actorId": "abc123", "skill": "Perception", "dc": 15, "showInChat": true } }
```

#### Item use

**`pf1/use-item`** — `Pf1UseItemParams` → `Pf1UseItemResult`. Runs `ItemPF#use` without dialogs: weapons, attacks, spells, consumables (potions, wands, scrolls), feats and any item with actions. The default (or given) action runs as a **full attack** with every iterative; Haste, Rapid Shot and Manyshot cannot be asked for (pf1 11.11 adds them only in its attack dialog; pf1 12 switches them, Power Attack and Deadly Aim on by itself for an actor that carries the matching change flag). Measured templates are never placed (they need a canvas click). The system sees the **GM's current targets**, so target first with `set-token-target` / `set-targets`. Attacks are reported, not judged against AC.

On pf1 12: the system's target selector (actions with a distance between targets) is skipped; a use is refused with `Too many targets for …` while the GM targets more tokens than the action's target limit, because the system would stop at a token picker that no option closes (defeated tokens are not counted); an item without actions is refused with `<item> has no actions to use` (pf1 11 posts its description card); an unprepared spell is refused by the system. A name finds only items the actor carries directly: one inside a container needs its id.

```typescript
interface Pf1UseItemParams extends Pf1ActorTargetParams {
  item: string;              // item id, or its name (case-insensitive; an ambiguous name is refused)
  actionId?: string;         // default: the item's first action
  cost?: number;             // charge / slot cost override; 0 spends nothing, a negative cost restores charges
  rollMode?: Pf1RollModeWire;
  showInChat?: boolean;
  powerAttack?: boolean;     // Power Attack on a melee attack, Deadly Aim on a ranged one
  primaryAttack?: boolean; pointBlankShot?: boolean;
  flanking?: boolean; highGround?: boolean; charge?: boolean;
  clCheck?: boolean;         // roll a caster level check with the spell
  ammo?: string;             // ammunition item id; saved as the weapon's default ammunition before the attack. Refused for an action that uses no ammunition and for an item the actor does not carry (8.22.0; before, the option had no effect)
}

interface Pf1AttackResult {
  label: string | null;
  attack?: Pf1D20RollResult & { isThreat: boolean; isNat1: boolean };   // isThreat: natural roll inside the critical range
  critConfirm?: Pf1D20RollResult;          // rolled by the system on a threat (never for maneuvers)
  damage: (Pf1RollResult & { types: string[] })[];      // damage types: slashing, fire, …
  damageTotal: number;                     // normal damage, minimum 1
  critDamage: (Pf1RollResult & { types: string[] })[];
  critDamageTotal?: number;                // the whole damage of a confirmed critical, normal damage included
  nonlethal: boolean;
}

interface Pf1UseItemResult {
  actorId: string; tokenId?: string;
  item: { id: string; name: string; type: string };
  action?: { id: string; name: string };
  attacks: Pf1AttackResult[];              // empty for an item without attack or damage rolls
  save?: { dc: number; type?: string };    // actions with a saving throw
  messageId?: string;
}
```

```json
{ "type": "pf1/use-item", "params": { "tokenId": "tok1", "item": "Longsword", "powerAttack": true, "flanking": true } }
```

#### Damage and healing

**`pf1/apply-damage`** — `Pf1ActorTargetParams & { damage?: number; heal?: number; nonlethal?: boolean; asWounds?: boolean; reduction?: number; ratio?: number }` → `Pf1ApplyDamageResult`. Exactly one of `damage` or `heal` (positive integers). Goes through `ActorPF#applyDamage`: temporary HP absorb damage first, nonlethal damage is tracked separately, healing also heals nonlethal damage when the system's dual-heal setting is on, and Wounds & Vigor is used when the world's health settings enable it for the actor (`asWounds` sends damage straight to Wounds). `ratio` (0.5 half, 1.5 vulnerable) applies first, then `reduction` (DR / energy resistance as an amount); both are refused with `heal`.

```typescript
interface Pf1ApplyDamageResult {
  actorId: string; tokenId?: string;
  applied: boolean;          // false when the health did not change (nothing left after ratio / reduction, healing at full HP)
  before: Pf1HealthStateWire;
  after: Pf1HealthStateWire;
}
```

#### Conditions

**`pf1/set-condition`** — `Pf1ActorTargetParams & { condition: string; active: boolean }` → `{ actorId; tokenId?; condition: string; active: boolean; changed: boolean; conditions: string[] }`. `condition` is any id of `pf1.registry.conditions` (`shaken`, `flatFooted`, `prone`, …; case-insensitive, so module-added conditions work). Enabling one condition of a track (fear, lethargy, dying) clears the others; an immune actor keeps `active: false`. `conditions` lists every active condition afterwards.

#### Summary

**`pf1/get-actor-summary`** — `Pf1ActorTargetParams` → `Pf1ActorSummary`. The normalized sheet from the actor's prepared data. Haunts, traps and vehicles answer what they have, with nulls and empty lists for the rest. On pf1 12 `spellbooks` are the spellcasting profiles, skill ids are the new ones, `alignment` is the base alignment (not one an item changes) and what sits inside containers is left out, as pf1 11 leaves it out.

```typescript
interface Pf1ActorSummary {
  actorId: string; tokenId?: string;
  name: string; type: string;
  level: number | null; cr: number | null; alignment: string | null;
  abilities: Partial<Record<'str' | 'dex' | 'con' | 'int' | 'wis' | 'cha', { total: number | null; mod: number | null; damage: number; drain: number }>>;
  health: Pf1HealthStateWire | null;
  ac: { normal: number | null; touch: number | null; flatFooted: number | null };
  cmb: number | null; cmd: number | null; cmdFlatFooted: number | null;
  bab: number | null; initiative: number | null; sr: number | null;
  saves: Partial<Record<'fort' | 'ref' | 'will', number | null>>;
  speed: Record<string, number>;           // land, fly, swim, … (only the modes above 0)
  conditions: string[];
  classes: { id: string; name: string; level: number | null }[];
  skills: { id: string; name: string; mod: number | null; rank: number; classSkill: boolean; trainedOnly: boolean }[];
  spellbooks: { id: string; name: string; class: string; casterLevel: number | null; concentration: number | null }[];   // in use only
  spells: { id: string; name: string; level: number | null; spellbook: string; prepared: number | null; preparedMax: number | null }[];
  usableItems: { id: string; name: string; type: string; actions: { id: string; name: string }[] }[];   // the ids pf1/use-item takes
  activeBuffs: { id: string; name: string; level: number | null }[];
}
```

#### Core commands in a pf1 world

`roll-initiative` and `roll-all-initiative` skip the system's initiative dialog (since 8.20.0); on pf1 12 they ignore `formula`, because the system's combat no longer takes a formula override. `filter-items` reads pf1 12's `{ base, unit }` prices (the base price, without the masterwork and enhancement value the system adds). `filter-actors` reads the pf1 forms of CR (`details.cr.total`, compendium data `details.cr.base`), AC (`attributes.ac.normal.total`) and level (`details.level.value`). Its `cr` bounds take the D&D steps; pf1's 1/3 and 1/6 (stored as 0.3375 and 0.1625) fall inside a range such as 0.25–0.5.

An item's **script calls** (`system.scriptCalls`, an array on pf1 11 and a record on pf1 12) are JavaScript, or a macro reference, that the system runs on item use, equip, toggle, quantity and level changes. Since 8.22.0 writing one through any command (items, actors with their items, tokens, effect changes, document import, compendium writes) needs "Allow Script Macros" and is otherwise refused with `Script macros are disabled: <path> makes Pathfinder 1e run JavaScript` (or `… run a macro`); a call the item already holds stays editable while its value does not change.

Out of scope for now: a single attack instead of the full attack; Haste, Rapid Shot and Manyshot; judging attacks against a target's AC; DR / ER by damage type (pass the amount as `reduction`); combat maneuvers as their own command (maneuver attack items work through `pf1/use-item`); spell preparation and resting.

### Daggerheart

Daggerheart commands run only when the **world's game system is `daggerheart`** (the Foundryborne system). Since 8.21.0, written against the daggerheart **2.13.4** sources for Foundry 14 and **not yet verified in a live world**. Each is a separate implementation under `src/systems/daggerheart/`; calling a `daggerheart/*` command in another world returns `Operation '<command>' is not supported by game system '<world-system>'`. The system's Foundry 13 line (another roll and action API) is refused with `<command> supports daggerheart 2.x on Foundry 14+; this world runs daggerheart <version> on Foundry <generation>`.

Rolls, action use, damage and resources go through the system's own API (`actor.rollTrait`, `actor.diceRoll`, `action.use`, `actor.takeDamage`, `actor.modifyResource`, `actor.toggleStatusEffect`) with its dialogs skipped, so the world's automation settings, resistances and thresholds apply. `showInChat` (default false) posts the **system's own card**. Hit points, stress and armor are counted in **marked slots**, the way the system stores them: 0 is unharmed, `max` is the last slot.

`daggerheart/apply-damage`, `daggerheart/modify-resources`, `daggerheart/set-condition` and `daggerheart/use-action` run one at a time per actor (an unlinked token counts as its own actor): the system computes new resource values from the current ones, so parallel calls on one actor would otherwise overwrite each other. Core commands that write the same actor are not ordered against them.

Errors: `Either actorId or tokenId is required`, `Actor not found: <id>`, `Token not found on active scene: <id>` / `Token not found on scene <sceneId>: <id>`, `Token has no actor: <id>`, `Scene not found: <id>`, `No active scene`, `trait is required to roll for a character: <name>`, `Only characters roll traits; <name> is a <type>: omit trait`, `Experience not found: <experience>. Experiences of <name>: …`, `Roll was cancelled (a module hook refused it or the system could not build it)`, `Item not found: <item>`, `Item has no usable actions on <actor>: <item>`, `<item> has several actions, pass action: <name> (<id>), …`, `Action not found on <item>: <action>. Its actions: …`, `<name> (<type>) has no attack of its own`, `The system did not run the action: …`, `<name> (<type>) cannot take damage: it has no hit points or stress`, `Only characters reduce damage with armor; <name> is a <type>`, `Not enough armor slots: <name> has <n> unmarked, needs <m>`, `<name> (<type>) has no <resource>. It has: …`, `Not enough Fear: has <n>, needs <amount>`, `Fear cannot exceed <max>: got <amount>`, `Unknown Daggerheart condition: <condition>. Valid conditions: …`, `No combat is open in the combat tracker`, `Combatant not found in combat <id>: <combatantId>`, `No combatant for token <id> in combat <id>` / `No combatant for actor <id> in combat <id>`, and validation errors prefixed with the field name.

#### Shared shapes

```typescript
interface DaggerheartActorTargetParams {
  actorId?: string;   // either this …
  tokenId?: string;   // … or a token's actor (an unlinked token is hit alone)
  sceneId?: string;   // scene of the token; default the active scene
}

type DaggerheartTrait = 'agility' | 'strength' | 'finesse' | 'instinct' | 'presence' | 'knowledge';

interface DaggerheartRollOptionsParams extends DaggerheartActorTargetParams {
  difficulty?: number;                        // fills isSuccess
  advantage?: 'advantage' | 'disadvantage';   // characters add / subtract a d6; adversaries roll two d20, keep one
  applyResources?: boolean;                   // default true: the world's Hope/Fear automation applies
  showInChat?: boolean;                       // post the system's card; default false
}

interface DaggerheartRollResult {
  kind: 'duality' | 'd20';                    // duality: characters; d20: adversaries
  total: number;
  formula: string;
  isCritical: boolean;
  hope?: { faces: number; value: number };    // duality
  fear?: { faces: number; value: number };    // duality
  result?: 'hope' | 'fear' | 'critical';      // duality; critical when the dice match
  advantageDie?: { faces: number; value: number };
  d20?: number;                               // d20: the kept die
  advantage?: 'advantage' | 'disadvantage';
  modifiers: { label: string; value: number }[];
  difficulty?: number;
  isSuccess?: boolean;                        // only with a difficulty or targets
  messageId?: string;                         // only with showInChat
}

interface DaggerheartResourceState {          // only the resources the actor has
  hitPoints?: { value: number; max: number }; // value = marked slots
  stress?: { value: number; max: number };
  hope?: { value: number; max: number };
  armor?: { value: number; max: number };     // characters
}
```

#### Rolls

**`daggerheart/roll-trait`** — `DaggerheartRollOptionsParams & { trait: DaggerheartTrait; experiences?: string[] }` → `DaggerheartRollResult & { actorId; tokenId?; actionType: 'action'; trait; experiences: { id; name; value }[] }`. Characters only. `experiences` are ids or names; they are added as modifiers, and the Hope an experience costs is **not** charged (the system charges it in the dialog this command skips): spend it with `daggerheart/modify-resources`.

**`daggerheart/roll-reaction`** — the same params with `trait` optional → the same result with `actionType: 'reaction'`. A character names its `trait`; an adversary omits it and rolls a d20. Reaction rolls never change Hope or Fear.

```json
{ "type": "daggerheart/roll-trait", "params": { "actorId": "abc123", "trait": "agility", "difficulty": 14, "experiences": ["Sailor"] } }
{ "type": "daggerheart/roll-reaction", "params": { "tokenId": "tok1", "difficulty": 12 } }
```

#### Actions

**`daggerheart/use-action`** — `DaggerheartActorTargetParams & { item?: string; action?: string; attack?: boolean; advantage?; rollDamage?: boolean; applyResources?: boolean; showInChat?: boolean }`. Pass `item` (id or name) or `attack: true` (the actor's own attack: an adversary's attack, a character's unarmed strike). An item with several actions needs `action` (id or name). The action runs its own workflow against the **GM's current targets** (`set-token-target`). With the system's default settings `use` rolls only the attack; `rollDamage: true` forces the damage roll the way the chat card's button does. Damage is never applied by this command.

```typescript
interface DaggerheartUseActionResult {
  actorId: string; tokenId?: string;
  item?: { id: string; name: string; type: string };
  action: { id: string; name: string; type: string };
  roll?: DaggerheartRollResult;               // absent for an action without a roll
  targets: { tokenId: string; name: string; difficulty?: number; hit: boolean }[];
  damage?: { total: number; formula: string; types: string[] };   // rolled, not applied
  messageId?: string;
}
```

```json
{ "type": "daggerheart/use-action", "params": { "actorId": "abc123", "item": "Longsword", "rollDamage": true } }
{ "type": "daggerheart/use-action", "params": { "tokenId": "tok7", "attack": true, "advantage": "advantage" } }
```

#### Damage and resources

**`daggerheart/apply-damage`** — `DaggerheartActorTargetParams & { damage: number; types?: ('physical' | 'magical')[]; armorSlots?: number; askPlayer?: boolean }`. Goes through `takeDamage`: resistance, immunity and flat reduction, then the thresholds (minor 1, major 2, severe 3 hit points; massive 4 under the variant rule). For a character the system normally asks the owner how to reduce the damage in a dialog it waits on for 30 seconds; this command opens it only with `askPlayer: true`. `armorSlots` marks that many armor slots and lowers the hit points marked by as many (never more than the hit would mark). `armorSlots` and `askPlayer` are mutually exclusive.

```typescript
interface DaggerheartApplyDamageResult {
  actorId: string; tokenId?: string;
  applied: boolean;            // false: a hook cancelled it, the owner gave no answer, or nothing changed
  damage: number;
  reducedDamage: number;       // after resistance, immunity and flat reduction
  severity: 'none' | 'minor' | 'major' | 'severe' | 'massive';   // the threshold reached before armor
  hitPointsMarked: number;
  stressMarked: number;
  armorSlotsMarked: number;
  before: DaggerheartResourceState;
  after: DaggerheartResourceState;
}
```

**`daggerheart/modify-resources`** — `DaggerheartActorTargetParams & { hitPoints?: number; stress?: number; hope?: number; armor?: number }` → `{ actorId; tokenId?; before; after }`. Signed changes: `+1` marks a hit point, stress or armor slot, `-1` clears one; `+1` hope gains a Hope. Values are clamped to 0..max, and stress pushed past its maximum marks a hit point instead.

**`daggerheart/fear`** — `{ action: 'get' | 'add' | 'spend' | 'set'; amount?: number }` → `{ before: number; value: number; max: number }`. The GM's Fear pool; `add` stops at the maximum.

```json
{ "type": "daggerheart/apply-damage", "params": { "actorId": "abc123", "damage": 15, "types": ["physical"], "armorSlots": 1 } }
{ "type": "daggerheart/modify-resources", "params": { "actorId": "abc123", "hope": -1, "stress": 1 } }
{ "type": "daggerheart/fear", "params": { "action": "spend", "amount": 2 } }
```

#### Conditions, spotlight, summary

**`daggerheart/set-condition`** — `DaggerheartActorTargetParams & { condition: string; active: boolean }` → `{ actorId; tokenId?; condition; active; changed; conditions: string[] }`. `condition` is any id of `CONFIG.statusEffects` (`vulnerable`, `hidden`, `restrained` and the defeated states), case-insensitive.

**`daggerheart/spotlight`** — `{ combatantId?: string; tokenId?: string; actorId?: string; clear?: boolean }` (exactly one) → `{ combatId: string; spotlight: { combatantId; name; tokenId?; actorId?; actionTokens? } | null; changed: boolean }`. Works on the combat open in the GM's tracker, through the system's own method, so spotlight countdowns, action tokens and effects that end when the actor acts follow. Daggerheart has no initiative: `roll-initiative`, `next-turn` and `previous-turn` have no meaning in it.

**`daggerheart/get-actor-summary`** — `DaggerheartActorTargetParams` → `{ actorId; tokenId?; name; type; level; tier; traits; evasion; proficiency; difficulty; adversaryType; damageThresholds: { major; severe } | null; resources: DaggerheartResourceState; experiences: { id; name; value }[]; conditions: string[]; attack: { id; name; type } | null; items: { id; name; type; equipped?; inVault?; actions: { id; name; type }[] }[] }`. Fields an actor type lacks are null or empty; `items` lists every item that offers at least one action, with the ids `daggerheart/use-action` takes.

#### Core commands in a Daggerheart world

Token, scene and combat results show `hp` and `ac` as null for Daggerheart actors, and `filter-actors` does not read their level, tier or hit points: use `daggerheart/get-actor-summary`.

Daggerheart stores code in its action data: a trigger's `command` (`system.actions.<id>.triggers[].command`, `system.attack.triggers[].command`) is JavaScript the system runs on rolls and damage, and a macro action's `macro` names a Macro it executes. Without **Allow Script Macros** every core write path refuses them with `Script macros are disabled: <path> makes Daggerheart run JavaScript` (or `run a macro`); an action that already holds one stays editable as long as that value does not change.

Out of scope for now: applying an action's damage, saves and effects to its targets; countdowns; death moves; rests and downtime; level-up; beastform; tag team and group rolls.

## Error Handling

On error, response includes `success: false` and `error` message:

```json
{
  "id": "123",
  "success": false,
  "error": "Actor not found: invalid-id"
}
```

Common errors:
- Actor/Item/Scene/Combat not found (`… not found: <id>`)
- Invalid parameters. Commands added in 8.19.0 validate strictly: a wrong type, an unknown enum or registry id (animation, effect, weather, vision mode, …) or an out-of-range number is refused with the field and the reason, instead of being clamped or ignored the way the core would
- A feature the running Foundry version does not have: `<Feature> require(s) Foundry <N> or newer` (e.g. regions on 11, combatant groups on 12, scene levels below 14) or `Measured templates are not available in Foundry 14 or newer; use regions`
- Combat not started (for turn navigation)
- Permission denied
- `Script macros are disabled…` — the GM's **Allow Script Macros** setting is off and the command would make JavaScript run: a script macro, a script region behavior, an imported script macro, data that DAE / Midi-QOL / Item Macro execute later (the message names the path and the module), or DAE's `dae.eval(` anywhere in the params
