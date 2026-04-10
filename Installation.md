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