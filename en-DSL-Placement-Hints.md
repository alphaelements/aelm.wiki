> 📖 [日本語版はこちら](ja-DSL-Placement-Hints)

# DSL Placement Hints

## 1. Overview

Placement hints control where component instances appear on the schematic grid. They are specified as **instance-level properties** (outside the parameter parentheses) when declaring instances inside a `module` block.

> **⚠ Design principle: AELM does not rely on auto-layout.**
> For every diagram kind — circuits, block diagrams, flow charts — the correct authoring style is **explicit placement**. Anchor one **key component** with an absolute `place: (x, y)`, then position every other instance **pin-relative** to that key component (or to a previously placed peer). Auto-layout exists only as a fallback when no hint is given; it is not the design target. Complaints like "the diagram spreads into a big circle" or "uses too much space" are fixed by adding `place:` hints, not by tuning the layout engine.

```
module Amplifier {
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4) rot: 90
    }
}
```

## 2. Coordinate System

AELM uses a **grid-based coordinate system**:

| Property    | Value                               |
|-------------|-------------------------------------|
| Grid unit   | 1 grid unit = 2.54 mm = 100 mil     |
| Origin      | (0, 0) at **top-left** of the sheet |
| X axis      | Increases to the **right**          |
| Y axis      | Increases **downward**              |

All `place:` coordinates are expressed in grid units (integers or floats).

## 3. Absolute Placement

Use `place: (x, y)` to set an instance at a specific grid position.

```
Q1: NPN place: (5, 8)
VCC: PowerFlag place: (10, 0)
GND: PowerFlag place: (10, 20)
```

The instance's **origin point** (its first pin by default, or the anchor pin if specified) is placed at the given coordinates.

## 4. Pin-Relative Placement

Use `place: Instance.pin(dx, dy)` to position a component relative to another instance's pin. The offset `(dx, dy)` is added to the resolved pin position.

```
RC1: Resistor place: Q1.c(0, -4) rot: 90
R_BIAS: Resistor place: Q1.b(-2, 0)
```

In this example:
- `RC1` is placed 4 grid units **above** the collector pin of `Q1`
- `R_BIAS` is placed 2 grid units **to the left** of the base pin of `Q1`

Pin-relative placement is the recommended approach for building connected sub-circuits, since moving the anchor component automatically repositions all dependent components.

## 4.5 Component-Relative Placement (no pin)

Use `place: Instance(dx, dy)` to anchor on the referenced instance's **origin / centre** instead of one of its pins. The offset `(dx, dy)` is added to the instance's body position.

```
D1: LED  place: (0, 0)
N_LED: note "indicator" place: D1(0, -3)
```

This form is most useful for **notes** that should sit relative to a symbol body without naming a specific pin (`place: D1(0, -3)` is shorter and sturdier than `place: D1.k(0, -3)` if the package later renames its pins). Instances may also use it when they just need to track another instance's centre.

## 5. Anchor Pin

By default, the instance's origin point is its first pin. Use `anchor: pin_name` to specify which pin of **this** instance lands at the target position.

```
D1: LED anchor: cathode place: (10, 5)
```

Here, `D1`'s **cathode** pin is placed at grid position (10, 5). The rest of the component is positioned relative to the cathode.

This is useful when you want a specific pin to align with a net or another component's pin:

```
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

```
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

```
// PNP transistor mirrored for top-side placement
Q2: PNP place: (8, 3) mirror: horizontal

// Op-amp with inverted input arrangement
U1: OpAmp place: (12, 10) mirror: vertical
```

## 7a. Lock Level

