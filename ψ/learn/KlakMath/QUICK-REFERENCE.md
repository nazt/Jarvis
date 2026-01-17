# KlakMath - Quick Reference

## Install

Add Keijiro's scoped registry to `manifest.json`:
```json
{
  "scopedRegistries": [
    {
      "name": "Keijiro",
      "url": "https://registry.npmjs.com",
      "scopes": ["jp.keijiro"]
    }
  ],
  "dependencies": {
    "jp.keijiro.klak.math": "2.1.1"
  }
}
```

## Key Files

| File | Purpose |
|------|---------|
| `Runtime/ExpTween.cs` | Exponential easing (simple spring) |
| `Runtime/CdsTween.cs` | Critically damped spring (physics-based) |
| `Runtime/XXHash.cs` | Deterministic hash-based PRNG |
| `Runtime/Noise.cs` | Gradient noise (Perlin-style) |
| `Runtime/Rotation.cs` | Vector-to-vector rotation |
| `Runtime/RandomExtensions.cs` | Disk/sphere sampling utilities |

## Entry Points

- Main: `Runtime/` (pure math utilities, no MonoBehaviour)
- Namespace: `Klak.Math`
- Assembly: `Klak.Math.asmdef`

## Usage Examples

```csharp
using Klak.Math;

// Exponential tween
float smoothed = ExpTween.Step(current, target, speed, deltaTime);

// Spring physics tween
(pos, vel) = CdsTween.Step((pos, vel), target, speed, deltaTime);

// Deterministic random
var hash = new XXHash(seed);
float3 point = hash.OnSphere(data);

// Noise
float n = Noise.Float(position, frequency);
```

## Links

- Repo: https://github.com/keijiro/KlakMath
- Registry: https://gist.github.com/keijiro/f8c7e8ff29bfe63d86b888901b82644c
