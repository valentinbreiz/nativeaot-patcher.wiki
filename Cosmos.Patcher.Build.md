## Overview

**Cosmos.Patcher** is the core component responsible for patching .NET assemblies using a CosmosOS-inspired [plug](https://github.com/valentinbreiz/nativeaot-patcher/wiki/Plugs) system.

The ultimate goal of Cosmos.Patcher is to extend support for the **entire .NET Core framework** on **NativeAOT**, ensuring compatibility with the **CosmosOS toolkit** and functionality across multiple platforms, including x64 and ARM64.

---

## Workflow

### Step 0: Analyzing
The **Cosmos.Patcher.Analyzer** analyzes the assembly to:
- Check for errors and outputs them while compiling.

### Step 1: Scanning
The **Cosmos.Patcher.PlugScanner** analyzes the assembly to:
- Identify methods and types requiring plugs.
- Validate the presence of plugs.
- Creating a list of "holes" and a list of plug references.

### Step 2: Patching
The **Cosmos.Patcher.PlugPatcher**:
- Applies plugs to the identified methods, variables, and types.
- Generates a transformed assembly ready for NativeAOT compilation.
---
