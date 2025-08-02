# How to Analyze Minecraft Protocol Diffs

This guide explains how to systematically find and analyze packet changes in Minecraft version updates using GitHub PR diffs.

## Step 1: Download the Diff Files

Convert GitHub PR URLs to diff format by adding `.diff`:
```bash
# Original PR URL: https://github.com/extremeheat/extracted_minecraft_data/pull/17
# Diff URL: https://github.com/extremeheat/extracted_minecraft_data/pull/17.diff

curl -s "https://patch-diff.githubusercontent.com/raw/extremeheat/extracted_minecraft_data/pull/17.diff" > pr17_1.21.4_to_1.21.5.diff
curl -s "https://patch-diff.githubusercontent.com/raw/extremeheat/extracted_minecraft_data/pull/18.diff" > pr18_1.21.5_to_1.21.6.diff
```

## Step 2: Search for Protocol-Related Files

Look for files in the network protocol directory:
```bash
grep "client/net/minecraft/network/protocol/" pr17_1.21.4_to_1.21.5.diff
```

Key directories to focus on:
- `client/net/minecraft/network/protocol/game/` - Game packets
- `client/net/minecraft/network/protocol/common/` - Common packets
- `client/net/minecraft/network/protocol/configuration/` - Configuration packets
- `client/net/minecraft/network/protocol/login/` - Login packets
- `client/net/minecraft/network/protocol/status/` - Status packets

## Step 3: Identify New Packets

Search for new packet files (additions):
```bash
grep "new file mode" pr17_1.21.4_to_1.21.5.diff
grep "+++ b/client/net/minecraft/network/protocol/" pr17_1.21.4_to_1.21.5.diff
```

Look for patterns:
- `Clientbound*Packet.java` - Server-to-client packets
- `Serverbound*Packet.java` - Client-to-server packets

## Step 4: Identify Removed Packets

Search for deleted packet files:
```bash
grep "deleted file mode" pr17_1.21.4_to_1.21.5.diff
grep "--- a/client/net/minecraft/network/protocol/" pr17_1.21.4_to_1.21.5.diff
```

## Step 5: Analyze Packet Type Registration

Check for packet ID changes in:
- `GamePacketTypes.java` - Game packet type definitions
- `CommonPacketTypes.java` - Common packet type definitions
- `GameProtocols.java` - Protocol registration

Search for these files specifically:
```bash
grep -A 20 -B 5 "GamePacketTypes.java" pr17_1.21.4_to_1.21.5.diff
```

## Step 6: Extract Packet Field Changes

For specific packets, examine their structure:
```bash
grep -A 20 -B 5 "ClientboundTestInstanceBlockStatus" pr17_1.21.4_to_1.21.5.diff
```

Look for:
- `StreamCodec` definitions - Field serialization
- Constructor parameters - Packet fields
- Record definitions - Modern packet structure

## Step 7: Examine Packet Handler Changes

Check packet listener interfaces:
- `ClientGamePacketListener.java` - Client handlers
- `ServerGamePacketListener.java` - Server handlers
- `ClientCommonPacketListener.java` - Common client handlers

Search for new handler methods:
```bash
grep -A 10 "handle.*Packet" pr17_1.21.4_to_1.21.5.diff
```

## Example Analysis Results

### 1.21.4 to 1.21.5 Changes:
- **Added**: `ClientboundTestInstanceBlockStatus` (status: Component, size: Optional<Vec3i>)
- **Added**: `ServerboundSetTestBlockPacket`
- **Added**: `ServerboundTestInstanceBlockActionPacket`
- **Removed**: `ClientboundAddExperienceOrbPacket`
- **Modified**: `ClientboundUpdateAdvancementsPacket` (added showAdvancements: boolean)

### 1.21.5 to 1.21.6 Changes:
- **Added**: `ClientboundShowDialogPacket` (dialog: Holder<Dialog>)
- **Added**: `ClientboundClearDialogPacket` (no fields)
- **Added**: `ClientboundTrackedWaypointPacket`
- **Added**: `ServerboundCustomClickActionPacket`

## Step 8: Find Exact Packet Ordering (CRITICAL)

**MOST IMPORTANT**: Packet ordering determines packet IDs. Incorrect ordering breaks protocol compatibility.

Search for protocol registration in Java files:
```bash
grep -A 500 "addPacket.*SERVERBOUND" pr18_1.21.5_to_1.21.6.diff
grep -A 500 "addPacket.*CLIENTBOUND" pr18_1.21.5_to_1.21.6.diff
```

Look for long `.addPacket()` chains in `GameProtocols.java` or similar files:
```java
// Example pattern to find:
.addPacket(GamePacketTypes.SERVERBOUND_CHANGE_DIFFICULTY, ...)
.addPacket(GamePacketTypes.SERVERBOUND_CHANGE_GAME_MODE, ...)  // NEW PACKET
.addPacket(GamePacketTypes.SERVERBOUND_CHAT_ACK, ...)
```

**Key insertion points to identify:**
- What packet comes **immediately before** each new packet
- What packet comes **immediately after** each new packet  
- Whether new packets are at the **very end** of a protocol phase

## Tips for Efficient Analysis

1. **Start with packet type files** - They give you the overview of all changes
2. **Use grep with context** - `-A 20 -B 5` shows surrounding lines
3. **Focus on record definitions** - Modern packets use records with clear field definitions
4. **Check both directions** - Look for both clientbound and serverbound variants
5. **Examine handler additions** - New packets require new handler methods
6. **ALWAYS find packet ordering** - This is critical for correct proto.yml updates

## Common Packet Patterns

- **New Features**: Usually add both clientbound and serverbound packets
- **Data Sync**: Often just clientbound packets
- **UI Interactions**: Mix of clientbound (display) and serverbound (actions)
- **Debug/Test**: May have "Test" or "Debug" in packet names