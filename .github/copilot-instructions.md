# AI Agent Instructions for HelloWorld Java Project

## Project Overview
This is a simple Java console application demonstrating basic Java syntax. Single entry point: `HelloWorld.java` with a main method.

## Architecture & Key Files
- **HelloWorld.java** - The only source file; contains the `HelloWorld` class with `main(String[] args)` entry point
- **HelloWorld.class** - Compiled bytecode (regenerate with: `javac HelloWorld.java`)

## Development Setup
- **Language**: Java (no version specified; uses standard Java 8+ syntax)
- **Build System**: None - manual compilation only
- **Dependencies**: None (standard library only)
- **Compiler**: `javac` (included with JDK)

## Build & Run Commands
```bash
# Compile
javac HelloWorld.java

# Run
java HelloWorld
```

## Code Patterns & Conventions
- **Entry point**: Static `main()` method in class matching filename (`HelloWorld`)
- **Output**: Uses `System.out.println()` for console printing
- **File naming**: Class name matches file name (Java requirement)

## Notes for AI Agents
- This is a beginner project with minimal complexity—suitable for learning or testing Java toolchain
- **Unused variable**: `name` is declared but not used in the current implementation; clean up or utilize in future changes
- No testing, logging, or external dependencies to consider
- Focus modifications on the main method's logic or extending the HelloWorld class
