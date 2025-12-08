# Performance Optimization Guide

Tips and strategies to maximize PandaDock performance for different use cases.

---

## Algorithm Selection

### Choose the Right Algorithm for Your Task

| Use Case | Recommended Algorithm | Runtime | Accuracy |
|----------|----------------------|---------|----------|
| **Single ligand, best accuracy** | `enhanced_hierarchical_cpu` | 0.3s | 0.014 Å |
| **Fast screening (CPU)** | `genetic_algorithm_cpu` | 4.8s | 2.246 Å |
| **Balanced accuracy/speed** | `hierarchical_cpu` | 17.9s | 2.278 Å |
| **GPU acceleration** | `enhanced_hierarchical_gpu` | 0.8s | 0.015 Å |
| **Large batch GPU** | `cuda_genetic_algorithm` | 35.2s | 0.014 Å |
| **Validation studies** | `crystal_guided_cpu` | 3.9s | 2.298 Å |

### Quick Decision Tree

```
Do you have a GPU?
├─ YES → Use enhanced_hierarchical_gpu (0.8s, 0.015Å)
│        For large batches (>100): cuda_genetic_algorithm
│
└─ NO → Need best accuracy?
        ├─ YES → enhanced_hierarchical_cpu (0.3s, 0.014Å)
        └─ NO → Fast screening?
                ├─ YES → genetic_algorithm_cpu (4.8s, 2.246Å)
                └─ NO → hierarchical_cpu (17.9s, 2.278Å)
```

---

## CPU Optimization

### 1. Parallel Processing for Multiple Ligands

**Method 1: Built-in parallelization**
```bash
# Use multiple CPU cores (recommended)
pandadock dock -r protein.pdb -l ligands.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --cpuworkers 32  # Use 32 cores
```

**Method 2: GNU Parallel (for many separate SDF files)**
```bash
# Install GNU parallel
sudo apt-get install parallel  # Ubuntu/Debian
brew install parallel           # macOS

# Run in parallel
ls ligands/*.sdf | parallel -j 32 \
  pandadock dock -r protein.pdb -l {} \
                 --algorithm enhanced_hierarchical_cpu \
                 -o results/{/.}/
```

**Method 3: Python multiprocessing**
```python
from multiprocessing import Pool
import subprocess

def dock_ligand(ligand_file):
    cmd = f"pandadock dock -r protein.pdb -l {ligand_file} \
           --algorithm enhanced_hierarchical_cpu -o results/"
    subprocess.run(cmd, shell=True)

ligand_files = glob.glob("ligands/*.sdf")
with Pool(32) as p:
    p.map(dock_ligand, ligand_files)
```

### 2. Algorithm-Specific Tuning

**enhanced_hierarchical_cpu (fastest accurate)**
```bash
# Already optimized - no tuning needed
pandadock dock ... --algorithm enhanced_hierarchical_cpu
# 0.3s per complex, 0.014Å RMSD
```

**genetic_algorithm_cpu (balance speed/accuracy)**
```bash
# Reduce generations for speed
pandadock dock ... --algorithm genetic_algorithm_cpu \
                   --generations 300  # Default: 500
# ~3s per complex vs 4.8s
```

**monte_carlo_cpu (reduce sampling)**
```bash
# Fewer iterations for speed
pandadock dock ... --algorithm monte_carlo_cpu \
                   --iterations 5000  # Default: 10000
# ~40s per complex vs 87s
```

### 3. Optimize I/O Operations

**Batch output writing**
```bash
# Write results less frequently
pandadock dock ... --save-interval 10  # Save every 10 ligands

# Disable intermediate files
pandadock dock ... --no-intermediate-output
```

**Use RAM disk for temporary files**
```bash
# Linux
mkdir /dev/shm/pandadock_tmp
export TMPDIR=/dev/shm/pandadock_tmp
pandadock dock ...

# macOS
diskutil erasevolume HFS+ 'RAMDisk' `hdiutil attach -nomount ram://2048000`
export TMPDIR=/Volumes/RAMDisk
```

---

## GPU Optimization

### 1. Batch Size Tuning

**Find optimal batch size for your GPU**
```bash
# Start with default
pandadock dock ... --algorithm enhanced_hierarchical_gpu --gpu-batch-size 1000

# Increase until out-of-memory error
pandadock dock ... --gpu-batch-size 2000
pandadock dock ... --gpu-batch-size 4000
pandadock dock ... --gpu-batch-size 8000

# Use largest that works (monitor with nvidia-smi)
```

**GPU memory guidelines**
| GPU Memory | Recommended Batch Size |
|------------|------------------------|
| 4 GB | 500-1000 |
| 8 GB | 1000-2000 |
| 16 GB | 2000-4000 |
| 24+ GB | 4000-8000 |

### 2. Multi-GPU Support

**Use specific GPU**
```bash
# Check available GPUs
nvidia-smi

# Use GPU 0
export CUDA_VISIBLE_DEVICES=0
pandadock dock ... --gpuid 0

