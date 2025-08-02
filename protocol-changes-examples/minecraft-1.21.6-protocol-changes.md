# Minecraft Protocol Changes: 1.21.5 to 1.21.6

## Overview

Minecraft 1.21.6 introduces significant protocol changes focused on dialog system implementation, waypoint tracking, and enhanced UI interactions. This version adds new common protocol packets that can be used across different game states.

## New Packets Added

### Common Protocol Packets

#### `ClientboundShowDialogPacket`
- **Protocol**: Common (available in configuration and game states)
- **Direction**: Server → Client
- **Packet ID**: `show_dialog`
- **Purpose**: Display a dialog to the client
- **Fields**:
  - `Holder<Dialog> dialog` - The dialog data to display

#### `ClientboundClearDialogPacket`
- **Protocol**: Common (available in configuration and game states)  
- **Direction**: Server → Client
- **Packet ID**: `clear_dialog`
- **Purpose**: Clear/dismiss the current dialog
- **Fields**: None (singleton packet)

#### `ServerboundCustomClickActionPacket`
- **Protocol**: Common (available in configuration and game states)
- **Direction**: Client → Server
- **Packet ID**: `custom_click_action`
- **Purpose**: Send custom click action responses from dialog interactions
- **Fields**:
  - `ResourceLocation id` - Action identifier
  - `Optional<Tag> payload` - Optional action payload data

### Game Protocol Packets

#### `ClientboundTrackedWaypointPacket`
- **Protocol**: Game
- **Direction**: Server → Client
- **Packet ID**: `waypoint`
- **Purpose**: Manage tracked waypoints on the client
- **Fields**:
  - `Operation operation` - The operation type (TRACK, UNTRACK, UPDATE)
  - `TrackedWaypoint waypoint` - Waypoint data

**Operations**:
- `TRACK` - Add a new waypoint to tracking
- `UNTRACK` - Remove a waypoint from tracking  
- `UPDATE` - Update existing waypoint properties (e.g., azimuth)

#### `ServerboundChangeGameModePacket`
- **Protocol**: Game
- **Direction**: Client → Server
- **Packet ID**: `change_game_mode`
- **Purpose**: Request game mode change (likely for creative/test environments)
- **Fields**: Not fully detailed in diff

## Modified Packets

### `ClientboundChangeDifficultyPacket`
- **Changes**: Simplified packet structure
- **Removed**: Direct field access methods (`isLocked()`, `getDifficulty()`)
- **Impact**: Packet serialization streamlined

## Protocol Registration Changes

### Common Packet Types
- Added `CLIENTBOUND_CLEAR_DIALOG` packet type
- Added `CLIENTBOUND_SHOW_DIALOG` packet type  
- Added `SERVERBOUND_CUSTOM_CLICK_ACTION` packet type

### Game Packet Types
- Added `CLIENTBOUND_WAYPOINT` packet type
- Added `SERVERBOUND_CHANGE_GAME_MODE` packet type

### Protocol Updates
Both configuration and game protocols now include the new dialog-related packets, making dialog functionality available across different connection states.

## Critical Packet Ordering Information

**IMPORTANT**: The following packet ordering is essential for correct proto.yml updates. Packet IDs are generated based on registration order, not alphabetical order.

### Serverbound Game Packets Ordering:
```java
// Exact insertion point from Java diff:
.addPacket(GamePacketTypes.SERVERBOUND_CHANGE_DIFFICULTY, ...)
.addPacket(GamePacketTypes.SERVERBOUND_CHANGE_GAME_MODE, ...)     // NEW PACKET
.addPacket(GamePacketTypes.SERVERBOUND_CHAT_ACK, ...)            // message_acknowledgement

// At the very end of serverbound game packets:
.addPacket(GamePacketTypes.SERVERBOUND_USE_ITEM, ...)
.addPacket(CommonPacketTypes.SERVERBOUND_CUSTOM_CLICK_ACTION, ...) // NEW PACKET (last)
```

