# World Data API

The module periodically sends world data to your server via HTTP POST requests.

## Endpoints

Your server must implement these endpoints:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/update` | POST | Receives world data updates |
| `/update-compendium` | POST | Receives compendium data |

---

## POST /update

Receives complete world state.

### Request

```http
POST /update HTTP/1.1
Content-Type: application/json
```

### Request Body

```typescript
interface WorldData {
  world: WorldInfo;
  counts: DataCounts;
  journals: JournalData[];
  actors: ActorData[];
  scenes: SceneData[];
  items: ItemData[];
  compendiumMeta: CompendiumMetadata[];
}
```

### WorldInfo

```typescript
interface WorldInfo {
  id: string;           // World ID
  title: string;        // World name
  system: string;       // Game system ID (e.g., "dnd5e")
  systemVersion: string;
  foundryVersion: string;
}
```

### DataCounts

```typescript
interface DataCounts {
  journals: number;
  actors: number;
  items: number;
  scenes: number;
}
```

### JournalData

```typescript
interface JournalData {
  id: string;
  uuid: string;          // Foundry UUID (e.g., "JournalEntry.abc123")
  name: string;
  folder: string | null; // Folder name, not ID
  pages: JournalPageData[];
}

interface JournalPageData {
  id: string;
  name: string;
  type: string;          // "text", "image", "video"
  text: string | null;   // HTML content
  markdown: string | null;
}
```

### ActorData

```typescript
interface ActorData {
  id: string;
  uuid: string;
  name: string;
  type: string;          // "character", "npc", "vehicle", etc.
  folder: string | null;
  img: string;           // Token/avatar image path
  system: object;        // System-specific data (D&D 5e stats, etc.)
  items: ItemData[];     // Actor's inventory
}
```

### SceneData

```typescript
interface SceneData {
  id: string;
  uuid: string;
  name: string;
  active: boolean;       // Currently active scene
  folder: string | null;
  img: string;           // Background image
  width: number;         // Scene dimensions in pixels
  height: number;
  grid: SceneGrid;       // Grid configuration
  darkness: number;      // Darkness level (0 = bright, 1 = fully dark)
  notes: SceneNote[];    // Map pins / notes
  walls: SceneWall[];    // Wall segments (movement, vision, doors)
  lights: SceneLight[];  // Light sources
  tiles: SceneTile[];    // Tile images (furniture, decorations)
  drawings: SceneDrawing[]; // Drawn shapes and text
  regions: SceneRegion[];   // Named regions (v13)
}

interface SceneGrid {
  size: number;          // Grid size in pixels (default: 100)
  type: number;          // 1 = square, 2 = hex rows, 3 = hex columns, etc.
  units: string;         // Distance units (e.g., "ft", "m")
  distance: number;      // Distance per grid square (e.g., 5 for 5ft)
}

interface SceneNote {
  x: number;             // X position in pixels
  y: number;             // Y position in pixels
  text: string;          // Note text content
  label: string;         // Display label
  entryId: string | null; // Linked journal entry ID (null if unlinked)
}

interface SceneWall {
  c: number[];           // Coordinates [x1, y1, x2, y2]
  move: number;          // Movement restriction (0 = none, 20 = normal)
  sense: number;         // Sensory restriction (0 = none, 20 = normal)
  door: number;          // Door type (0 = none, 1 = door, 2 = secret)
}

interface SceneLight {
  x: number;             // Position in pixels
  y: number;
  bright: number;        // Bright light radius in grid units
  dim: number;           // Dim light radius in grid units
  color: string | null;  // Light color (e.g., "#ff9900"), null = white
  angle: number;         // Emission angle in degrees (360 = omnidirectional)
  walls: boolean;        // Whether light is blocked by walls
  hidden: boolean;       // Hidden from players
}

interface SceneTile {
  x: number;             // Position in pixels
  y: number;
  width: number;         // Size in pixels
  height: number;
  img: string;           // Image file path
  hidden: boolean;
  elevation: number;     // Layer/elevation level
  rotation: number;      // Rotation in degrees
}

interface SceneDrawing {
  x: number;             // Position in pixels
  y: number;
  shape: {
    type: string;        // "r" = rectangle, "e" = ellipse, "p" = polygon, "f" = freehand
    width: number;
    height: number;
    points: number[];    // Vertex coordinates for polygon/freehand [x1,y1,x2,y2,...]
  };
  text: string;          // Text content (may be empty)
  hidden: boolean;
  fillColor: string | null;
  strokeColor: string | null;
}

