# Troubleshooting Guide

Common issues and solutions for PandaDock users.

---

## Installation Issues

### `ModuleNotFoundError: No module named 'pandadock'`

**Cause**: PandaDock not installed or not in Python path

**Solution**:
```bash
# From PandaDock directory
pip install -e .

# Verify installation
pandadock --version
python -c "import pandadock; print(pandadock.__version__)"
```

### `ImportError: cannot import name 'Chem' from 'rdkit'`

**Cause**: RDKit not installed

**Solution**:
```bash
# Install RDKit
conda install -c conda-forge rdkit
# or
pip install rdkit
```

### GPU Installation - `ModuleNotFoundError: No module named 'cupy'`

**Cause**: CuPy not installed

**Solution**:
```bash
# Check CUDA version first
nvidia-smi  # Look for "CUDA Version: X.Y"

# Install matching CuPy
pip install cupy-cuda11x  # For CUDA 11.x
# or
pip install cupy-cuda12x  # For CUDA 12.x
```

### `CUDA Error: out of memory`

**Cause**: GPU memory exhausted

**Solution**:
```bash
# Option 1: Reduce batch size
pandadock dock ... --gpu-batch-size 500 --gpu-memory-limit 2.0

# Option 2: Use smaller algorithm
pandadock dock ... --algorithm enhanced_hierarchical_gpu

# Option 3: Use CPU instead
pandadock dock ... --algorithm enhanced_hierarchical_cpu

# Check GPU memory usage
nvidia-smi
```

---

## Runtime Errors

### `ValueError: Receptor file not found`

**Cause**: File path incorrect or file doesn't exist

**Solution**:
```bash
# Use absolute path
pandadock dock -r /full/path/to/protein.pdb -l ligand.sdf ...

# Or verify file exists
ls -lh protein.pdb

# Check file permissions
chmod 644 protein.pdb
```

### `RuntimeError: Failed to load ligand from SDF file`

**Cause**: Malformed SDF file or missing 3D coordinates

**Solution**:
```bash
# Use PandaDock's preparation tool
pandadock-prepare -i ligand.mol2 -o ligand_prepared.sdf

# Or manually add hydrogens and 3D coords using RDKit
python -c "
from rdkit import Chem
from rdkit.Chem import AllChem
mol = Chem.MolFromMolFile('ligand.mol2')
mol = Chem.AddHs(mol)
AllChem.EmbedMolecule(mol)
AllChem.UFFOptimizeMolecule(mol)
writer = Chem.SDWriter('ligand_prepared.sdf')
writer.write(mol)
writer.close()
"
```

### `ValueError: Invalid center coordinates`

**Cause**: Center coordinates not properly specified

**Solution**:
```bash
# Use space-separated coordinates
pandadock dock -r protein.pdb -l ligand.sdf \
               --center 10.0 20.0 30.0  # Correct

# NOT comma-separated
# --center 10.0,20.0,30.0  # Wrong!
```

### `KeyError: 'algorithm'` or Algorithm not found

**Cause**: Invalid algorithm name

**Solution**:
```bash
# List available algorithms
pandadock list-algorithms

# Use exact algorithm name
pandadock dock ... --algorithm enhanced_hierarchical_cpu

# Common typos to avoid:
# ❌ enhanced-hierarchical-cpu (use underscore, not dash)
# ❌ enhanced_hierarchical (missing _cpu suffix)
# ✅ enhanced_hierarchical_cpu (correct)
```

---

## GPU Issues

### GPU not detected (`pandadock list-algorithms` shows no GPU)

**Cause**: CUDA/CuPy not properly installed

**Solution**:
```bash
# Check CUDA installation
nvidia-smi
nvcc --version

# Check CuPy installation
python -c "import cupy; print(cupy.cuda.is_available())"

# If False, reinstall CuPy
pip uninstall cupy-cuda11x cupy-cuda12x
pip install cupy-cuda11x  # Match your CUDA version

# Verify GPU detection
pandadock list-algorithms  # Should show CUDA algorithms
```

