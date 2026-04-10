### Vertices File Format
**Purpose**: Defines the geometric shape of each kirigami tile

**Format**: Each line represents one polygonal tile with `3n` space-separated float values
```
x1 y1 z1 x2 y2 z2 x3 y3 z3 ... xn yn zn
```

![Illustration about how vertex file is organized](gallery/vertices_demo.png "An illustration of the vertex coordinates encoded in the input file via file parsing")

**Example** (Triangle):
```
0.0 0.0 0.0 1.0 0.0 0.0 0.5 1.0 0.0
```

**Example** (Quadrilateral):
```
0.0 0.0 0.0 1.0 0.0 0.0 1.0 1.0 0.0 0.0 1.0 0.0
```

**Important Notes**:
- Vertex ordering determines normal vector direction (right-hand rule)
- Consistent ordering across all tiles is crucial
- Each tile can have different numbers of vertices

### Constraints File Format
**Purpose**: Defines point-to-point connections between kirigami tiles

![Illustration for how constraint file represents connection](gallery/constraint_demo.png "")

**Format**: Each line specifies a connection between two tiles
```
tile1_index vertex1_index tile2_index vertex2_index connection_type
```

**Connection Types**:
- `1`: Bottom vertex connection (spherical joint)
- `2`: Top vertex connection (spherical joint)

**Example**:
```
0 0 1 1 1
0 1 1 2 2
2 3 3 0 1
```

**Important Notes**:
- All connections are implemented as point-to-point constraints
- Tile indices and vertex indices refer to the order in the corresponding file (0-indexed)
- Connection type determines whether bottom or top face vertices are connected, the program will create bottom vertex connection if there is no specific assignment like connection [p,i,q,j] without type.
- All indices are converted to 0-based internally (subtract 1 from 1-based indices)

### Target Vertices File Format (Optional)
**Purpose**: Defines the desired final configuration for target-based deployment

**Format**: Same as vertices file - each line represents the target shape of each tile
```
x1 y1 z1 x2 y2 z2 x3 y3 z3 ... xn yn zn
```

**Requirements**:
- Must have the same number of tiles as the initial vertices file
- Each tile must have the same number of vertices as in the initial configuration
- Vertex order must match the initial configuration
- Constraint endpoints in target configuration should be close together (< 0.1 units)