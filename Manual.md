## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [Input Data Format](#input-data-format)
   - 4.1 [Vertices File Format](#vertices-file-format)
   - 4.2 [Constraints File Format](#constraints-file-format)
   - 4.3 [Force Bricks File Format (Optional)](#force-bricks-file-format-optional)
5. [Command-Line Arguments](#command-line-arguments)
  - 5.1 [Required Arguments](#required-arguments)
  - 5.2 [Physics Parameters](#physics-parameters)
  - 5.3 [Force and Deployment Parameters](#force-and-deployment-parameters)
  - 5.4 [Geometry Parameters](#geometry-parameters)
  - 5.5 [Damping Parameters](#damping-parameters)
  - 5.6 [Visual Options](#visual-options)
6. [3D Tile Geometry and Normal Vector Orientation](#3d-tile-geometry-and-normal-vector-orientation)
   - 6.1 [Understanding Normal Vector Calculation](#understanding-normal-vector-calculation)
   - 6.2 [Vertex Ordering Guidelines](#vertex-ordering-guidelines)
   - 6.3 [Top vs Bottom Face Assignment](#top-vs-bottom-face-assignment)
   - 6.4 [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
7. [Inter-Tile Connections](#inter-tile-connections)
   - 7.1 [Connection Types](#connection-types)
     - 7.1.1 [Spherical Joints (Type 1 & 2)](#spherical-joints-type-1--2)
     - 7.1.2 [Hinge Connections](#hinge-connections)
     - 7.1.3 [Rigid Connections](#rigid-connections)
   - 7.2 [Constraint File Specification](#constraint-file-specification)
   - 7.3 [Best Practices for Defining Connections](#best-practices-for-defining-connections)
8. [Force Models and Deployment Mechanisms](#force-models-and-deployment-mechanisms)
   - 8.1 [Automatic Expansion Forces](#automatic-expansion-forces)
   - 8.2 [Manual Force Application](#manual-force-application)
   - 8.3 [Environmental Forces](#environmental-forces)
   - 8.4 [Parameter Tuning Guidelines](#parameter-tuning-guidelines)
9. [Interactive Controls](#interactive-controls)
   - 9.1 [Mouse Controls](#mouse-controls)
   - 9.2 [Keyboard Controls](#keyboard-controls)
   - 9.3 [Camera Navigation](#camera-navigation)
   - 9.4 [Tile Manipulation](#tile-manipulation)
10. [Example Projects](#example-projects)
    - 10.1 [2D-to-2D Deployments](#2d-to-2d-deployments)
      - 10.1.1 [Square-to-Circle Transformation](#square-to-circle-transformation)
      - 10.1.2 [Tangram Puzzle](#tangram-puzzle)
    - 10.2 [2D-to-3D Deployments](#2d-to-3d-deployments)
      - 10.2.1 [Fan Structure](#fan-structure)
      - 10.2.2 [Cylinder Formation](#cylinder-formation)
    - 10.3 [3D-to-3D Deployments](#3d-to-3d-deployments)
      - 10.3.1 [Cube-to-Sphere Transformation](#cube-to-sphere-transformation)
      - 10.3.2 [Tubular Structures](#tubular-structures)
11. [Advanced Usage](#advanced-usage)
    - 11.1 [Custom Force Application](#custom-force-application)
    - 11.2 [Simulation State Management](#simulation-state-management)
    - 11.3 [Data Export and Analysis](#data-export-and-analysis)
    - 11.4 [Performance Optimization](#performance-optimization)
12. [Troubleshooting](#troubleshooting)
    - 12.1 [Common Simulation Issues](#common-simulation-issues)
    - 12.2 [File Format Errors](#file-format-errors)
    - 12.3 [Physics Stability Problems](#physics-stability-problems)
    - 12.4 [Visualization Issues](#visualization-issues)
13. [Development and Extension](#development-and-extension)
    - 13.1 [Code Structure](#code-structure)
    - 13.2 [Adding New Features](#adding-new-features)
    - 13.3 [Custom Force Models](#custom-force-models)
    - 13.4 [Integration with Other Tools](#integration-with-other-tools)
14. [Technical Background](#technical-background)
    - 14.1 [PyBullet Physics Engine](#pybullet-physics-engine)
    - 14.2 [Rigid Body Dynamics](#rigid-body-dynamics)
    - 14.3 [Constraint Solving](#constraint-solving)
    - 14.4 [Numerical Considerations](#numerical-considerations)
15. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
16. [Contributing](#contributing)
17. [Citation](#citation)
18. [License](#license)
19. [Contact](#contact)

---

## Overview

PyKirigami is an open-source Python toolbox for simulating the 2D and 3D deployment of general kirigami metamaterials. The simulator utilizes the PyBullet physics engine and is capable of simulating 2D-to-2D, 2D-to-3D, and 3D-to-3D kirigami deployments with interactive controls.

### Key Features
- **Multi-dimensional deployment simulation**: Support for 2D-to-2D, 2D-to-3D, and 3D-to-3D transformations
- **Physics-based simulation**: Powered by PyBullet for realistic physics behavior
- **Interactive controls**: Real-time manipulation and parameter adjustment
- **Flexible input format**: Support for arbitrary polygonal tiles and connection patterns
- **Multiple connection types**: Spherical joints, Fixed joints
- **Automated and manual deployment**: Both programmatic and interactive force application
- **Real-time visualization**: 3D rendering with camera controls and visual feedback

### Applications
- Kirigami metamaterial design and analysis
- Deployable structure simulation
- Mechanical metamaterial exploration
- Educational demonstrations of kirigami principles
- Research in shape-morphing materials

---

## Installation

### Prerequisites
- Python 3.7 or higher
- NumPy
- PyBullet


### Installation Steps
```bash
# Clone the repository
git clone [repository-url]
cd Kirigami_simulation_3D

# Install dependencies
pip install numpy pybullet
```

**Note**: You may encounter issues when installing PyBullet through pip, as it requires C++ dependencies to compile source files. For a smoother installation experience, we recommend using a conda environment with conda-forge, which provides pre-compiled and compitable packages. 

```bash
# Alternative installation using conda
conda create -n kirigami python=3.13
conda activate kirigami
conda install -c conda-forge numpy pybullet
```

# Run a test simulation

## Quick Start

### Target-Based Deployment (Recommended)
```bash
python run_sim.py --vertices_file data/partialSphere_vertices.txt --constraints_file data/partialSphere_constraints.txt --target_vertices_file data/partialSphere_target.txt --brick_thickness 0.02
```

### Basic Physics Simulation
```bash
python run_sim.py --vertices_file data/tangram_vertices.txt --constraints_file data/tangram_constraints.txt --ground_plane --gravity -100 --brick_thickness 0.2
```

### Running Your First Simulation
1. Prepare your input files (vertices, constraints, and optionally target vertices)
2. Run the simulation with basic parameters (default stiffness and damping are optimized)
3. Use mouse and keyboard controls to interact
4. Save simulation state when desired

**Note**: The default `spring_stiffness` (500.0) and `force_damping` (50.0) parameters are carefully tuned for stable deployment. (Aliases `target_stiffness`/`target_damping` are supported.) Advanced users can adjust these for specific behaviors.

---

## Input Data Format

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
- Tile indices and vertex indices refer to the order in the corresponding file (1-indexed)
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

---

## Command-Line Arguments

### Required Arguments
- `--vertices_file`: Path to initial vertices definition file
- `--constraints_file`: Path to constraints definition file

### Physics Parameters
- `--gravity`: Gravitational acceleration (default: 0)
- `--timestep`: Physics simulation timestep (default: 1/240)
- `--substeps`: Number of physics substeps per frame (default: 20)

### Force and Deployment Parameters
- `--target_vertices_file`: Path to target vertices configuration file (enables target-driven deployment)
- `--auto_expansion`: Enable automatic center-of-mass expansion (alternative to target-based)
- `--spring_stiffness`: Generic spring stiffness used by force models (alias of `--target_stiffness`)
- `--force_damping`: Generic damping used by force models (alias of `--target_damping`)

### Geometry Parameters
- `--brick_thickness`: Thickness of extruded 3D tiles (default: 0.02)

### Damping Parameters
- `--linear_damping`: Linear velocity damping (default: 1)
- `--angular_damping`: Angular velocity damping (default: 1)

### Visual Options
- `--ground_plane`: Add collision ground plane
- `--camera_distance`: Initial camera distance from origin (default: 8.0)

---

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

---