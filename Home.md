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
python run_sim.py --model partialSphere --brick_thickness 0.02
```

### Basic Physics Simulation
```bash
python run_sim.py --model tangram --ground_plane --gravity -100 --brick_thickness 0.2
```

### Running Your First Simulation
1. Prepare your input files (vertices, constraints, and optionally target vertices)
2. Run the simulation with basic parameters (default stiffness and damping are optimized)
3. Use mouse and keyboard controls to interact
4. Save simulation state when desired
