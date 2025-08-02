# How to Update proto.yml for New Minecraft Versions

This guide explains the systematic process for updating the minecraft-data proto.yml file when new Minecraft versions are released with protocol changes.

## Prerequisites

1. **Protocol Analysis**: First analyze the protocol changes using the `how_to_analyze_minecraft_protocol_diffs.md` guide
2. **Change Documentation**: Document all protocol changes in a format like `protocol_changes_X.X.X.md`
3. **Current proto.yml**: Download the latest proto.yml from minecraft-data repository

## File Structure Overview

The proto.yml file has a specific structure that must be maintained:

```yaml
!version: X.X.X
!StartDocs: true

^types:
   # All type definitions go here
   # Custom types, enums, structures

^handshaking.toClient.types:
   # Handshaking client-bound packets

^handshaking.toServer.types:
   # Handshaking server-bound packets

^status.toClient.types:
   # Status client-bound packets

^status.toServer.types:
   # Status server-bound packets

^login.toClient.types:
   # Login client-bound packets

^login.toServer.types:
   # Login server-bound packets

^configuration.toClient.types:
   # Configuration client-bound packets

^configuration.toServer.types:
   # Configuration server-bound packets

^play.toClient.types:
   # Game client-bound packets (most numerous)

^play.toServer.types:
   # Game server-bound packets (most numerous)
```

## Step-by-Step Update Process

### 1. Update Version Number

```bash
# Find and update the version at the top of the file
!version: X.X.X  # Change to new version
```

### 2. Add New Type Definitions

Add new types in the `^types:` section (before any protocol state sections):

```yaml
^types:
   # ... existing types ...
   
   # X.X.X - New Feature Types
   NewEnumType: varint =>
      - option1
      - option2
      - option3
   
   NewStructType:
      field1: type
      field2: type
      optionalField?: type
      conditionalField: someFlag ?
         if true: type
         if false: void
```

**Type Definition Patterns:**
- **Enums**: Use `varint =>` with array of options
- **Structs**: Use field definitions with types
- **Optional fields**: Add `?` after field name
- **Conditional fields**: Use `condition ?` with `if` statements
- **Arrays**: Use `type[]varint` format

### 3. Determine Correct Packet Ordering (CRITICAL)

**BEFORE adding packets, you MUST determine the correct ordering from the Java diff analysis.**

From the protocol diff analysis, identify:
1. **Exact insertion points** for each new packet
2. **Which existing packet** comes immediately before each new packet
3. **Which existing packet** comes immediately after each new packet
4. **Whether new packets** are added at the very end of a protocol phase

**Example ordering analysis:**
```yaml
# From Java diff: SERVERBOUND_CHANGE_GAME_MODE inserted between:
# SERVERBOUND_CHANGE_DIFFICULTY and SERVERBOUND_CHAT_ACK

# Correct proto.yml order:
- set_difficulty          # Existing packet
- change_game_mode       # NEW: Insert here
- message_acknowledgement # Existing packet (this is CHAT_ACK)
```

**NEVER use alphabetical ordering** - packet order must match Java protocol registration exactly.

### 4. Add New Packet Definitions

For each protocol state that needs new packets:

#### Client-bound Packets (Server → Client)

1. **Add packet definition** before the main `packet:` dispatcher:

```yaml
^play.toClient.types:
   # ... existing packet definitions ...
   
   # MC: ClientboundNewPacket
   packet_new_feature:
      field1: type
      field2: type
   
   packet:
      name: varint =>
```

2. **Add to packet list** in the exact order determined from Java diff analysis:

```yaml
   packet:
      name: varint =>
      # ... existing packets ...
      - existing_packet_before
      - new_feature              # Insert at exact position from Java diff
      - existing_packet_after
      # ... rest of packets ...
```

3. **Add mapping** in params section at the corresponding position:

