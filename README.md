# CathedralDB

> *"The bazaar has many temples, but the cathedral unites them all."*

CathedralDB is the centralized, collaborative counterpart to TempleDB - enabling teams to share, discover, and migrate projects with a unified schema format.

## Status

🚧 **MVP Development** - Phase 1: Local Package Format

## Overview

- **What**: Portable `.cathedral` package format for TempleDB projects
- **Why**: Share complete project configurations across machines and teams
- **How**: Export/import projects with full metadata, files, VCS history, and environments

## Quick Start

```bash
# Export a project to .cathedral package
templedb cathedral export my-project

# Import a .cathedral package
templedb cathedral import my-project.cathedral

# Verify package integrity
templedb cathedral verify my-project.cathedral

# Import with a different slug
templedb cathedral import my-project.cathedral --as new-project

# Overwrite existing project
templedb cathedral import my-project.cathedral --overwrite
```

## Features (MVP) ✅

- [x] Package format specification
- [x] Export engine (TempleDB → .cathedral)
- [x] Import engine (.cathedral → TempleDB)
- [x] Package validation
- [x] CLI integration
- [x] Round-trip testing

## Package Format

A `.cathedral` package is a directory containing:

```
my-project.cathedral/
├── manifest.json          # Package metadata
├── project.json           # Project metadata
├── files/                 # File metadata and content
├── vcs/                   # Version control data
├── environments/          # Nix environments
└── metadata/              # Additional metadata
```

See [Design Document](../CATHEDRAL_DB_DESIGN.md) for full specification.

## Development

```bash
# Import cathedralDB into TempleDB
cd /home/zach/templeDB
./templedb project import cathedral cathedraldb

# Run tests
cd cathedral
python3 -m pytest tests/
```

## Architecture

```
TempleDB (SQLite)
    ↓ export
.cathedral package (filesystem)
    ↓ import
TempleDB (SQLite)
```

## License

Same as TempleDB - dedicated to the memory of Terry A. Davis