`lock:` controls how aggressively the layout engine can move an instance. Lock state is structural (it constrains placement), so it lives in the `.aelm` source — not in `.astyle`, which is reserved for visual properties (#133).

```
R1: Resistor place: (5, 3) lock: layout_locked
Q1: NPN   place: (12, 8) rot: 90 lock: full_locked
```

| Value | Behaviour |
|-------|-----------|
| `unlocked` (default) | Force-directed layout and grid snap apply normally |
| `group_locked` | Relative positions within a group are preserved |
| `layout_locked` | Absolute position is preserved; routing may still move |
| `route_locked` | Routing segments are locked in addition to layout |
| `full_locked` | Completely immutable |

Omit the hint for the default `unlocked` case. Running `aelm apply-lock <file> <instance> unlocked` removes an existing hint rather than writing a redundant annotation.

## 8. Transformation Order

When both `mirror:` and `rot:` are specified, **mirror is applied first**, then rotation. This matches the convention used by most EDA tools.

```
// Mirror first, then rotate
Q3: NPN place: (15, 8) mirror: horizontal rot: 90
```

## 9. Combined Hints

Multiple placement hints can be combined in any order on a single instance declaration. All hints are instance-level properties and appear **outside** the parameter parentheses.

```
RE2: Resistor place: Q2.e(0, 4) rot: 180
D1: LED anchor: anode place: R_LIMIT.p2(0, 2) rot: 270
Q4: PNP place: (20, 5) mirror: horizontal rot: 90
```

## 9a. Block and Flow Node Primitives

Placement hints also apply to the `block(...)` and `flow_node(...)` primitives introduced in Phase 4.5. They use exactly the same `place:` / `rot:` / `lock:` syntax as regular instances, and the same absolute vs. pin-relative resolver runs for them.

```
module PowerOnFlow {
    stereotype: flow_chart

    instances {
        START:    flow_node(shape: start,   label: "Power On")    place: (5, 0)
        SELFTEST: flow_node(shape: process, label: "Self-Test")   place: START.out(0, 4)
        OK:       flow_node(shape: decision, label: "Pass?")      place: SELFTEST.out(0, 4)

        // Retry branch is authored in its own left-hand column so the
        // back edge routes around the main flow instead of slicing
        // through intermediate nodes.
        LOGERR:   flow_node(shape: document, label: "Log Error")  place: OK.out(-6, 0)
        WAIT:     flow_node(shape: delay,    label: "Wait 5s")    place: SELFTEST.out(-6, 0)
    }

    flow {
        START -> SELFTEST -> OK
        OK ->{yes} LOAD
        OK ->{no} LOGERR -> WAIT -> SELFTEST
    }
}
```

Rules specific to block-diagram and flow-chart symbols:

- `block(...)` accepts `place:`, `rot:`, and `lock:` exactly like a part instance.
- `flow_node(...)` accepts `place:` and `lock:`, but **not** `rot:` — flow-chart symbols are orientation-fixed by the spec.
- Pin-relative anchors reference the target instance's origin when the referenced pin name does not match an actual pin (common for bare flow nodes, which expose no pins). `OK.out(0, 4)` is therefore a shorthand for "4 grid units below OK's origin".
- When authoring flow charts with retry / back branches, always place the back-target in its own column or row. Relying on auto layout for a back-edge will typically produce a line that slices through intermediate symbols.

## 10. Auto Layout

When **no placement hints** are given, the auto-layout engine uses a **force-directed algorithm** to position components. The algorithm considers:

- Net connectivity (connected components are placed closer together)
- Component size and pin count
- Minimum spacing constraints
- Signal flow direction (inputs left, outputs right)

```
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

1. **Anchor the key component first (most important)** -- Pick the most central instance in the module (main transistor, IC, system-under-design block, flow-chart entry node, etc.) and fix it with `place: (x, y)`. This becomes the reference point for every other placement.

2. **Place everything else pin-relative** -- Second and subsequent instances use `place: KeyPart.pin(dx, dy)`, or a pin-relative anchor on another already-placed peer. Do not scatter multiple absolute coordinates. Moving the key component then brings its neighbourhood along.

3. **Do not expect much from auto-layout** -- Instances without hints fall back to the force-directed auto-layout, but it is exactly that: a **fallback**. If the result looks "spread into a big circle", "wastefully wide", or "scattered", the cause is missing `place:` hints, not a bad layout algorithm — do not try to fix it by tuning the engine.

4. **Flow / block diagrams follow the same rule** -- `flow_node` and `block` instances obey the same principle. When a flow chart has a retry / back-branch edge, the author is responsible for placing the target node **on a lower (or upper) row** via `place:` so the edge does not slice through intermediate nodes. Auto-routing will not avoid intermediate geometry for you.

5. **Align power rails** -- Place power symbols (`VCC`, `GND`) at consistent X coordinates along the top and bottom of the schematic.

6. **Use rotation for readability** -- Vertical resistors (`rot: 90`) in vertical signal paths improve schematic clarity.

7. **Group by function** -- Place components that form a functional block (e.g., a bias network, a filter stage) near each other using relative placement.
