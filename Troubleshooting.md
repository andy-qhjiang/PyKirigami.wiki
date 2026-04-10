### Common Simulation Issues

#### Unstable Simulation
- **Symptoms**: Objects jittering, exploding, or moving erratically
- **Solutions**: 
  - Reduce `spring_stiffness` from default 500.0 to 100.0-300.0
  - Increase `force_damping` from default 50.0 to 75.0-100.0
  - Decrease physics `timestep` to 1/480 or smaller
  - Increase `substeps` to 30-50 for better numerical stability

#### Slow or No Deployment
- **Symptoms**: Target-based deployment progresses very slowly or stalls
- **Solutions**:
  - Increase `spring_stiffness` gradually (try 750.0-1000.0)
  - Ensure target vertices file is correctly formatted
  - Check that target configuration is physically achievable
  - Verify constraint connections allow required movement

#### Objects Fall Through Ground
- **Symptoms**: Simulation objects pass through the ground plane
- **Solutions**:
  - Enable `--ground_plane` option
  - Check that gravity is set appropriately (try `--gravity -100`)
  - Increase collision margin in physics settings

#### Excessive Oscillation
- **Symptoms**: Objects vibrate or oscillate around target positions
- **Solutions**:
  - Increase `force_damping` to 75.0-150.0
  - Increase system damping: `--linear_damping 2.5 --angular_damping 2.5`
  - Reduce `spring_stiffness` for gentler convergence
  - Check timestep is appropriate for force magnitudes