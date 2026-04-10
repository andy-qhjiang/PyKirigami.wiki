## 3D Tile Geometry and Normal Vector Orientation

### Understanding Normal Vector Calculation To Extrude Face
The normal vector is computed using the cross product of the first two edge vectors:
```
n = (v1 - v0) × (v2 - v0) / ||(v1 - v0) × (v2 - v0)||
```

### Vertex Ordering Guidelines
- **Consistent ordering**: Use either all clockwise or all counter-clockwise
- **Right-hand rule**: Determines which direction is "up" (positive normal)
- **Visual verification**: Check that all tiles extrude in expected directions

![illustration for extrusion](gallery/extrusion_demo.png "")

### Top vs Bottom Face Assignment
- **Bottom face**: Original vertices from input file
- **Top face**: Vertices translated along positive normal direction
- **Constraint types**: Type 1 connects bottom vertices, Type 2 connects top vertices

### Common Issues and Troubleshooting
- **Inverted tiles**: Check vertex ordering consistency
- **Connection failures**: Verify top/bottom vertex specifications
- **Unexpected orientations**: Validate normal vector directions

---

## Inter-Tile and Tile-World Connections

### Connection Types

#### Spherical Joints (Type 1 & 2)
- **Type 1**: Connect bottom vertices of two tiles
- **Type 2**: Connect top vertices of two tiles
- **Behavior**: Allows full rotational freedom around connection point
- **Use case**: Flexible hinges, ball-and-socket joints

#### Hinge Connections
- **Implementation**: Two spherical joints constraining rotation to one axis
- **Configuration**: Requires two constraint lines with shared tiles
- **Behavior**: Single-axis rotation
- **Use case**: Door hinges, folding mechanisms

#### Fixed Connections
- **Implementation**: PyBullet `JOINT_FIXED` constraints that eliminate all degrees of freedom
- **Tile-to-World**: Uses `fix_object_to_world()` to anchor tiles to world frame at current position/orientation
- **Configuration**: Applied programmatically through interactive controls (right-click) or pause mechanism
- **Behavior**: Complete immobilization - no translation or rotation
- **Use case**: Temporary anchoring, pause functionality, user-controlled tile fixing
- **Technical details**: 
  - Constraint created with `p.createConstraint()` using `p.JOINT_FIXED` type
  - High maximum force (`1e10`) ensures rigid attachment
  - Preserves current position and orientation when applied
  - Removable via `unfix_object_from_world()` to restore dynamics
- **Visual feedback**: Red sphere indicators show fixed tiles in interactive mode

---

## Force Models and Deployment Mechanisms

### Target-Based Deployment Forces

The simulator uses a sophisticated vertex-based force model to guide kirigami structures toward their target configurations. This system operates by applying forces to individual vertices and computing the resultant forces and torques for each tile.

#### Vertex-Based Force Calculation
**Individual Vertex Force**: For each vertex `i`:
```
F_i = k × (target_position_i - current_position_i)
```

**Net Force on Tile**: Sum of all vertex forces:
```
F_net = Σ F_i - μ_linear × v_linear
```

**Net Torque on Tile**: Cross product of position vectors and forces:
```
τ_net = Σ (r_i × F_i) - μ_angular × v_angular
```

Where:
- `k`: Spring stiffness parameter (`spring_stiffness`, alias: `target_stiffness`, default: 500.0)
- `μ_linear`: Linear damping coefficient (`force_damping`, alias: `target_damping`, default: 50.0)
- `μ_angular`: Angular damping from system parameters
- `r_i`: Vector from tile center to vertex `i`
- `v_linear`, `v_angular`: Linear and angular velocities

#### Real-Time Coordinate Transformation
The system dynamically computes current vertex positions by transforming local coordinates to world coordinates:
```
world_vertex_i = R × local_vertex_i + center_position
```
Where `R` is the rotation matrix derived from the tile's current orientation quaternion.

#### Force Application Process
1. **Vertex Position Update**: Transform local bottom vertices to current world coordinates
2. **Force Calculation**: Compute individual vertex forces toward target positions
3. **Force Summation**: Calculate net force and torque for each tile
4. **Damping Application**: Apply velocity-proportional damping
5. **Physics Integration**: Apply forces and torques through PyBullet

### Automatic Expansion Forces
This mode expands the structure from its computed center using a simple, stable model:

Per-tile force:
```
F = k * (pos - center) - c * v
```
Where `center` is the mean position of all tiles, `k = --spring_stiffness`, `c = --force_damping`.

Example:
```
python run_sim.py --vertices_file data/tangram_vertices.txt --constraints_file data/tangram_constraints.txt --auto_expansion --spring_stiffness 80 --force_damping 10 --brick_thickness 0.05
```

### Environmental Forces
- **Gravity**: Configurable magnitude and direction (default: 0, disabled)
- **System Damping**: Linear and angular velocity reduction (`linear_damping`, `angular_damping`)
- **Ground Plane**: Optional collision surface for realistic physics interaction

### Manual Interaction Forces
- **Right-click fixing**: Uses constraint-based object fixing (see Interactive Controls)
- **Physics manipulation**: Direct interaction through PyBullet's built-in camera controls
- **Pause mechanism**: Constraint-based freezing of all objects

### Parameter Tuning Guidelines
- **Start with defaults**: `spring_stiffness=500.0`, `force_damping=50.0` are optimized for most cases
- **Increase stiffness**: 750-1000 for faster deployment (monitor stability)
- **Increase damping**: 75-150 if oscillations occur
- **Adjust timestep**: Smaller values (1/480) for high-stiffness simulations
- **Balance forces**: Higher stiffness requires proportional damping increase