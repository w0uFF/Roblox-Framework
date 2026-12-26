# Roblox Framework

Reusable, engine-independent Luau building blocks for w0uFF's Roblox experiments. No AI API or MCP dependency.

## Modules

- `MovementMath`: projected acceleration, air strafing, friction, momentum-preserving hops and pad timing.
- `ReferenceProfile`: first telemetry-informed movement profile for a vertical climbing prototype.

Run the pure unit tests with the official Luau CLI:
```sh
luau tests/movement.test.luau
```

The game repository vendors a versioned snapshot and verifies its hashes. No shared module reads game-specific map geometry or player services.

The checked-in `ci/github-actions.yml` is a CI workflow template. GitHub rejected
workflow creation with the current credential's scope; activate it under
`.github/workflows/ci.yml` when workflow permission is available.
