# Input Data Format

Defines the geometric shape and connections of each kirigami tile.

## Vertices File Format
Each line represents one polygonal tile with 3n space-separated float values:

```
x1 y1 z1 x2 y2 z2 x3 y3 z3 ... xn yn zn
```

Notes:
- Vertex ordering determines normal direction (right-hand rule)
- Consistent ordering across tiles is crucial
- Each tile can have a different number of vertices

## Constraints File Format
Each line specifies a connection:

```
tile1_index vertex1_index tile2_index vertex2_index connection_type
```

Connection types:
- 1: Bottom vertex (spherical)
- 2: Top vertex (spherical)

Notes:
- Indices are 1-based in file; converted to 0-based internally
- If type omitted, program defaults to bottom-vertex connection

## Target Vertices File (Optional)
Same layout as vertices. Must match tile/vertex counts and order. Constraint endpoints in the target should be close (< 0.1).