### `CUDARuntimeError: cudaErrorNoDevice`

**Cause**: No GPU available or GPU not accessible

**Solution**:
```bash
# Check if GPU exists
nvidia-smi

# If GPU exists but not accessible, check:
# 1. CUDA drivers installed
# 2. Permissions (some systems require sudo)
# 3. GPU not in use by other process

# Use specific GPU
export CUDA_VISIBLE_DEVICES=0
pandadock dock ... --gpuid 0

# Or fall back to CPU
pandadock dock ... --algorithm enhanced_hierarchical_cpu
```

### GPU is slower than CPU

**Cause**: GPU overhead for small tasks, or suboptimal settings

**Solution**:
```bash
# GPU speedup is visible with larger batches (>100 ligands)
# For single ligand, use CPU

# For batch docking, increase batch size
pandadock dock ... --gpu-batch-size 2000

# GPU algorithms best for:
# - Virtual screening (many ligands)
# - Large proteins (>500 residues)
# - Repeated docking runs
```

---

## Docking Quality Issues

### High RMSD (>3Å) or poor poses

**Possible causes and solutions**:

**1. Wrong binding site**
```bash
# Verify binding site location
# Option 1: Use reference ligand
pandadock dock ... --reference-ligand crystal_ligand.sdf

# Option 2: Manually inspect and specify center
pymol protein.pdb  # Find binding site coordinates
pandadock dock ... --center X Y Z --box 20 20 20
```

**2. Algorithm not suitable**
```bash
# Try more exhaustive algorithm
pandadock dock ... --algorithm enhanced_hierarchical_cpu

# Or increase search effort
pandadock dock ... --exhaustiveness 32  # Default: 8
```

**3. Ligand preparation issues**
```bash
# Re-prepare ligand with proper 3D coords
pandadock-prepare -i ligand.mol2 -o ligand_prepared.sdf --add-hydrogens
```

**4. Protein preparation issues**
```bash
# Ensure protein has hydrogens
# Remove water molecules unless important
# Check for missing residues
```

### No poses generated or all poses rejected

**Cause**: Too strict filtering or docking failed

**Solution**:
```bash
# Increase number of attempts
pandadock dock ... --num-poses 50  # Default: 20

# Check if binding site is too small
pandadock dock ... --box 25 25 25  # Increase box size

# Try different algorithm
pandadock dock ... --algorithm monte_carlo_cpu

# Check logs for specific errors
pandadock dock ... --verbose
```

---

## Performance Issues

### Docking is very slow

**Diagnosis and solutions**:

**1. Wrong algorithm choice**
```bash
# Use fastest accurate algorithm
pandadock dock ... --algorithm enhanced_hierarchical_cpu  # 0.3s per complex

# Avoid slow algorithms for screening:
# ❌ monte_carlo_cpu (87s)
# ✅ enhanced_hierarchical_cpu (0.3s)
```

**2. Not using parallelization**
```bash
# Use multiple CPU cores
pandadock dock ... --cpuworkers 16

# Or use GNU parallel for many ligands
parallel -j 32 pandadock dock -r protein.pdb -l {} ::: ligands/*.sdf
```

**3. GPU not being utilized**
```bash
# Check if GPU algorithm is active
pandadock dock ... --algorithm enhanced_hierarchical_gpu --gpu

# Monitor GPU usage
nvidia-smi -l 1  # Update every second
```

**4. Too many poses requested**
```bash
# Reduce number of output poses
pandadock dock ... --num-poses 10  # Default: 20
```

### Out of memory (RAM) errors

**Cause**: Processing too many ligands simultaneously

**Solution**:
```bash
# Process in smaller batches
split -l 100 ligands.sdf ligands_chunk_

# Reduce memory usage
pandadock dock ... --num-poses 10  # Fewer poses in memory

# Close other applications
# Use server with more RAM
```

---

## Output Issues

### Output files not generated

**Cause**: Write permission issues or directory doesn't exist

