# Convex: Robowar

A Burst-friendly collision detection library with no dependency on a specific fixed-point library, developed specifically for Army: Robowar2.

## Goals

- Keep the runtime assembly independent of Unity APIs.
- Use generic data structures so any fixed-point numeric library can be used.
- Keep the implementation compatible with Burst compilation.
- Provide deterministic collision detection tailored to Army: Robowar2.

## Status

Version `0.0.1` initializes the package metadata, assembly definitions, and test projects. Collision detection APIs are not implemented yet.

## Requirements

- Unity 2022.3 or later for the UPM package and test projects.
- The runtime assembly targets pure C# and enables `noEngineReferences`.

## Installation

After the package is published to OpenUPM:

```bash
openupm add top.kircute.convex.robowar
```

The package can also be installed directly from this repository:

```json
{
  "dependencies": {
    "top.kircute.convex.robowar": "https://github.com/KirCute/ConvexRobowar.git?path=/Unity-Package/Assets/root"
  }
}
```

## Repository layout

- `Unity-Package/Assets/root`: Unity package root and OpenUPM manifest.
- `Unity-Tests`: Unity 2022.3, 2023.2, and Unity 6 test projects.

## License

Licensed under the [MIT + No Capture License (MITNC-1.1)](LICENSE).
