# KlakMath - Code Snippets

## Key Patterns

### 1. Generic Overload Strategy

**What**: Each tweening class provides overloads for all Unity math types (float, float2/3/4, quaternion), with identical logic adapted per type.

**Why**: Rather than forcing type abstraction or generics (which hurt performance in Unity), the static class repeats the implementation across type sections. This keeps hot loops fast while maintaining a clean API.

```csharp
// Same algorithm, three variants:
#region float support
public static float Step(float x, float target, float speed, float dt)
  => math.lerp(target, x, math.exp(-speed * dt));
#endregion

#region float3 support
public static float3 Step(float3 x, float3 target, float speed, float dt)
  => math.lerp(target, x, math.exp(-speed * dt));
#endregion
```

### 2. Stateful Tuple Returns with Physics

**What**: CdsTween returns state as a tuple `(position, velocity)`, encoding both position and momentum as first-class return values.

**Why**: This makes animations feel natural by modeling actual physics. The velocity persists across frames, allowing smooth deceleration. Returning tuples avoids mutable state, keeping the interface functional and composable.

```csharp
public static (float x, float v)
  Step((float x, float v) state, float target, float speed, float dt)
{
    var n1 = state.v - (state.x - target) * (speed * speed * dt);
    var n2 = 1 + speed * dt;
    var nv = n1 / (n2 * n2);
    return (state.x + nv * dt, nv);  // Position + velocity
}
```

### 3. Deterministic Hash-Based Randomness

**What**: XXHash wraps a fast cryptographic hash as a PRNG, allowing seeds to generate reproducible random values. Methods span scalar types and geometric primitives (OnSphere, InSphere, Rotation).

**Why**: This sidesteps frame-dependent RandomState in Unity—the same seed always produces identical sequences. Perfect for procedural generation or distributed systems.

```csharp
public float3 OnSphere(uint data)
{
    var phi = Float(math.PI * 2, data);
    var z = Float(-1, 1, data + 0x10000000);
    var w = math.sqrt(1 - z * z);
    return math.float3(math.cos(phi) * w, math.sin(phi) * w, z);
}
```
