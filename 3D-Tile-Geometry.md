## Normal Vector Calculation

The normal is computed by the cross product of the first two edge vectors:

$$
n = \frac{(v1 - v0) × (v2 - v0)} { \|(v1 - v0) × (v2 - v0)\|}
$$

## Vertex Ordering Guidelines
- Use a consistent winding (all CW or all CCW)
- Right-hand rule determines positive normal direction
- Verify tiles extrude in expected directions

## Top vs Bottom Face
- Bottom face: original vertices from input
- Top face: bottom translated along +normal by brick_thickness
- Constraint types: 1 = bottom, 2 = top

## Common Issues
- Inverted tiles: fix vertex ordering
- Connection failures: verify top/bottom references
- Unexpected orientations: validate normals