# Use GPU 1
export CUDA_VISIBLE_DEVICES=1
pandadock dock ... --gpuid 1
```

**Distribute work across GPUs**
```bash
# Split ligands into chunks
split -n l/4 ligands.sdf ligands_chunk_

# Run on different GPUs in parallel
CUDA_VISIBLE_DEVICES=0 pandadock dock -r protein.pdb -l ligands_chunk_aa --gpuid 0 &
CUDA_VISIBLE_DEVICES=1 pandadock dock -r protein.pdb -l ligands_chunk_ab --gpuid 1 &
CUDA_VISIBLE_DEVICES=2 pandadock dock -r protein.pdb -l ligands_chunk_ac --gpuid 2 &
CUDA_VISIBLE_DEVICES=3 pandadock dock -r protein.pdb -l ligands_chunk_ad --gpuid 3 &
wait
```

### 3. Memory Management

**Limit GPU memory usage**
```bash
# Prevent OOM errors
pandadock dock ... --gpu-memory-limit 4.0  # Use max 4GB

# Clear cache between runs
python -c "import cupy; cupy.get_default_memory_pool().free_all_blocks()"
```

**Monitor GPU usage in real-time**
```bash
# Terminal 1: Run docking
pandadock dock ...

# Terminal 2: Monitor GPU
watch -n 1 nvidia-smi  # Update every second
```

---

## Virtual Screening Optimization

### For 10,000+ Ligands

**Strategy 1: Fast CPU screening → Accurate refinement**
```bash
# Step 1: Fast initial screen (genetic_algorithm_cpu: 4.8s/complex)
pandadock dock -r protein.pdb -l library_10000.sdf \
               --algorithm genetic_algorithm_cpu \
               --num-poses 5 \
               --cpuworkers 32 \
               -o screen_results/

# Step 2: Filter top 1000 by score
python filter_top_hits.py screen_results/ --top 1000

# Step 3: Accurate re-docking (enhanced_hierarchical_cpu: 0.3s/complex)
pandadock dock -r protein.pdb -l top_1000.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --num-poses 20 \
               -o refined_results/
```

**Strategy 2: GPU batch screening**
```bash
# Use GPU for entire library
pandadock dock -r protein.pdb -l library_10000.sdf \
               --algorithm enhanced_hierarchical_gpu \
               --gpu-batch-size 4000 \
               --cpuworkers 16 \
               -o gpu_results/

# Time estimate: 10,000 × 0.8s / 3600 = ~2.2 hours
```

**Strategy 3: Hybrid CPU/GPU pipeline**
```bash
# GPU for most ligands
pandadock dock -r protein.pdb -l library_9000.sdf \
               --algorithm enhanced_hierarchical_gpu --gpu &

# CPU for remaining (parallel)
pandadock dock -r protein.pdb -l library_1000.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --cpuworkers 32 &

wait
```

### Filtering and Prioritization

**Pre-filter library before docking**
```python
from rdkit import Chem
from rdkit.Chem import Descriptors, Lipinski

def filter_druglike(sdf_file):
    """Filter for Lipinski's Rule of Five"""
    supplier = Chem.SDMolSupplier(sdf_file)
    passed = []

    for mol in supplier:
        if mol is None: continue

        # Drug-like filters
        mw = Descriptors.MolWt(mol)
        logp = Descriptors.MolLogP(mol)
        hbd = Descriptors.NumHDonors(mol)
        hba = Descriptors.NumHAcceptors(mol)

        if (150 <= mw <= 500 and logp <= 5 and
            hbd <= 5 and hba <= 10):
            passed.append(mol)

    return passed

# Reduce 100,000 → 30,000 ligands
filtered = filter_druglike("huge_library.sdf")
# Then dock 30,000 (much faster!)
```

**Post-docking filtering**
```bash
# Extract top 1% by score
python -c "
import pandas as pd
df = pd.read_json('docking_results/docking_results.json')
top_1pct = df.nlargest(int(len(df)*0.01), 'binding_affinity')
top_1pct.to_csv('top_1pct.csv')
"
```

---

## Memory Optimization

### Reduce Memory Footprint

**1. Limit output poses**
```bash
# Save only top pose (vs default 20)
pandadock dock ... --num-poses 1

# Memory: ~100 MB vs ~2 GB for 1000 ligands
```

**2. Stream processing for huge libraries**
```python
# Process in chunks instead of loading all
import pandas as pd

chunk_size = 100
for chunk in pd.read_csv('ligands.csv', chunksize=chunk_size):
    # Dock this chunk
    chunk.to_csv('chunk.sdf')
    os.system('pandadock dock -r protein.pdb -l chunk.sdf')
    # Clear memory
    del chunk
```

**3. Disable unnecessary outputs**
```bash
# Minimal output mode
pandadock dock ... --output-format minimal \
                   --no-visualization \
                   --no-interaction-analysis
