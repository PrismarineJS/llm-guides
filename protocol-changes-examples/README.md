# Protocol Changes Examples

This directory contains detailed documentation of protocol changes for different Minecraft versions, serving as examples and templates for future analysis.

## 📋 Available Examples

- **[Minecraft 1.21.6 Protocol Changes](./minecraft-1.21.6-protocol-changes.md)** - Comprehensive analysis of dialog system and waypoint tracking features

## 📝 Documentation Template

Each protocol changes document should include:

### 1. Overview
- Brief summary of major changes
- Key features added/modified
- Impact assessment

### 2. New Packets Added
- Packet class names
- Direction (client/server bound)
- Purpose and functionality
- Field structures

### 3. Modified Packets
- Changes to existing packets
- Backward compatibility notes
- Breaking changes

### 4. Critical Packet Ordering Information
- **MOST IMPORTANT**: Exact insertion points from Java diff analysis
- Registration order requirements
- Proto.yml ordering specifications

### 5. New Systems Introduced
- High-level feature descriptions
- Implementation details
- Use cases and examples

### 6. Technical Details
- Stream codecs and serialization
- Registry integration
- Error handling

### 7. Compatibility Impact
- Protocol version changes
- Backward compatibility
- Client/server requirements

## 🎯 Purpose

These examples serve to:
- **Document protocol evolution** over time
- **Provide templates** for future analysis
- **Preserve critical ordering information** for proto.yml updates
- **Enable pattern recognition** across versions
- **Support community contributions** with clear formats

## 🔍 Key Focus Areas

When documenting protocol changes, always emphasize:
1. **Packet ordering** - Critical for correct ID generation
2. **Java diff insertion points** - Essential for proto.yml accuracy  
3. **System interactions** - How new features integrate
4. **Breaking changes** - Impact on existing implementations
5. **Use cases** - Practical applications of new features

## 📖 Usage

Use these examples as:
- **Reference** when analyzing new protocol changes
- **Templates** for creating new documentation
- **Verification** against your own analysis
- **Learning material** for protocol patterns