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

### File Format Errors

#### Vertex Count Mismatch
- **Error**: Target file has different number of tiles than initial vertices
- **Solution**: Ensure target vertices file has exactly same number of lines as vertices file