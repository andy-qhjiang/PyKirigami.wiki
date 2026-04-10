### Code Structure



The simulator follows a clear three-controller architecture with distinct responsibilities:

![flowchart](gallery/flowchart.png)


#### Core Modules (`core/`)
- **`simulation.py`**: Simulation initialization and setup
  - `Simulation` class handles **initialization only**: loading data, creating bodies, setting up constraints
  - Integrates physics setup, geometry creation, and constraint management during initialization
  - Provides clean interface for simulation setup and data preparation
  

- **`simulation_controller.py`**: Runtime control and force application  
  - `SimulationController` handles **keyboard events and force application**
  - Processes keyboard events (R-reset, S-save, P-pause, Q-quit)
  - Applies target-based forces during simulation runtime
  - Manages simulation state transitions (pause/resume, reset)
  - Coordinates physics stepping with PyBullet engine

- **`interaction_controller.py`**: Mouse-based interaction system
  - `InteractionController` manages **mouse events only**
  - Implements ray casting for precise tile selection via right-click
  - Handles fix/unfix operations with visual feedback (red sphere indicators)
  - Processes mouse events and camera-relative coordinate transformation

#### Utility Modules (`utils/`)
- **`physics_utils.py`**: Centralized physics manipulation utilities
  - `fix_object_to_world()` / `unfix_object_from_world()`: Object constraint management
  - `fix_multiple_objects_to_world()`: Batch operations for pause functionality
  - `create_visual_indicator()` / `remove_visual_indicator()`: Visual feedback system
  - `setup_physics_engine()`: PyBullet initialization with optimized parameters

- **`geometry.py`**: 3D geometry calculations and mesh generation
  - `create_extruded_geometry()`: Converts 2D polygons to 3D extruded shapes
  - `create_brick_body()`: PyBullet rigid body creation with collision shapes
  - `create_constraints_between_bricks()`: Point-to-point constraint generation
  - `transform_local_to_world_coordinates()`: Coordinate system transformations
  - Normal vector computation and coordinate system management

- **`config.py`**: Configuration and argument parsing (renamed from `setup.py`)
  - `load_vertices_from_file()` / `load_constraints_from_file()`: Input file parsing
  - `validate_constraints()`: Constraint validation to ensure compatibility
  - `parse_arguments()`: Command-line interface definition
  - Parameter default value management

#### Central Simulation Data Structure

The simulation maintains a central data dictionary that coordinates state across all modules:

| **Component** | **Type** | **Description** |
|---------------|----------|-----------------|
| `args` | Configuration object | User-defined simulation parameters including gravity, damping coefficients, and brick thickness |
| `bricks` | List of integers | PyBullet body IDs for all kirigami tiles, used for applying forces and querying state |
| `local_coords` | Nested coordinate arrays | Local vertex coordinates organized per tile, enabling efficient world-space transformations |
| `constraint_ids` | List of integers | PyBullet constraint IDs representing connections between tiles |
| `target_vertices` | Nested coordinate arrays | Target positions for all vertices during deployment (optional) |

**Data Flow**:
1. **Initialization**: `Simulation` class creates and populates this structure
2. **Runtime**: `SimulationController` and `InteractionController` read from this structure
3. **Reset**: `SimulationController` recreates the structure using stored `args`
4. **Updates**: Only the `SimulationController` modifies the structure during reset operations


#### Main Entry Point
- **`run_sim.py`**: Application entry point and simulation orchestration
  - Coordinates initialization of all three controller subsystems
  - Creates and manages the central simulation data structure  
  - Implements the main simulation loop with keyboard/mouse event processing
  - Handles graceful shutdown and resource cleanup
  - Provides comprehensive command-line interface and usage examples
  - **Architecture Integration**: 
    - Instantiates `Simulation` for initialization
    - Creates `SimulationController` with simulation data for runtime control
    - Sets up `InteractionController` for mouse-based user interaction

#### Design Principles
- **Modular Architecture**: Clear separation of concerns across three main controllers
  - **Initialization**: `Simulation` class handles setup and data preparation
  - **Runtime Control**: `SimulationController` manages physics stepping and force application  
  - **User Interaction**: `InteractionController` processes mouse events
- **Centralized Data**: Unified simulation data structure coordinates state across modules
- **Clean Interfaces**: Modules communicate through well-defined APIs and shared data structure
- **Error Handling**: Comprehensive validation and graceful error recovery
- **Performance Optimization**: Physics engine tuned for stability and speed

#### Extension Points
- **Custom Force Models**: Extend force application methods in `SimulationController`
- **New Interaction Modes**: Add methods to `InteractionController` class
- **File Format Support**: Extend data loading functions in `config.py`
- **Visualization Features**: Modify rendering setup in `physics_utils.py`
- **Simulation Analytics**: Access central data structure for real-time analysis

---