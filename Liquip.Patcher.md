# Liquip.Patcher Documentation

## Overview

**Liquip.Patcher** is the core component responsible for patching .NET assemblies using a CosmosOS-inspired plug system. A **plug** is a mechanism that replaces existing methods, variables, or types with custom implementations to enable platform-specific functionality ([what is a plug?](https://cosmosos.github.io/articles/Kernel/Plugs.html)). 

The ultimate goal of Liquip.Patcher is to extend support for the **entire .NET Core framework** on **NativeAOT**, ensuring compatibility with the **CosmosOS toolkit** and functionality across multiple platforms, including x64 and ARM64.

---

## Core Components

### 1. PlugPatcher
- **Role**: Applies plugs to methods, variables, and types in .NET assemblies (.dll files).
- **How It Works**:
  - Replaces methods with custom implementations.
  - Replaces types and variables (WIP).
- **Example Use**: Replacing `System.Console.WriteLine` with a platform-specific implementation.

### 2. PlugScanner
- **Role**: Detects methods, variables, and types that require plugs.
- **How It Works**:
  - Scans assemblies for attributes like `PlugAttribute`.
  - Creates a map of required plugs and validates their availability.
- **Example Use**: Identifying missing plugs in the .NET Core runtime libraries.

---

## Workflow

### Step 1: Scanning
The **PlugScanner** analyzes the assembly to:
- Identify methods and types requiring plugs.
- Validate the presence of plugs.

### Step 2: Validation
The **PatcherTask**:
- Checks for missing or incompatible plugs.
- Logs any issues for manual review.

### Step 3: Patching
The **PlugPatcher**:
- Applies plugs to the identified methods, variables, and types.
- Generates a transformed assembly ready for NativeAOT compilation.

---

## Example Plug: System.Console.WriteLine
### Problem
NativeAOT lacks runtime reflection and dynamic method generation, which `System.Console.WriteLine` relies on.

### Solution
- **Plug Implementation**: Replace `Console.WriteLine` with a custom implementation that directly writes to the underlying platform output stream.
- **Process**:
  - Identify `Console.WriteLine` using the **PlugScanner**.
  - Replace the method with a platform-specific implementation using **PlugPatcher**.

---

## Testing

### Available Unit Tests
- **PlugScannerTests**:
  - Validates that all required plugs are detected correctly.
- **PlugPatcherTests**:
  - Ensures that plugs are applied successfully to target methods and types.
- **Integration Tests**:
  - Tests patched assemblies for runtime behavior on NativeAOT.

---

## Future Enhancements
- **Comprehensive Plug Coverage**: Expand support to cover the entire .NET Core framework.

---

## References
- **Source Files**:
  - `PlugPatcher.cs`
  - `PlugScanner.cs`
  - `PatcherTask.cs`
- **Related Documentation**:
  - [NativeAOT Limitations](https://github.com/dotnet/runtime/blob/main/src/coreclr/nativeaot/docs/limitations.md)
