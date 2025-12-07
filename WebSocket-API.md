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