# WebSocket API

The module connects to your server as a WebSocket **client**. Your server sends commands, Foundry executes them and returns results.

## Connection

- Foundry connects to: `ws://your-server:port/ws`
- Protocol: JSON messages
- Auto-reconnect: Configurable interval and max attempts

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

---

## Commands Reference

### Dice Rolling

#### roll-dice

Execute arbitrary dice formula.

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

#### roll-skill

Roll D&D 5e skill check.

**Params:**
```typescript
interface RollSkillParams {
  actorId: string;
  skill: SkillKey;       // See skill keys table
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
{ "id": "2", "type": "roll-skill", "params": { "actorId": "abc123", "skill": "ste" } }
```

---

#### roll-save

Roll D&D 5e saving throw.

**Params:**
```typescript
interface RollSaveParams {
  actorId: string;
  ability: AbilityKey;   // "str", "dex", "con", "int", "wis", "cha"
  showInChat?: boolean;
}
```

---

#### roll-ability

Roll D&D 5e ability check.

**Params:**
```typescript
interface RollAbilityParams {
  actorId: string;
  ability: AbilityKey;
  showInChat?: boolean;
}
```

---

#### roll-attack

Roll attack with weapon/spell.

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

---

#### roll-damage

Roll damage for weapon/spell.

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

### Actor Management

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
  actorId: string;
  name?: string;
  img?: string;
  folder?: string;
  system?: object;        // Partial update of system data
}
```

**Result:** `ActorResult`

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

### Journal Management

#### create-journal

Create new journal entry.

**Params:**
```typescript
interface CreateJournalParams {
  name: string;
  folder?: string;              // Folder ID
  content?: string;             // HTML content for first page
  pageType?: "text" | "image" | "video";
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
  type?: "text" | "image" | "video";
  content?: string;              // HTML for text pages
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

#### get-combat-state

Get current combat state.

**Params:** `CombatIdParams`

**Result:** `CombatResult`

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

Place token on scene.

**Params:**
```typescript
interface CreateTokenParams {
  actorId: string;
  x: number;
  y: number;
  sceneId?: string;      // Defaults to active scene
  hidden?: boolean;
  elevation?: number;
  rotation?: number;     // Degrees
  scale?: number;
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

Move token to new position.

**Params:**
```typescript
interface MoveTokenParams {
  tokenId: string;
  x: number;
  y: number;
  sceneId?: string;
  elevation?: number;
  rotation?: number;
  animate?: boolean;     // Default: true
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

### Scene Management

#### get-scene

Get detailed information about a scene, including grid, darkness, notes, walls, lights, tiles, drawings, regions, and tokens with grid coordinates.

**Params:**
```typescript
interface GetSceneParams {
  sceneId?: string;      // Defaults to active scene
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
}

interface SceneNote {
  x: number;
  y: number;
  text: string;
  label: string;
  entryId: string | null;
}

interface SceneWall {
  c: number[];           // [x1, y1, x2, y2]
  move: number;          // 0 = none, 20 = blocks movement
  sense: number;         // 0 = none, 20 = blocks vision
  door: number;          // 0 = wall, 1 = door, 2 = secret door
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
      { "c": [0, 0, 4000, 0], "move": 20, "sense": 20, "door": 0 },
      { "c": [800, 500, 800, 700], "move": 20, "sense": 20, "door": 1 }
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
    ]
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

### Item Management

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
        "activityTypes": ["attack", "damage"]
      }
    ]
  }
}
```

---

#### use-item

Use/activate an item (cast spell, use consumable, attack with weapon).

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
}

interface ActivityInfo {
  id: string;
  name: string;
  type: string;
}
```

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

#### activate-item

Activate an item natively, triggering the full Foundry automation pipeline. Unlike `use-item`, this command does **not** suppress hooks or dialogs, allowing automation modules like **Midi-QOL** to intercept the call and execute the full combat sequence (attack roll → AC check → damage → HP reduction → effects).

Supports programmatic targeting — set `targetTokenIds` so automation modules know which tokens to resolve attacks against.

**Params:**
```typescript
interface ActivateItemParams {
  actorId: string;           // ID of the actor using the item
  itemId: string;            // ID of the item in the actor's inventory
  activityId?: string;       // Specific activity ID (D&D 5e 2024 activities system)
  activityType?: string;     // Activity type filter: "attack", "damage", "save", "heal", "check", "utility"
  targetTokenIds?: string[]; // Token IDs on the active scene to set as targets before activation
}
```

**Result:**
```typescript
interface ActivateItemResult {
  itemId: string;            // ID of the used item
  itemName: string;          // Display name of the item (e.g., "Longsword", "Fireball")
  itemType: string;          // Item type: "weapon", "spell", "consumable", "equipment", "feat", etc.
  activityUsed?: ActivityInfo; // Present when item has D&D 5e activities. Absent when item has no activities.
  activated: boolean;        // Always true on success
  targetsSet: number;        // Number of targets set before activation (0 if targetTokenIds not provided)
  rolls: RollResult[];       // Dice rolls returned by Foundry's native item.use() / activity.use()
  chatMessageId?: string;    // ID of the chat message created in Foundry. Present when Foundry creates a chat card.
  workflow?: MidiWorkflowResult; // Midi-QOL automation results. ONLY present when Midi-QOL module is installed and active.
}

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
| `workflow` | Midi-QOL module is installed, active, and completed | Midi-QOL not installed, inactive, or timed out (5s) |
| `workflow.attackTotal` | Attack item (weapon, spell attack) | Non-attack items (potion, spell with save only) |
| `workflow.damageTotal` | Attack hit or AoE damage applied | Attack missed with no damage |

**Difference from `use-item`:**

| | `use-item` | `activate-item` |
|---|---|---|
| Foundry hooks | Suppressed (`configure: false`, `shiftKey: true`) | Native (not suppressed) |
| Midi-QOL | Does not trigger | Full automation pipeline |
| Targeting | Not supported | `targetTokenIds` sets targets before activation |
| Returns rolls | Always (from suppressed Foundry call) | From native call + Midi-QOL workflow data |
| Dialogs | Suppressed | May appear (native Foundry behavior) |
| Use case | Silent/programmatic operations | Combat actions, spellcasting, item usage with full visualization |

**Midi-QOL detection:** The module checks `game.modules.get('midi-qol')?.active` before activation. If Midi-QOL is active, it registers a `Hooks.once('midi-qol.RollComplete')` listener before calling `use()`, then awaits the workflow result with a 5-second timeout. If Midi-QOL is not installed, no hooks are registered and `workflow` will be absent — zero overhead.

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

// Response — attack HIT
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

// Response — 2 failed saves, 1 saved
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

// Response — no targets, basic rolls only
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

### Effect Management

#### get-actor-effects

Get all active effects on an actor.

**Params:**
```typescript
interface GetActorEffectsParams {
  actorId: string;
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
  actorId: string;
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
  actorId: string;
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
  actorId: string;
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
  actorId: string;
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
- Actor/Item/Scene/Combat not found
- Invalid parameters
- Combat not started (for turn navigation)
- Permission denied