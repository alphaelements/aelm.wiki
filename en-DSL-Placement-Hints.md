> 📖 [日本語版はこちら](../ja/DSL-Placement-Hints)

# DSL Placement Hints

## 1. Overview

Placement hints control where component instances appear on the schematic grid. They are specified as **instance-level properties** (outside the parameter parentheses) when declaring instances inside a `module` block. When no hints are given, the auto-layout engine determines positions automatically.

```aelm
module Amplifier {
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4) rot: 90
    }
}
```

## 2. Coordinate System

Aelm uses a **grid-based coordinate system**:

| Property    | Value                               |
|-------------|-------------------------------------|
| Grid unit   | 1 grid unit = 2.54 mm = 100 mil     |
| Origin      | (0, 0) at **top-left** of the sheet |
| X axis      | Increases to the **right**          |
| Y axis      | Increases **downward**              |

All `place:` coordinates are expressed in grid units (integers or floats).

## 3. Absolute Placement

Use `place: (x, y)` to set an instance at a specific grid position.

```aelm
Q1: NPN place: (5, 8)
VCC: PowerFlag place: (10, 0)
GND: PowerFlag place: (10, 20)
```

The instance's **origin point** (its first pin by default, or the anchor pin if specified) is placed at the given coordinates.

## 4. Pin-Relative Placement

Use `place: Instance.pin(dx, dy)` to position a component relative to another instance's pin. The offset `(dx, dy)` is added to the resolved pin position.

```aelm
RC1: Resistor place: Q1.c(0, -4) rot: 90
R_BIAS: Resistor place: Q1.b(-2, 0)
```

In this example:
- `RC1` is placed 4 grid units **above** the collector pin of `Q1`
- `R_BIAS` is placed 2 grid units **to the left** of the base pin of `Q1`

Pin-relative placement is the recommended approach for building connected sub-circuits, since moving the anchor component automatically repositions all dependent components.

## 5. Anchor Pin

By default, the instance's origin point is its first pin. Use `anchor: pin_name` to specify which pin of **this** instance lands at the target position.

```aelm
D1: LED anchor: cathode place: (10, 5)
```

Here, `D1`'s **cathode** pin is placed at grid position (10, 5). The rest of the component is positioned relative to the cathode.

This is useful when you want a specific pin to align with a net or another component's pin:

```aelm
C_BYPASS: Capacitor anchor: p1 place: U1.vcc(0, 2)
```

## 6. Rotation

Use `rot:` to rotate an instance counter-clockwise in 90-degree increments.

| Value      | Effect                     |
|------------|----------------------------|
| `rot: 0`   | No rotation (default)      |
| `rot: 90`  | Rotate 90° counter-clockwise  |
| `rot: 180` | Rotate 180° (upside-down)  |
| `rot: 270` | Rotate 270° counter-clockwise |

Common use cases:

```aelm
// Vertical resistor
R1: Resistor(value: 10k) place: (3, 5) rot: 90

// Upside-down power symbol
VCC: PowerFlag place: (10, 0) rot: 180
```

## 7. Mirror

Use `mirror:` to flip a component along an axis.

| Value                | Effect                                       |
|----------------------|----------------------------------------------|
| `mirror: horizontal` | Flip left-right (across the vertical axis)   |
| `mirror: vertical`   | Flip top-bottom (across the horizontal axis) |
| `mirror: both`       | Flip both axes (equivalent to `rot: 180`)    |

```aelm
// PNP transistor mirrored for top-side placement
Q2: PNP place: (8, 3) mirror: horizontal

// Op-amp with inverted input arrangement
U1: OpAmp place: (12, 10) mirror: vertical
```

## 8. Transformation Order

When both `mirror:` and `rot:` are specified, **mirror is applied first**, then rotation. This matches the convention used by most EDA tools.

```aelm
// Mirror first, then rotate
Q3: NPN place: (15, 8) mirror: horizontal rot: 90
```

## 9. Combined Hints

Multiple placement hints can be combined in any order on a single instance declaration. All hints are instance-level properties and appear **outside** the parameter parentheses.

```aelm
RE2: Resistor place: Q2.e(0, 4) rot: 180
D1: LED anchor: anode place: R_LIMIT.p2(0, 2) rot: 270
Q4: PNP place: (20, 5) mirror: horizontal rot: 90
```

## 10. Auto Layout

When **no placement hints** are given, the auto-layout engine uses a **force-directed algorithm** to position components. The algorithm considers:

- Net connectivity (connected components are placed closer together)
- Component size and pin count
- Minimum spacing constraints
- Signal flow direction (inputs left, outputs right)

```aelm
module SimpleCircuit {
    instances {
        // No placement hints -- auto layout decides positions
        R1: Resistor(value: 10k)
        C1: Capacitor(value: 100n)
        U1: OpAmp
    }
}
```

You can mix auto-placed and manually-placed components in the same module. Manually-placed components act as fixed anchors for the auto-layout algorithm.

## 11. Best Practices

1. **Place critical components first** -- Start with the main active devices (transistors, ICs) at absolute positions, then use pin-relative placement for surrounding passive components.

2. **Use pin-relative placement for dependent components** -- Resistors, capacitors, and other passives connected to an active device should reference its pins. This keeps the sub-circuit intact when the anchor is moved.

3. **Align power rails** -- Place power symbols (`VCC`, `GND`) at consistent X coordinates along the top and bottom of the schematic.

4. **Use rotation for readability** -- Vertical resistors (`rot: 90`) in vertical signal paths improve schematic clarity.

5. **Minimize absolute coordinates** -- Over-reliance on absolute placement makes schematics brittle. Prefer pin-relative placement where possible.

6. **Group by function** -- Place components that form a functional block (e.g., a bias network, a filter stage) near each other using relative placement.