### Clientbound Game Packets Ordering:
```java
// Exact insertion point from Java diff:
.addPacket(CommonPacketTypes.CLIENTBOUND_SERVER_LINKS, ...)
.addPacket(GamePacketTypes.CLIENTBOUND_WAYPOINT, ...)            // NEW PACKET
.addPacket(CommonPacketTypes.CLIENTBOUND_CLEAR_DIALOG, ...)      // NEW PACKET  
.addPacket(CommonPacketTypes.CLIENTBOUND_SHOW_DIALOG, ...)       // NEW PACKET (last)
```

### Configuration Packets:
- **SERVERBOUND_CUSTOM_CLICK_ACTION**: Added as last serverbound packet
- **CLIENTBOUND_CLEAR_DIALOG**: Added as second-to-last clientbound packet
- **CLIENTBOUND_SHOW_DIALOG**: Added as last clientbound packet

**Proto.yml Order Requirements**:
- `change_game_mode` must be between `set_difficulty` and `message_acknowledgement`
- `waypoint`, `clear_dialog`, `show_dialog` must come after `server_links` in that order
- `custom_click_action` must be the last serverbound packet in both game and configuration states

## New Systems Introduced

### Dialog System
A comprehensive dialog system that allows servers to display interactive dialogs to clients:

- **Display Flow**: Server sends `ClientboundShowDialogPacket` → Client displays dialog
- **Interaction**: User clicks dialog elements → Client sends `ServerboundCustomClickActionPacket`  
- **Cleanup**: Server sends `ClientboundClearDialogPacket` to dismiss dialog

**Key Features**:
- Cross-protocol support (works in both configuration and game states)
- Custom click actions with payload support
- Nested dialog support with warning screens
- Integration with existing UI systems

### Waypoint Tracking System
A new waypoint management system for tracking locations and navigation:

- **Waypoint Management**: Add, remove, and update waypoints dynamically
- **Azimuth Updates**: Real-time direction updates for navigation
- **Client-Side Integration**: Managed by `TrackedWaypointManager`

### Enhanced Click Event System
Extended the existing click event system to support new interaction types:

- **Dialog Integration**: `ClickEvent.ShowDialog` for opening dialogs
- **Custom Actions**: `ClickEvent.Custom` for server-defined interactions
- **Backward Compatibility**: Maintains existing click event functionality

## Implementation Details

### Dialog Connection Access
New `DialogConnectionAccess` interface provides abstraction for dialog operations:
- `openDialog(Holder<Dialog>, @Nullable Screen)` - Display dialog
- `sendCustomAction(ResourceLocation, Optional<Tag>)` - Send custom action
- `serverLinks()` - Access server links

### Client-Side Integration
- Dialog system integrated into `ClientCommonPacketListenerImpl`
- Waypoint system handled by `ClientPacketListener`
- Screen management updated to support dialog overlays

### Server-Side Changes
- Common packet listeners extended with dialog handlers
- Game mode change support added for test environments
- Custom click action processing infrastructure

## Compatibility Impact

### Protocol Version
This update maintains protocol compatibility within the 1.21.x series but adds new packet types that older clients won't understand.

### Backward Compatibility
- Existing packets remain unchanged in structure
- New packets are additive and don't break existing functionality
- Dialog system gracefully degrades if not supported

## Use Cases

### Dialog System
- Server announcements and notifications
- Interactive configuration menus
- Terms of service acceptance
- Custom game mode selection
- Resource pack confirmations

### Waypoint System
- Navigation assistance
- Quest objective tracking
- Point of interest marking
- Multiplayer coordination
- Mini-map integration

### Enhanced Interactions
- Custom server commands through UI
- Interactive help systems
- Server-specific feature toggles
- Advanced UI workflows

## Technical Notes

### Stream Codecs
All new packets use modern `StreamCodec` implementations with proper type safety and serialization optimizations.

### Registry Integration
Dialog system integrates with Minecraft's registry system for data-driven dialog definitions.

### Error Handling
Robust error handling for dialog failures and invalid waypoint operations.

---

*This analysis is based on the source code diff between Minecraft 1.21.5 and 1.21.6. Implementation details may vary in the final release.*