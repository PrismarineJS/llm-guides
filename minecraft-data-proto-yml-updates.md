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

### 2. Complete Protocol Compilation Workflow

**IMPORTANT**: A complete minecraft-data version update requires more than just updating proto.yml. You must follow the standard workflow for proper protocol compilation and versioning.

#### Required Files for a Complete PR:

1. **Updated `data/pc/latest/proto.yml`** - Your new version proto.yml
2. **Preserved `data/pc/X.Y.Z/proto.yml`** - Copy of the PREVIOUS version's proto.yml
3. **Generated `data/pc/X.Y.Z+1/protocol.json`** - Compiled protocol from new proto.yml
4. **Updated `data/dataPaths.json`** - Protocol path configuration for new version

#### Standard Minecraft-Data Update Workflow:

```bash
# 1. Update proto.yml for new version
# (Follow the proto.yml update process below)

# 2. Copy the OLD proto.yml to the previous version directory
git show HEAD~1:data/pc/latest/proto.yml > data/pc/1.21.5/proto.yml

# 3. Compile the protocol to generate protocol.json
cd tools/js
npm install  # If first time
npm run build

# 4. Update dataPaths.json to point to new version protocol files
# CRITICAL: Update protocol path references for new version
sed -i 's/"protocol": "pc\/X.Y.Z"/"protocol": "pc\/X.Y.Z+1"/g' data/dataPaths.json
sed -i 's/"proto": "pc\/latest"/"proto": "pc\/X.Y.Z+1"/g' data/dataPaths.json

# 5. Verify generated files and path configuration
ls -la data/pc/1.21.6/protocol.json  # Should exist after compilation
ls -la data/pc/1.21.5/proto.yml      # Should contain old version
grep -A10 "1.21.6" data/dataPaths.json  # Should point to pc/1.21.6

# 6. Add all files to git
git add data/pc/1.21.5/proto.yml data/pc/1.21.6/protocol.json data/pc/latest/proto.yml data/dataPaths.json
```

**Why this workflow is necessary:**
- **Versioning**: Preserves old protocol definitions for backward compatibility
- **Compilation**: Generates protocol.json with correct packet IDs from proto.yml
- **Path Resolution**: Updates dataPaths.json to resolve correct protocol files for new version
- **Standards**: Follows established minecraft-data repository patterns
- **Testing**: Enables protocol validation and testing frameworks

### 3. Add New Type Definitions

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

### 4. Determine Correct Packet Ordering (CRITICAL)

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

### 5. Add New Packet Definitions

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

# CRITICAL: Verify protocol compilation succeeded
ls -la data/pc/X.Y.Z+1/protocol.json  # Should exist after npm run build
grep "new_packet_name" data/pc/X.Y.Z+1/protocol.json  # Should contain new packets

# Verify old version preserved
ls -la data/pc/X.Y.Z/proto.yml  # Should contain previous version

# CRITICAL: Verify dataPaths.json points to correct version
grep -A10 "X.Y.Z+1" data/dataPaths.json  # Should show protocol: pc/X.Y.Z+1 and proto: pc/X.Y.Z+1

