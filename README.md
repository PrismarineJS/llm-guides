# LLM Guides for PrismarineJS

This repository contains comprehensive guides for using Large Language Models (LLMs) to assist with Minecraft protocol analysis and minecraft-data maintenance.

## 📚 Available Guides

### Protocol Analysis
- **[How to Analyze Minecraft Protocol Diffs](./minecraft-protocol-analysis.md)** - Complete guide for analyzing protocol changes between Minecraft versions using GitHub diffs

### minecraft-data Maintenance  
- **[How to Update proto.yml](./minecraft-data-proto-yml-updates.md)** - Step-by-step guide for updating proto.yml files when new Minecraft versions are released

### Protocol Documentation
- **[Protocol Changes Documentation](./protocol-changes-examples/)** - Examples of protocol change documentation for different Minecraft versions

## 🎯 Purpose

These guides are designed to:
- **Accelerate protocol analysis** with LLM assistance
- **Ensure consistency** in minecraft-data updates  
- **Preserve knowledge** about protocol change patterns
- **Enable community contributions** with clear documentation
- **Maintain quality** through systematic approaches

## 🚀 Quick Start

1. **For Protocol Analysis**: Start with [minecraft-protocol-analysis.md](./minecraft-protocol-analysis.md)
2. **For proto.yml Updates**: Follow [minecraft-data-proto-yml-updates.md](./minecraft-data-proto-yml-updates.md)  
3. **For Documentation**: See examples in [protocol-changes-examples/](./protocol-changes-examples/)

## 🔧 Key Principles

- **Packet ordering is critical** - Protocol IDs are determined by registration order, not alphabetical
- **Java diff analysis is essential** - Always find exact insertion points in protocol registration
- **Systematic verification** - Use consistent workflows to prevent errors
- **Documentation first** - Analyze and document before implementing

## 📖 Contributing

To add new guides or improve existing ones:
1. Follow the established documentation format
2. Include practical examples and code snippets
3. Emphasize critical steps and common pitfalls
4. Test guides with real protocol changes

## 🏗️ Related Projects

- [minecraft-data](https://github.com/PrismarineJS/minecraft-data) - The main data repository
- [minecraft-protocol](https://github.com/PrismarineJS/node-minecraft-protocol) - Protocol implementation
- [prismarine-nbt](https://github.com/PrismarineJS/prismarine-nbt) - NBT parsing
- [node-minecraft-data](https://github.com/PrismarineJS/node-minecraft-data) - Node.js minecraft-data wrapper

## 📄 License

MIT License - See individual files for specific licensing information.