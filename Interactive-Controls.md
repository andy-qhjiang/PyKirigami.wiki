### Mouse Controls
- **Left-click + drag**: Apply forces to tiles
- **Right-click on tile**: Toggle fix/unfix (red sphere indicates fixed)
- **Scroll wheel**: Zoom in/out
- **Ctrl + left-click + drag**: Rotate camera
- **Ctrl + right-click + drag**: Zoom
- **Ctrl + middle-click + drag**: Pan camera

### Keyboard Controls
- **R**: Reset simulation to initial state
- **S**: Save current vertex positions
- **P**: Toggle pause/resume simulation (uses fixed constraints for stable pausing)
- **Q**: Quit simulation

> **Note**: The pause functionality (P key) now uses PyBullet's fixed constraints to freeze all objects in place, preventing unwanted movement due to gravity or residual forces. This provides much more stable pausing behavior compared to velocity-based methods.

### Camera Navigation
[Detailed camera control instructions]

### Tile Manipulation
[Instructions for interacting with individual tiles]