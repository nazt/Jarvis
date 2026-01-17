# KlakMath - Architecture

## What It Does

KlakMath is a specialized extension library for Unity's Mathematics package (the DOTS-focused burst-compiled math library). It bridges the gap between Unity's low-level high-performance math primitives and practical real-world needs by providing tweening, procedural noise generation, deterministic hashing for randomization, and rotation utilities.

The project exists to solve a specific problem: while Unity.Mathematics provides excellent scalar and SIMD operations, it lacks higher-level algorithmic tools commonly needed in interactive applications. KlakMath fills this gap with carefully optimized implementations that maintain the library's commitment to zero-allocation, Burst-compilable code.

The library targets developers building performance-sensitive applications—particularly games and real-time graphics systems—who need both mathematical elegance and execution speed.

## How It Works

KlakMath operates on a principle of **generic, type-agnostic implementations**. Rather than force developers to work with a single type, each component (tweening, noise, hashing) provides overloaded methods supporting scalars (float), vectors (float2, float3, float4), and quaternions.

The core mechanism: **state-driven interpolation and procedural generation**.

- **Tweening** maintains position/velocity tuples through critically damped spring or exponential models
- **Noise** uses gradient noise techniques—computing cell contributions based on spatial position
- **XXHash** converts a hash function into a deterministic PRNG, making outputs reproducible yet random

## Components

| Component | Purpose |
|-----------|---------|
| **CdsTween** | Critically damped spring interpolation for smooth, physically-plausible motion |
| **ExpTween** | Exponential decay interpolation for simpler spring-like easing |
| **Noise** | Perlin-style gradient noise with 1D/2D/3D/4D support and fractal composition |
| **XXHash** | Fast deterministic hash function as PRNG with geometric utilities |
| **Rotation** | Helper for quaternion rotations between two arbitrary 3D vectors |
| **RandomExtensions** | Convenience methods for disk/sphere sampling |
| **Klak.Math.asmdef** | Assembly definition for clean compilation |

These components work in concert through shared patterns: all support generic types, all operate on immutable data (structs), and all maintain Burst compatibility. The Noise system uses XXHash internally for seeded randomness.

## Dependencies

| Package | Why |
|---------|-----|
| **com.unity.mathematics** | Core SIMD math primitives (float2/3/4, quaternion) for Burst-compilable code |
| **Unity 2022.3+** | Minimum runtime for C# 9+ features |

---

**Package ID**: `jp.keijiro.klak.math`
**Version**: 2.1.1