```yaml
   params: name ?
      # ... existing mappings ...
      if existing_packet_before: packet_existing_before
      if new_feature: packet_new_feature     # Same position as in packet list
      if existing_packet_after: packet_existing_after
      # ... rest of mappings ...
```

#### Server-bound Packets (Client → Server)

Follow the same pattern in the `^play.toServer.types:` section.

### 4. Protocol State Guidelines

**Most common locations for new packets:**
- **play.toClient**: Gameplay features, UI updates, world events
- **play.toServer**: Player actions, UI interactions, commands
- **configuration.toClient**: Setup and configuration
- **configuration.toServer**: Client configuration responses

**Less common but possible:**
- **login**: Authentication changes
- **status**: Server ping/status updates
- **handshaking**: Connection protocol changes

### 5. Naming Conventions

**Packet definitions:**
- Use `packet_` prefix: `packet_show_dialog`
- Use snake_case: `packet_tracked_waypoint`
- Be descriptive but concise

**Packet list entries:**
- No `packet_` prefix: `show_dialog`
- Match the packet definition name without prefix

**Java class references:**
- Add comments: `# MC: ClientboundShowDialogPacket`

### 6. Common Data Types

**Standard types:**
- `varint`, `string`, `bool`, `f32`, `f64`, `i32`, `i64`
- `UUID`, `position`, `anonymousNbt`
- `vec3f`, `vec2f`, `vec3f64`

**Custom patterns:**
- Optional: `field?: type`
- Arrays: `type[]varint`
- Conditional: `condition ? if true: type`
- Empty packets: Just use comment `# Empty packet`

### 7. Verification Steps

After making changes:

```bash
# Check version update
grep "!version:" proto.yml

# Verify new packet definitions exist
grep "packet_new_feature" proto.yml

# Verify new types exist
grep "NewType:" proto.yml

# Check file structure (line count should increase)
wc -l proto.yml

# Validate YAML syntax (if available)
yamllint proto.yml  # Optional
```

### 8. Quality Checklist

- [ ] Version number updated
- [ ] All new types defined before protocol states
- [ ] Packet definitions added before `packet:` dispatchers
- [ ] Packets added to appropriate protocol state lists
- [ ] Packet mappings added to params sections
- [ ] Alphabetical ordering maintained
- [ ] Consistent naming conventions used
- [ ] Java class comments added
- [ ] File structure preserved

## Common Pitfalls

1. **Wrong insertion points**: Always add packet definitions BEFORE the `packet:` dispatcher
2. **Missing mappings**: Every packet in the list needs a corresponding mapping in params
3. **❌ CRITICAL: Wrong packet ordering**: Using alphabetical order instead of Java registration order
4. **Type definitions**: Must be added in the `^types:` section, not within protocol states
5. **Syntax errors**: Incorrect YAML indentation or structure
6. **Naming mismatches**: Packet list names must match definition names (without `packet_` prefix)
7. **Inconsistent ordering**: Packet list and params mapping order must be identical

## Example Workflow

```bash
# 1. Download current proto.yml
curl -s "https://raw.githubusercontent.com/PrismarineJS/minecraft-data/refs/heads/master/data/pc/latest/proto.yml" > proto.yml

# 2. Analyze protocol changes
# Follow how_to_analyze_minecraft_protocol_diffs.md

# 3. Update version
sed -i 's/!version: X.X.X/!version: Y.Y.Y/' proto.yml

# 4. Add types and packets following this guide

# 5. Verify changes and packet ordering
grep -n "packet_new_feature\|NewType:" proto.yml
wc -l proto.yml

# 6. CRITICAL: Verify packet ordering matches Java diff
# Check that new packets are in correct positions, not alphabetical
grep -A5 -B5 "new_packet_name" proto.yml
```

## Reference

- Always consult `how_to_analyze_minecraft_protocol_diffs.md` for identifying changes
- Keep protocol change documentation for reference
- Test with minecraft clients/servers when possible
- Compare with previous version updates for patterns

This systematic approach ensures consistent and correct proto.yml updates for new Minecraft versions.