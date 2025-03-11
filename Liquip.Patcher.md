## Overview

**Liquip.Patcher** is the core component responsible for patching .NET assemblies using a CosmosOS-inspired plug system. A **plug** is a mechanism that replaces existing methods, variables, or types with custom implementations to enable platform-specific functionality ([what is a plug?](https://cosmosos.github.io/articles/Kernel/Plugs.html)). 

The ultimate goal of Liquip.Patcher is to extend support for the **entire .NET Core framework** on **NativeAOT**, ensuring compatibility with the **CosmosOS toolkit** and functionality across multiple platforms, including x64 and ARM64.

---

## Workflow

### Step 0: Analyzing
The **Liquip.Patcher.Analyzer** analyzes the assembly to:
- Check for errors and outputs them while compiling.

### Step 1: Scanning
The **Liquip.Patcher.PlugScanner** analyzes the assembly to:
- Identify methods and types requiring plugs.
- Validate the presence of plugs.
- Creating a list of "holes" and a list of plug references.

### Step 2: Patching
The **Liquip.Patcher.PlugPatcher**:
- Applies plugs to the identified methods, variables, and types.
- Generates a transformed assembly ready for NativeAOT compilation.

### Step 3: NativeAOT Compilation
The **Liquip.ilc.Build**:
- Compiles the patched dll with the ilc compiler
- Links the compiled `.obj` with native libraries and project/package references
---

## Example Plug: System.Console.WriteLine
### Problem
NativeAOT lacks runtime reflection and dynamic method generation, which `System.Console.WriteLine` relies on.

### Solution
- **Plug Implementation**: Replace `Console.WriteLine` with a custom implementation that directly writes to the underlying platform output stream (eg. EFI console).
- **Process**:
  - Identify `Console.WriteLine` using the **PlugScanner**.
  - Replace the method with a platform-specific implementation using **PlugPatcher**.

---

## Future Enhancements
- **Assembly plugs**: Support assembly plugs to fill "holes" when native calls.
- **Comprehensive Plug Coverage**: Expand support to cover the entire .NET Core framework.

---

## References
- **Source Files**:
  - `PlugPatcher.cs`
  - `PlugScanner.cs`
- **Related Documentation**:
  - [NativeAOT Developer Workflow](https://github.com/dotnet/runtime/blob/main/docs/workflow/building/coreclr/nativeaot.md)
  - [NativeAOT Limitations](https://github.com/dotnet/runtime/blob/main/src/coreclr/nativeaot/docs/limitations.md)
