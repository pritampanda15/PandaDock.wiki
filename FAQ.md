# Frequently Asked Questions (FAQ)

## General Questions

### What is PandaDock?
PandaDock is a high-accuracy molecular docking platform with GPU acceleration, achieving sub-angstrom precision (0.014 Å mean RMSD) on standard benchmarks. It combines 8 advanced algorithms with physics-based scoring functions for protein-ligand binding predictions.

### How does PandaDock compare to AutoDock Vina?
**Key Advantages**:
- **Better Accuracy**: 0.014 Å vs ~2.0 Å mean RMSD
- **GPU Acceleration**: 100-200x speedup with CUDA
- **More Algorithms**: 8 algorithms (5 CPU + 3 GPU) vs 1
- **Specialized Modes**: Metal coordination, flexible docking, ML-enhanced
- **Better Success Rate**: 99.3% poses within 2Å vs ~60-70% for Vina

[See Full Benchmark →](https://github.com/pritampanda15/PandaDock#benchmark-performance)

### Which algorithm should I use?
**Recommended by use case**:
- **General docking (best accuracy)**: `enhanced_hierarchical_cpu`
- **Fast screening**: `monte_carlo_cpu` or `genetic_algorithm_cpu`
- **GPU acceleration**: `enhanced_hierarchical_gpu` or `cuda_genetic_algorithm`
- **Metal-binding proteins**: `pandadock-metal`
- **Flexible receptors**: `pandadock-flex`

[Algorithm Selection Guide →](https://pandadock.readthedocs.io/en/latest/algorithms/selection_guide.html)

---

## Installation Questions

### Do I need a GPU?
**No, GPU is optional**. CPU algorithms work excellently:
- `enhanced_hierarchical_cpu`: 0.014 Å RMSD, 0.30s per complex
- `monte_carlo_cpu`: Fast screening, 86s per complex
- `hierarchical_cpu`: Balanced performance, 17.9s per complex

GPU provides speedup but isn't required for accuracy.

### What are the system requirements?
**Minimum (CPU only)**:
- Python 3.8+
- 8 GB RAM
- 2 GB disk space

**Recommended (GPU)**:
- NVIDIA GPU with CUDA 11.0+
- 16 GB RAM
- 8 GB GPU memory

### How do I install with GPU support?
```bash
pip install -e .
pip install cupy-cuda11x  # or cupy-cuda12x for CUDA 12

# Verify GPU
pandadock list-algorithms
```

[Detailed Installation →](https://pandadock.readthedocs.io/en/latest/getting_started/installation.html)

---

## Usage Questions

### How do I prepare my ligand?
**Option 1: Use PandaDock's preparation tool**
```bash
pandadock-prepare -i ligand.mol2 -o ligand_prepared.sdf
```

**Option 2: Manual preparation**
- Add hydrogens
- Generate 3D coordinates
- Energy minimize
- Save as SDF/MOL2/PDB

### What file formats are supported?
**Protein**: PDB
**Ligand**: SDF, MOL2, PDB (with CONECT records)
**Output**: PDB, JSON

### How do I specify the binding site?
**Option 1: Center + box size**
```bash
pandadock dock -r protein.pdb -l ligand.sdf \
               --center 10.0 20.0 30.0 \
               --box 20 20 20
```

**Option 2: Reference ligand**
```bash
pandadock dock -r protein.pdb -l ligand.sdf \
               --reference-ligand crystal_ligand.sdf
```

**Option 3: Auto-detect from existing ligand**
```bash
pandadock dock -r protein_with_ligand.pdb -l ligand.sdf --auto-box
```

### How long does docking take?
**Per complex (CPU)**:
- `enhanced_hierarchical_cpu`: 0.3 seconds
- `hierarchical_cpu`: 17.9 seconds
- `monte_carlo_cpu`: 86.9 seconds

**Per complex (GPU)**:
- `enhanced_hierarchical_gpu`: 0.82 seconds
- `cuda_genetic_algorithm`: 35.2 seconds

**For virtual screening (1000 ligands)**:
- CPU: ~5 minutes (enhanced_hierarchical_cpu)
- GPU: ~14 minutes (enhanced_hierarchical_gpu)

---

## Accuracy Questions

### How accurate is PandaDock?
**Benchmarked on PDBbind v2020 (150 complexes)**:
- **Mean RMSD**: 0.014 Å
- **Success rate**: 100% (enhanced algorithms)
- **Poses within 2Å**: 99.3%

This is **sub-angstrom accuracy**, significantly better than traditional docking tools.

### What does "RMSD < 2Å" mean?
RMSD (Root Mean Square Deviation) measures how close the predicted pose is to the crystal structure:
- **< 1.0 Å**: Excellent (sub-angstrom)
- **< 2.0 Å**: Good (gold standard for docking)
- **< 3.0 Å**: Acceptable
- **> 3.0 Å**: Poor (incorrect binding mode)

PandaDock achieves 0.014 Å mean RMSD - **sub-angstrom accuracy**.

### Can PandaDock predict binding affinity?
**Current performance** (geometry-based scoring):
- Pearson R: ~0.27 (weak correlation)
- Typical for docking scores

**For better affinity prediction**:
```bash
# MM-GBSA rescoring (R~0.5-0.6)
pandadock dock ... --rescoring mmgbsa

# Or use our analysis tools
python benchmarking/compare_affinity_methods.py
```

See [Binding Affinity Guide →](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking)

---

## Advanced Questions

### Can I dock to metalloproteins?
**Yes!** PandaDock has specialized metal coordination support:
```bash
pandadock-metal -r metalloprotein.pdb -l ligand.sdf \
                --metal-type ZN --metal-residue "A:201"
```

Supports: Zn²⁺, Fe²⁺/³⁺, Mg²⁺, Ca²⁺, Mn²⁺, Cu²⁺, Ni²⁺, Co²⁺

[Metal Docking Guide →](https://pandadock.readthedocs.io/en/latest/cli/pandadock_metal.html)

### Can I use flexible docking?
**Yes!** For induced-fit docking:
```bash
pandadock-flex -r protein.pdb -l ligand.sdf \
               --center 10 20 30 --radius 12.0 \
               --refine-distance 6.0
```

[Flexible Docking Guide →](https://pandadock.readthedocs.io/en/latest/cli/pandadock_flex.html)

### Can I run multiple ligands in parallel?
**Yes!**
```bash
# CPU parallelization
pandadock dock -r protein.pdb -l ligands.sdf \
               --cpuworkers 16

# Or run separate processes
for lig in ligands/*.sdf; do
  pandadock dock -r protein.pdb -l $lig &
done
wait
```

### How do I reproduce the benchmark results?
```bash
# Complete reproducibility guide
cd benchmarking/
python prepare_pdbbind_core.py --output pdbbind_benchmark --max-complexes 150
bash run_comprehensive_benchmark.sh
python analyze_binding_affinity_correlation.py
```

[Benchmarking Guide →](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking)

---

## Performance Questions

### Why is my GPU docking slower than expected?
**Common causes**:
1. **Small batch size**: Increase with `--gpu-batch-size 2000`
2. **Memory limitation**: Check with `nvidia-smi`
3. **Wrong CUDA version**: Reinstall matching CuPy
4. **CPU overhead**: GPU speedup visible with many ligands (>100)

### How can I speed up large virtual screening?
**Best practices**:
1. Use `enhanced_hierarchical_cpu` (fastest accurate algorithm)
2. Run in parallel: `--cpuworkers 32`
3. Use GPU: `cuda_genetic_algorithm` for batches
4. Reduce poses: `--num-poses 10` (default 20)
5. Filter ligands first (drug-like properties)

### What's the difference between CPU and GPU algorithms?
**CPU Algorithms**:
- ✅ Work everywhere
- ✅ Better for single/few ligands
- ✅ Lower memory usage
- ⏱️ 0.3-87 seconds per complex

**GPU Algorithms**:
- ✅ 50-200x speedup for large batches
- ✅ Better for screening (>100 ligands)
- ❌ Require CUDA GPU
- ⏱️ 0.8-35 seconds per complex

---

## Citation Questions

### How do I cite PandaDock?
```bibtex
@software{pandadock2025,
  title={PandaDock: High-Accuracy Molecular Docking with GPU Acceleration},
  author={Panda, Pritam Kumar},
  year={2025},
  url={https://github.com/pritampanda15/PandaDock}
}
```

### Is PandaDock published?
**Status**: Manuscript in preparation for submission to *Journal of Chemical Information and Modeling*.

**Available Now**:
- GitHub repository
- Comprehensive benchmarking results
- Full source code (MIT License)

---

## Troubleshooting

For common errors and solutions, see **[[Troubleshooting]]** page.

---

## Still Have Questions?

- **Issues**: [GitHub Issues](https://github.com/pritampanda15/PandaDock/issues)
- **Discussions**: [GitHub Discussions](https://github.com/pritampanda15/PandaDock/discussions)
- **Email**: pritampanda@stanford.edu
