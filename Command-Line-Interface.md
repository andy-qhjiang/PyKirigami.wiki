### Required Arguments
When using folder-based models (Recommended):
- `--model`: Model folder name inside `data/` directory. Automatically loads `vertices.txt`, `constraints.txt`, and `target.txt` from the specified folder.

### Physics Parameters
- `--gravity`: Gravitational acceleration (default: 0)
- `--timestep`: Physics simulation timestep (default: 1/240)
- `--substeps`: Number of physics substeps per frame (default: 20)
- `-gf`, `--ground_friction`: Friction coefficient (default: 0.5)

### Force and Deployment Parameters
- `--target_vertices_file`: Path to target vertices configuration file (optional)
- `--cm_expansion`: Enable automatic center-of-mass expansion (alternative to target-based)
- `-ss`, `--spring_stiffness`: Generic spring stiffness used by force models (replaces `--target_stiffness`, default: 500)
- `-fd`, `--force_damping`: Generic damping used by force models (replaces `--target_damping`, default: 50)

### Geometry Parameters
- `-bt`, `--brick_thickness`: Thickness of extruded 3D tiles (z-height) (default: 0.02)

### Damping Parameters
- `--linear_damping`: Linear velocity damping (default: 0.05)
- `--angular_damping`: Angular velocity damping (default: 0.05)

### Visual Options
- `-gp`, `--ground_plane`: Add collision ground plane
- `-cd`, `--camera_distance`: Initial camera distance from origin (default: 8.0)