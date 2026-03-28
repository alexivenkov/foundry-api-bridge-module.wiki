# Foundry API Bridge

HTTP REST API bridge for external access to Foundry VTT world data. Enables AI DM and other external tools to interact with Foundry VTT.

## Overview

This module provides bidirectional communication between Foundry VTT and external services:

| Direction | Protocol | Purpose |
|-----------|----------|---------|
| **Outbound** | REST API | Sends world data (journals, actors, scenes, items) to external server |
| **Inbound** | WebSocket | Receives commands from external server (dice rolls, combat, tokens, scenes, items, effects) |

## Use Cases

- **AI Dungeon Master** - Feed world data to AI for context-aware generation
- **External Dashboards** - Build real-time campaign statistics
- **Automation** - Control Foundry from external tools
- **Backups** - Continuous world data sync

## Installation

### Method 1: Manifest URL (Recommended)

1. In Foundry VTT, go to **Add-on Modules**
2. Click **Install Module**
3. Paste manifest URL:
   ```
   https://raw.githubusercontent.com/alexivenkov/foundry-api-bridge-module/master/dist/module.json
   ```
4. Click **Install**
5. Enable the module in your world

### Method 2: Manual Installation

1. Download latest release from [GitHub Releases](https://github.com/alexivenkov/foundry-api-bridge-module/releases)
2. Extract to `Data/modules/foundry-api-bridge/`
3. Restart Foundry VTT
4. Enable the module in your world

## Configuration

After installation:

1. Open your world as GM
2. Go to **Game Settings → Configure Settings**
3. Find **Foundry API Bridge** in Module Settings
4. Click **Configure** button

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| **Server URL** | External API server endpoint | `http://localhost:3001` |
| **Update Interval** | Data sync frequency (ms) | `5000` |
| **World Data Endpoint** | REST endpoint for world data | `/update` |
| **Compendium Endpoint** | REST endpoint for compendium data | `/update-compendium` |
| **WebSocket URL** | WebSocket server endpoint | `ws://localhost:3001/ws` |
| **Collect World Data** | Enable world data collection | `true` |
| **Enable Periodic Updates** | Auto-sync world data | `true` |
| **Auto-load Compendium** | Load compendia on ready | `false` |

## Compatibility

- **Foundry VTT**: v11, v12, v13
- **Game Systems**: D&D 5e (optimized), others supported

## WebSocket Commands Overview

| Category | Commands |
|----------|----------|
| **Dice** | `roll-dice`, `roll-skill`, `roll-save`, `roll-ability`, `roll-attack`, `roll-damage` |
| **Journal** | `create-journal`, `update-journal`, `delete-journal`, `create-journal-page`, `update-journal-page`, `delete-journal-page` |
| **Combat** | `create-combat`, `add-combatant`, `remove-combatant`, `start-combat`, `end-combat`, `delete-combat`, `next-turn`, `previous-turn`, `get-combat-state` |
| **Initiative** | `roll-initiative`, `set-initiative`, `roll-all-initiative` |
| **Combatant** | `update-combatant`, `set-combatant-defeated`, `toggle-combatant-visibility` |
| **Token** | `create-token`, `delete-token`, `move-token`, `update-token`, `get-scene-tokens` |
| **Scene** | `get-scene`, `get-scenes-list`, `activate-scene` |
| **Item** | `get-actor-items`, `use-item`, `activate-item`, `add-item-to-actor`, `add-item-from-compendium`, `update-actor-item`, `delete-actor-item` |
| **Effect** | `get-actor-effects`, `toggle-actor-status`, `add-actor-effect`, `remove-actor-effect`, `update-actor-effect` |

## Documentation

- [[World Data API]] - Outbound REST API documentation
- [[WebSocket API]] - Inbound command reference