```

---

## Benchmarking Performance

### Measure Your System's Performance

```bash
# Create test dataset (10 complexes)
python benchmarking/prepare_pdbbind_core.py \
  --output test_benchmark --max-complexes 10

# Test each algorithm
for algo in enhanced_hierarchical_cpu genetic_algorithm_cpu hierarchical_cpu; do
  echo "Testing $algo..."
  time python benchmarking/run_pdbbind_benchmark.py \
    --algorithm $algo \
    --pdbbind-dir test_benchmark \
    --max-complexes 10
done

# Compare results
python benchmarking/analyze_results.py
```

### Performance Targets

**Excellent performance** (high-end workstation):
- CPU: 0.2-0.3s per complex (enhanced_hierarchical_cpu)
- GPU: 0.5-0.8s per complex (enhanced_hierarchical_gpu)
- 1000 ligands: 5-15 minutes (CPU parallel)

**Good performance** (standard server):
- CPU: 0.3-0.5s per complex
- GPU: 0.8-1.5s per complex
- 1000 ligands: 15-30 minutes

**Acceptable performance** (laptop):
- CPU: 0.5-1.0s per complex
- 1000 ligands: 30-60 minutes

---

## Case Studies

### Case 1: Single High-Accuracy Docking

**Task**: Dock 1 ligand with maximum accuracy
**Solution**:
```bash
pandadock dock -r protein.pdb -l ligand.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --num-poses 50 \
               --exhaustiveness 32

# Time: <1 second
# RMSD: ~0.014 Å
```

### Case 2: Virtual Screening (10,000 ligands)

**Task**: Screen library for hits
**Solution**:
```bash
# Use fast CPU algorithm with parallelization
pandadock dock -r protein.pdb -l library.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --cpuworkers 64 \
               --num-poses 5

# Time: 10,000 × 0.3s / 64 cores = ~47 seconds
# Cost-effective, highly accurate
```

### Case 3: Lead Optimization (100 variants)

**Task**: Rank binding affinity of 100 ligands
**Solution**:
```bash
# Step 1: Dock with enhanced algorithm
pandadock dock -r protein.pdb -l variants.sdf \
               --algorithm enhanced_hierarchical_cpu \
               --num-poses 20

# Step 2: MM-GBSA rescoring for better affinity ranking
python benchmarking/run_flex_mmgbsa_benchmark.py \
  --rigid-results results.csv --mmgbsa-only

# Time: ~5 minutes total
# Affinity correlation: R~0.5-0.6 with MM-GBSA
```

---

## Hardware Recommendations

### For Different Use Cases

**Academic Research** (mixed workload):
- CPU: AMD Ryzen 9 / Intel i9 (16+ cores)
- RAM: 64 GB
- GPU: NVIDIA RTX 3090 / 4090 (24 GB)
- Storage: 2 TB SSD
- **Cost**: ~$3-5K
- **Throughput**: 50K-100K ligands/day

**Industrial Drug Discovery** (high throughput):
- CPU: AMD Threadripper / Xeon (32+ cores)
- RAM: 128-256 GB
- GPU: NVIDIA A100 (40/80 GB) ×2-4
- Storage: 10 TB NVMe RAID
- **Cost**: ~$20-50K
- **Throughput**: 500K-1M ligands/day

**Cloud Computing** (on-demand):
- AWS: `g5.4xlarge` (16 vCPU, 1× A10G GPU)
- Cost: ~$1.20/hour
- Good for: Burst workloads, testing, benchmarking

**Budget Setup** (limited resources):
- CPU: AMD Ryzen 5 / Intel i5 (8+ cores)
- RAM: 16 GB
- GPU: Not required (CPU-only works great!)
- **Cost**: ~$500-1K
- **Performance**: Still excellent with enhanced_hierarchical_cpu

---

## Monitoring and Profiling

### Track Progress
```bash
# Monitor benchmark progress
python benchmarking/monitor_benchmark.py

# Track resource usage
htop  # CPU
nvidia-smi -l 1  # GPU

# Estimate completion time
pandadock dock ... --show-progress
```

### Profile bottlenecks
```bash
# Python profiling
python -m cProfile -o profile.stats \
  -m pandadock.docking_cli dock -r protein.pdb -l ligand.sdf

# Analyze
python -m pstats profile.stats
```

---

## Quick Reference

**Fastest for accuracy**: `enhanced_hierarchical_cpu` (0.3s, 0.014Å)
**Fastest for screening**: `genetic_algorithm_cpu` (4.8s, 2.2Å)
**Best GPU performance**: `enhanced_hierarchical_gpu` (0.8s, 0.015Å)
**Best parallelization**: `--cpuworkers 32` + GNU parallel
**Best for huge libraries**: Two-stage filtering + GPU batch

---

## Need More Help?

- **[FAQ](FAQ)** - Common questions
- **[Troubleshooting](Troubleshooting)** - Solve issues
- **[Benchmarking Guide](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking)** - Test performance