# Validate YAML syntax (if available)
yamllint proto.yml  # Optional
```

### 8. Quality Checklist

- [ ] Version number updated
- [ ] All new types defined before protocol states
- [ ] Packet definitions added before `packet:` dispatchers
- [ ] Packets added to appropriate protocol state lists
- [ ] Packet mappings added to params sections
- [ ] **CRITICAL**: Correct packet ordering (not alphabetical)
- [ ] Consistent naming conventions used
- [ ] Java class comments added
- [ ] **Protocol compilation completed** (`npm run build`)
- [ ] **Protocol.json generated** for new version
- [ ] **Old proto.yml preserved** in previous version directory
- [ ] **dataPaths.json updated** to point to new version protocol files
- [ ] File structure preserved

## Common Pitfalls

1. **Wrong insertion points**: Always add packet definitions BEFORE the `packet:` dispatcher
2. **Missing mappings**: Every packet in the list needs a corresponding mapping in params
3. **❌ CRITICAL: Wrong packet ordering**: Using alphabetical order instead of Java registration order
4. **Type definitions**: Must be added in the `^types:` section, not within protocol states
5. **Syntax errors**: Incorrect YAML indentation or structure
6. **Naming mismatches**: Packet list names must match definition names (without `packet_` prefix)
7. **Inconsistent ordering**: Packet list and params mapping order must be identical
8. **❌ CRITICAL: Missing protocol compilation**: Forgetting to run `npm run build` to generate protocol.json
9. **Missing file preservation**: Not copying old proto.yml to previous version directory
10. **❌ CRITICAL: dataPaths.json not updated**: Protocol paths still point to old version or latest
11. **Incomplete PR**: Only updating proto.yml without the complete minecraft-data workflow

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

# 7. Complete the minecraft-data workflow
# Copy old proto.yml to previous version
git show HEAD~1:data/pc/latest/proto.yml > data/pc/1.21.5/proto.yml

# 8. Compile protocol to generate protocol.json
cd tools/js && npm run build && cd ../..

# 9. Update dataPaths.json for new version
sed -i 's/"protocol": "pc\/1.21.5"/"protocol": "pc\/1.21.6"/g' data/dataPaths.json
sed -i 's/"proto": "pc\/latest"/"proto": "pc\/1.21.6"/g' data/dataPaths.json

# 10. Verify compilation results and path configuration
ls -la data/pc/1.21.6/protocol.json
grep "new_packet_name" data/pc/1.21.6/protocol.json
grep -A10 "1.21.6" data/dataPaths.json

# 11. Add all files and commit
git add data/pc/latest/proto.yml data/pc/1.21.5/proto.yml data/pc/1.21.6/protocol.json data/dataPaths.json
```

## Minecraft-Data Repository Structure

Understanding the minecraft-data repository structure is crucial for proper updates:

```
minecraft-data/
├── data/
│   ├── dataPaths.json           # Version-to-path mapping configuration
│   └── pc/
│       ├── latest/               # Current version data
│       │   └── proto.yml        # Main protocol definition
│       ├── 1.21.5/              # Previous version data
│       │   ├── protocol.json    # Compiled protocol
│       │   ├── proto.yml        # Preserved old proto.yml
│       │   └── *.json          # Other game data files
│       └── 1.21.6/              # New version data
│           ├── protocol.json    # Generated from latest/proto.yml
│           └── *.json          # Updated game data files
└── tools/
    └── js/
        ├── compileProtocol.js   # Main compilation script
        ├── package.json         # Build scripts and dependencies
        └── *.js                # Other data processing tools
```

### Key File Relationships:

1. **`data/pc/latest/proto.yml`** → **`data/pc/X.Y.Z+1/protocol.json`**
   - Updated proto.yml is compiled to generate new protocol.json

2. **Previous `data/pc/latest/proto.yml`** → **`data/pc/X.Y.Z/proto.yml`**
   - Old version is preserved for backward compatibility

3. **`data/dataPaths.json`** → **Version Resolution**
   - Maps minecraft versions to specific data file paths
   - Controls which protocol files are loaded for each version
   - Must be updated to point new versions to their protocol files

4. **`tools/js/compileProtocol.js`** 
   - Reads all proto.yml files and generates corresponding protocol.json files
   - Validates protocol structure and packet definitions
   - Handles cross-version compatibility

### Build Process Overview:

1. **Input**: Updated `proto.yml` files across all versions
2. **Processing**: `compileProtocol.js` validates and transforms YAML to JSON
3. **Output**: Generated `protocol.json` files with proper packet ID assignments
4. **Validation**: Ensures protocol compatibility and structure correctness

## Reference

- Always consult `how_to_analyze_minecraft_protocol_diffs.md` for identifying changes
- Keep protocol change documentation for reference
- Test with minecraft clients/servers when possible
- Compare with previous version updates for patterns

This systematic approach ensures consistent and correct proto.yml updates for new Minecraft versions.