**Solution**:
```bash
# Create output directory first
mkdir -p output_results/

# Check permissions
ls -ld output_results/
chmod 755 output_results/

# Use absolute path
pandadock dock ... -o /full/path/to/output_results/
```

### Cannot visualize PDB output

**Cause**: PDB format issues or missing software

**Solution**:
```bash
# Install PyMOL or VMD for visualization
conda install -c conda-forge pymol-open-source

# Open in PyMOL
pymol output_results/complex1.pdb

# Or use online viewer: https://www.rcsb.org/3d-view
```

### JSON output is empty or corrupted

**Cause**: Docking failed or incomplete run

**Solution**:
```bash
# Check if docking completed successfully
grep -i "error\|fail" output_results/summary.txt

# Re-run with verbose logging
pandadock dock ... --verbose > docking.log 2>&1

# Examine log for errors
cat docking.log
```

---

## Benchmarking Issues

### Benchmark script fails with `FileNotFoundError`

**Cause**: PDBbind dataset not downloaded

**Solution**:
```bash
# Prepare dataset first
cd benchmarking/
python prepare_pdbbind_core.py \
  --output pdbbind_benchmark \
  --max-complexes 150

# Then run benchmark
bash run_comprehensive_benchmark.sh
```

### Benchmark takes too long

**Cause**: Running all algorithms on large dataset

**Solution**:
```bash
# Test with small subset first
python run_pdbbind_benchmark.py \
  --pdbbind-dir pdbbind_benchmark \
  --algorithm enhanced_hierarchical_cpu \
  --max-complexes 10

# Run only fast algorithms
python run_pdbbind_benchmark.py \
  --algorithms enhanced_hierarchical_cpu genetic_algorithm_cpu

# Use parallel execution
bash run_comprehensive_benchmark.sh --cpuworkers 32
```

---

## Common Error Messages

### `AttributeError: 'NoneType' object has no attribute 'GetConformer'`

**Solution**: Ligand file is corrupted or empty. Re-prepare ligand.

### `RuntimeError: Pre-condition Violation`

**Solution**: RDKit internal error. Try different ligand format or re-prepare.

### `ValueError: Grid box extends beyond protein boundaries`

**Solution**: Reduce box size or center grid properly within protein.

### `ImportError: libcuda.so.1: cannot open shared object file`

**Solution**: CUDA not installed. Install NVIDIA drivers and CUDA toolkit.

### `PermissionError: [Errno 13] Permission denied`

**Solution**: Check file/directory permissions. Use `chmod` or run from different directory.

---

## Getting More Help

### Enable Verbose Logging
```bash
pandadock dock ... --verbose --log-level DEBUG
```

### Check Version Information
```bash
pandadock --version
python -c "import pandadock; print(pandadock.__version__)"
pip show pandadock
```

### System Information
```bash
# Python version
python --version

# GPU info (if using CUDA)
nvidia-smi

# CUDA version
nvcc --version

# CuPy info
python -c "import cupy; print(cupy.__version__); print(cupy.cuda.runtime.getDeviceCount())"

# RDKit version
python -c "from rdkit import rdBase; print(rdBase.rdkitVersion)"
```

### Report a Bug

If you've tried the solutions above and still have issues:

1. **Check existing issues**: [GitHub Issues](https://github.com/pritampanda15/PandaDock/issues)
2. **Create new issue** with:
   - PandaDock version
   - Python version
   - Operating system
   - Full error message
   - Minimal reproducible example
   - Steps you've already tried

3. **GitHub Discussions**: [Ask the community](https://github.com/pritampanda15/PandaDock/discussions)

4. **Email**: pritampanda@stanford.edu (for complex issues)

---

## Additional Resources

- **[FAQ](https://github.com/pritampanda15/PandaDock/wiki/FAQ)** - Common questions
- **[Read the Docs](https://pandadock.readthedocs.io/)** - Complete documentation
- **[Benchmarking Guide](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking)** - Performance analysis
- **[Examples](https://github.com/pritampanda15/PandaDock/tree/main/examples)** - Working examples
