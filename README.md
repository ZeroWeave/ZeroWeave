# ZeroWeave

**Modular SDK fabric engine for Solana**

ZeroWeave treats SDK modules as threads and weaves them into a coherent architecture fabric.

## Overview

ZeroWeave is a foundational framework for building modular Solana SDKs. Instead of manually wiring together components, you define your architecture as a **fabric specification**—a collection of module threads—and ZeroWeave weaves them into a complete, validated architecture model.

### The Fabric Metaphor

- **Threads**: Individual SDK components (APIs, routing, state, agents)
- **Fabric**: The complete architecture formed by weaving threads together
- **Weaving**: The process of analyzing dependencies and generating the architecture

## Quick Start

### Installation

```bash
npm install
```

### Build

```bash
npm run build
```

### Run

```bash
npm start
```

## Example

Define a fabric specification:

```typescript
import { ZeroWeaveFabricSpec } from "zeroweave";

const myFabric: ZeroWeaveFabricSpec = {
  name: "MyApp",
  description: "My application fabric",
  coherenceMode: "strict",
  modules: [
    {
      name: "api/users",
      kind: "api",
      description: "User management API",
    },
    {
      name: "routing/main",
      kind: "routing",
      dependsOn: ["api/users"],
      description: "Main routing handler",
    },
    {
      name: "state/cache",
      kind: "state",
      description: "Application cache",
    },
  ],
};
```

Weave the fabric:

```typescript
import { weaveFabric } from "zeroweave";

const result = weaveFabric(myFabric);

console.log(`Integrity: ${result.integrityScore}%`);
console.log(`Layers: ${result.layers.length}`);
```

## Thread Kinds

ZeroWeave supports four primary thread kinds:

- **`api`**: API endpoints and handlers
- **`routing`**: Request routing and middleware
- **`state`**: State management and persistence
- **`agent`**: Autonomous agents and workers

## Project Structure

```
zeroweave/
├── src/
│   ├── core/
│   │   ├── types.ts           # Core types
│   │   ├── fabricEngine.ts    # Main orchestrator
│   │   └── validators.ts      # Spec validation
│   ├── weavers/
│   │   ├── apiWeaver.ts
│   │   ├── routingWeaver.ts
│   │   ├── stateWeaver.ts
│   │   └── agentWeaver.ts
│   ├── examples/
│   │   ├── pulse-analytics.fabric.ts
│   │   └── simple-app.fabric.ts
│   └── index.ts               # Entry point
├── docs/
│   ├── overview.md
│   ├── fabric-model.md
│   ├── cli-usage.md
│   └── roadmap.md
└── README.md
```

## Documentation

- **[Overview](docs/overview.md)** - Introduction to ZeroWeave
- **[Fabric Model](docs/fabric-model.md)** - Core types and concepts
- **[CLI Usage](docs/cli-usage.md)** - How to use ZeroWeave
- **[Roadmap](docs/roadmap.md)** - Future development plans

## Current Status

ZeroWeave v0.1 is a foundational codebase that provides:

- ✅ Clean project structure
- ✅ Strong TypeScript typing
- ✅ Extensible fabric engine
- ✅ In-memory analysis and modeling
- ✅ Example fabric specifications
- ✅ Comprehensive documentation

**Coming Soon:**
- File-based scaffold generation
- Solana-specific templates (Anchor, RPC clients)
- Plugin system
- Config-driven patterns

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Run
npm start

# Lint
npm run lint

# Format
npm run format

# Type check
npm run type-check
```

## License

MIT

