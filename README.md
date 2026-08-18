# Architecture Diagrams

This repository contains architecture diagrams generated using three different diagram engines: **d2**, **Mermaid**, and **PlantUML**. Diagrams cover network infrastructure, identity services, PKI, and management layouts.

## Diagram Generators

### d2
- Layout engine: ELK
- Source files: `*.d2`
- Output: SVG files
- Located in: `d2/`

### Mermaid
- Source files: `*.mmd`
- Output: SVG/PNG files
- Located in: `mermaid/`

### PlantUML
- Source files: `*.puml`
- Output: SVG/PNG files
- Located in: `umlplant/`

## Directory Structure

```
architecture/
├── d2/                    # d2 diagram definitions
│   ├── identity/          # Identity domain diagrams
│   └── winnet/            # Windows networking diagrams
├── mermaid/               # Mermaid diagram definitions
│   ├── dblink/            # Database link diagrams
│   ├── identity/          # Identity domain diagrams
│   └── winnet/            # Windows networking diagrams
└── umlplant/              # PlantUML diagram definitions
    ├── all-themes.puml    # Theme preview SVG
    ├── all-themes.svg     # Theme preview SVG
    ├── identity.puml      # Identity diagram
    ├── identity/          # Identity sub-diagrams
    ├── network.puml       # Network architecture diagram
    ├── pki/               # PKI infrastructure diagrams
    └── winnet/            # Windows networking diagrams
```

## Generated Output

Each diagram source file produces an corresponding SVG (and sometimes PNG) output. For example:

- `d2/winnet/identity.d2` → `d2/winnet/identity.svg`
- `mermaid/winnet/identity.mmd` → `mermaid/winnet/identity.svg`
- `umlplant/identity.puml` → `umlplant/identity.svg`

## Building Diagrams

### d2 diagrams
```bash
module load uml/d2/0.7.1
d2 --layout=elk frontend.d2 frontend.svg --elk-padding "[top=25,left=25,bottom=25,right=25]" --elk-nodeNodeBetweenLayers 45 --font-regular /usr/share/fonts/truetype/roboto-slab/RobotoSlab-Regular.ttf --font-bold /usr/share/fonts/truetype/roboto-slab/RobotoSlab-Bold.ttf --font-semibold /usr/share/fonts/truetype/roboto-slab/RobotoSlab-Bold.ttf --font-italic /usr/share/fonts/truetype/roboto-slab/RobotoSlab-Regular.ttf
```
Loads D2 v0.7.1 environment then generates SVG using ELK layout with Roboto Slab fonts.

### Mermaid diagrams
```bash
module load uml/mermaid/11.4.1
mermaid -i identity.mmd -o identity.svg
```
Loads Mermaid CLI v11.4.1 environment then converts `.mmd` to SVG.

### PlantUML diagrams
```bash
module load uml/plantuml/1.2025.0
plantuml -tsvg identity.puml
```
Loads PlantUML v1.2025.0 environment then generates SVG from `.puml` source.

## Available Diagrams

See each subdirectory for specific diagram definitions and their corresponding outputs.