interface SceneRegion {
  id: string;
  name: string;          // Human-readable name (e.g., "Throne Room", "Trap Zone")
  color: string | null;
  shapes: Array<{ type: string }>;  // Geometric shapes defining the region
}
```

### ItemData

```typescript
interface ItemData {
  id: string;
  uuid?: string;
  name: string;
  type: string;          // "weapon", "spell", "feat", etc.
  img: string;
  folder?: string | null;
  system: object;        // System-specific data
}
```

### CompendiumMetadata

```typescript
interface CompendiumMetadata {
  id: string;            // Pack ID (e.g., "dnd5e.monsters")
  label: string;         // Display name
  type: string;          // "Actor", "Item", "JournalEntry", etc.
  system: string;        // Game system
  packageName: string;   // Source module/system
  documentCount: number;
}
```

### Example Request

```json
{
  "world": {
    "id": "my-campaign",
    "title": "Dragon's Lair Campaign",
    "system": "dnd5e",
    "systemVersion": "3.0.0",
    "foundryVersion": "12.331"
  },
  "counts": {
    "journals": 15,
    "actors": 23,
    "items": 45,
    "scenes": 8
  },
  "journals": [
    {
      "id": "abc123",
      "uuid": "JournalEntry.abc123",
      "name": "Session Notes",
      "folder": "Campaign",
      "pages": [
        {
          "id": "page1",
          "name": "Session 1",
          "type": "text",
          "text": "<h2>The Adventure Begins</h2><p>...</p>",
          "markdown": null
        }
      ]
    }
  ],
  "actors": [
    {
      "id": "actor1",
      "uuid": "Actor.actor1",
      "name": "Gandalf",
      "type": "character",
      "folder": "Players",
      "img": "tokens/wizard.png",
      "system": {
        "abilities": {
          "str": { "value": 10 },
          "dex": { "value": 14 },
          "con": { "value": 12 },
          "int": { "value": 18 },
          "wis": { "value": 16 },
          "cha": { "value": 14 }
        },
        "attributes": {
          "hp": { "value": 45, "max": 45 },
          "ac": { "value": 15 }
        }
      },
      "items": [
        {
          "id": "item1",
          "name": "Staff of Power",
          "type": "weapon",
          "img": "items/staff.png",
          "system": { "damage": "1d6+2" }
        }
      ]
    }
  ],
  "scenes": [
    {
      "id": "scene1",
      "uuid": "Scene.scene1",
      "name": "Tavern - Ground Floor",
      "active": true,
      "folder": "Locations",
      "img": "scenes/tavern.jpg",
      "width": 4000,
      "height": 3000,
      "grid": { "size": 100, "type": 1, "units": "ft", "distance": 5 },
      "darkness": 0.3,
      "notes": [
        { "x": 500, "y": 300, "text": "Bar counter", "label": "Bar", "entryId": null },
        { "x": 1200, "y": 800, "text": "Secret trapdoor to cellar", "label": "Trapdoor", "entryId": "journal-cellar" }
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
      ]
    }
  ],
  "items": [],
  "compendiumMeta": [
    {
      "id": "dnd5e.monsters",
      "label": "Monsters (SRD)",
      "type": "Actor",
      "system": "dnd5e",
      "packageName": "dnd5e",
      "documentCount": 325
    }
  ]
}
```

---

## POST /update-compendium

Receives full compendium pack contents.

### Request Body

```typescript
interface CompendiumRequest {
  packId: string;
  data: CompendiumData;
}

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
  system?: object;           // For Actors, Items
  items?: ItemData[];        // For Actors (inventory)
  pages?: JournalPageData[]; // For JournalEntries
}
```

### Example Request

```json
{
  "packId": "dnd5e.monsters",
  "data": {
    "id": "dnd5e.monsters",
    "label": "Monsters (SRD)",
    "type": "Actor",
    "system": "dnd5e",
    "documentCount": 2,
    "documents": [
      {
        "id": "goblin",
        "uuid": "Compendium.dnd5e.monsters.Actor.goblin",
        "name": "Goblin",
        "type": "npc",
        "img": "monsters/goblin.png",
        "system": {
          "abilities": { "str": { "value": 8 }, "dex": { "value": 14 } },
          "attributes": { "hp": { "value": 7, "max": 7 }, "ac": { "value": 15 } }
        },
        "items": [
          { "id": "scimitar", "name": "Scimitar", "type": "weapon", "img": "", "system": {} }
        ]
      }
    ]
  }
}
```

---

## Response

Your server should return:

| Status | Meaning |
|--------|---------|
| `200 OK` | Data received successfully |
| `4xx/5xx` | Error (module will log and retry) |

Response body is ignored by the module.