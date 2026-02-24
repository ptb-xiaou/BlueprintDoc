# BlueprintDoc - Blueprint Documentation Exporter

**Export your Unreal Engine Blueprints to readable documentation formats.**

> The most powerful Blueprint documentation tool with Comment Box support, multiple export formats, and AI integration.

[![Fab](https://img.shields.io/badge/Fab-Blueprint%20Doc-blue)](https://www.fab.com)
[![UE5](https://img.shields.io/badge/Unreal%20Engine-5.2%2B-orange)](https://www.unrealengine.com)

English | [简体中文](README_CN.md)

## Features

### ▶ Core Features
- **Comment Box Grouping** - Automatically groups logic by Comment Boxes
- **Node Comments** - Preserves inline node comments in exports
- **Multiple Export Formats** - Text, JSON, Markdown, HTML, Mermaid flowcharts
- **One-Click Clipboard** - Copy formatted documentation for AI assistants
- **Batch Export** - Export multiple Blueprints at once
- **Bilingual Support** - Full English and Chinese interface

### ▶ Export Formats

| Format | Description |
|--------|-------------|
| **Text (.txt)** | Clean, readable execution flow |
| **JSON (.json)** | Structured data with full metadata |
| **Markdown (.md)** | GitHub-ready documentation |
| **HTML (.html)** | Standalone browsable report |
| **Mermaid** | Flowchart visualization |
| **Clipboard** | AI-optimized format |

### ▶ Exported Content
- Execution flow with branching (Branch, Sequence, ForEach)
- Variables (name, type, default value, category)
- Custom functions (parameters, return type)
- Component list
- Blueprint metadata (parent class, interfaces)
- Comment Boxes with grouped nodes

## Installation

1. Purchase and download from [Fab Marketplace](https://www.fab.com)
2. Copy the `BlueprintDoc` folder to your project's `Plugins` directory
3. Restart Unreal Editor
4. Enable the plugin in Edit → Plugins → Editor

## Usage

### ▶ Right-Click Export
1. In Content Browser, right-click on a Blueprint asset
2. Select **Export Blueprint Documentation**
3. Choose your export format

### ▶ Toolbar Button
1. Open a Blueprint in the Blueprint Editor
2. Click the **BlueprintDoc** button in the toolbar
3. Select export options

### ▶ Keyboard Shortcut
- **Ctrl+Shift+E** - Quick export to clipboard

### ▶ Batch Export
1. Select multiple Blueprints in Content Browser
2. Right-click → **Batch Export Documentation**
3. Choose output folder and format

## Configuration

Open **Project Settings → Plugins → BlueprintDoc** to configure:

- Default export format
- Output directory
- Include/exclude options

## Output Examples

### ▶ Markdown Output
```markdown
# BP_PlayerCharacter

**Parent Class:** Character  
**Interfaces:** BPI_Damageable

## Event Graph

### ▶ Initialization
#### Event BeginPlay
1. → **Set Timer by Function Name**
   - FunctionName: `"UpdateHUD"`
   - Time: `0.1`
2. → **Create Widget** (Class: `WBP_HUD`)
   - → **Add to Viewport**
```

### ▶ Mermaid Flowchart
```mermaid
graph TD
    subgraph Initialization
        A[Event BeginPlay] --> B[Set Timer]
        A --> C[Create Widget]
        C --> D[Add to Viewport]
    end
```

## Supported Engine Versions

- Unreal Engine 5.2
- Unreal Engine 5.3
- Unreal Engine 5.4
- Unreal Engine 5.5

## Support

- **Fab Store:** [BlueprintDoc on Fab](https://www.fab.com)
- **Issues:** [GitHub Issues](https://github.com/ptb-xiaou/BlueprintDoc/issues)

## License

This plugin is licensed for use in commercial and non-commercial projects.
See LICENSE file for details.

---

**Made with ❤ by [Meowkit](https://www.fab.com/sellers/Meowkit)**
