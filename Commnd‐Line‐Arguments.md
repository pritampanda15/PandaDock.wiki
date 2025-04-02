# PandaDock Command Line Examples

## Basic Docking Commands

### Genetic Algorithm

```bash
# Standard genetic algorithm docking
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --population-size 100 --enhanced-scoring --reference ref_ligand.mol

# Genetic algorithm with flexible residues
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --flex-residues A_42 A_57 B_133 --max-flex-bonds 3 --enhanced-scoring --reference ref_ligand.mol

# High-accuracy genetic algorithm with physics-based scoring
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 300 --population-size 150 --physics-based --local-opt --reference ref_ligand.mol
```

### Random Search

```bash
# Quick random search for initial screening
python -m pandadock -p protein.pdb -l ligand.mol -a random --iterations 5000 --fast-mode --reference ref_ligand.mol

# Extensive random search with enhanced scoring
python -m pandadock -p protein.pdb -l ligand.mol -a random --iterations 10000 --enhanced-scoring --reference ref_ligand.mol

# Random search with binding site specification
python -m pandadock -p protein.pdb -l ligand.mol -a random --iterations 8000 --site 23.5 14.2 35.7 --radius 12.0 --reference ref_ligand.mol
```

### Monte Carlo Sampling

```bash
# Standard Monte Carlo simulation
python -m pandadock -p protein.pdb -l ligand.mol --monte-carlo --mc-steps 2000 --temperature 300 --enhanced-scoring --reference ref_ligand.mol

# Monte Carlo with simulated annealing
python -m pandadock -p protein.pdb -l ligand.mol --monte-carlo --mc-steps 3000 --temperature 500 --enhanced-scoring --reference ref_ligand.mol

# High-accuracy Monte Carlo with physics-based scoring
python -m pandadock -p protein.pdb -l ligand.mol --monte-carlo --mc-steps 5000 --temperature 300 --physics-based --reference ref_ligand.mol
```

## Hardware-Accelerated Docking

### GPU-Accelerated Genetic Algorithm

```bash
# Using GPU acceleration with genetic algorithm
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --use-gpu --iterations 200 --population-size 100 --enhanced-scoring --reference ref_ligand.mol

# GPU acceleration with specific device selection
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --use-gpu --gpu-id 1 --iterations 300 --enhanced-scoring --reference ref_ligand.mol

# GPU acceleration with physics-based scoring
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --use-gpu --physics-based --iterations 150 --population-size 80 --reference ref_ligand.mol
```

### Parallel CPU Docking

```bash
# Parallel CPU docking with specific worker count
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --cpu-workers 8 --iterations 200 --enhanced-scoring --reference ref_ligand.mol

# CPU affinity optimization for better performance
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --cpu-workers 16 --cpu-affinity --iterations 250 --enhanced-scoring --reference ref_ligand.mol
```

### Hybrid CPU/GPU Docking

```bash
# Automatic workload balancing between CPU and GPU
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --use-gpu --cpu-workers 8 --auto-tune --iterations 200 --enhanced-scoring --reference ref_ligand.mol

# Manual workload balancing
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --use-gpu --cpu-workers 12 --workload-balance 0.7 --iterations 200 --enhanced-scoring --reference ref_ligand.mol
```

## Specialized Docking Approaches

### Tethered Docking

```bash
# Tethered docking with reference structure
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --tethered-docking --reference ref_ligand.mol --tether-weight 0.5 --iterations 200

# Tethered docking with exact alignment
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --tethered-docking --reference ref_ligand.mol --exact-alignment --iterations 100
```

### Flexible Residue Docking

```bash
# Manual specification of flexible residues
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --flex-residues A_42 A_57 --max-flex-bonds 3 --iterations 300 --enhanced-scoring --reference ref_ligand.mol

# Automatic detection of flexible residues
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --auto-flex --max-flex-residues 5 --iterations 250 --enhanced-scoring --reference ref_ligand.mol
```

### Ensemble Docking

```bash
# Ensemble docking with multiple runs
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --exhaustiveness 10 --iterations 100 --enhanced-scoring --reference ref_ligand.mol

# Ensemble docking with result clustering
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --exhaustiveness 8 --iterations 120 --cluster-poses --rmsd-cutoff 2.0 --enhanced-scoring --reference ref_ligand.mol
```

## Advanced Algorithm Commands

### Advanced Search Algorithms

```bash
# Gradient-based search
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search gradient --gradient-step 0.01 --convergence-threshold 0.001 --reference ref_ligand.mol

# Replica exchange Monte Carlo
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search replica-exchange --n-replicas 4 --replica-temperatures 300 400 500 600 --exchange-steps 100 --reference ref_ligand.mol

# ML-guided search
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search ml-guided --surrogate-model gp --exploitation-factor 0.7 --reference ref_ligand.mol

# Fragment-based docking
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search fragment-based --fragment-min-size 5 --growth-steps 3 --enhanced-scoring --reference ref_ligand.mol

# Hybrid optimization
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search hybrid --ga-iterations 100 --lbfgs-iterations 50 --top-n-for-local 5 --reference ref_ligand.mol
```

## Analysis and Reporting Commands

### Pose Analysis

```bash
# Clustering docking poses
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --cluster-poses --clustering-method hierarchical --rmsd-cutoff 2.0 --reference ref_ligand.mol

# Interaction analysis
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --analyze-interactions --interaction-types hbond hydrophobic ionic --reference ref_ligand.mol

# Binding mode classification
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --classify-modes --discover-modes --n-modes 3 --reference ref_ligand.mol
```

### Energy Analysis

```bash
# Energy decomposition analysis
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --energy-decomposition --detailed-energy --reference ref_ligand.mol

# Per-residue energy analysis
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --per-residue-energy --reference ref_ligand.mol

# Comprehensive analysis report
python -m pandadock -p protein.pdb -l ligand.mol -a genetic --iterations 200 --generate-analysis-report --analysis-report-format html --analysis-report-sections summary clusters interactions energetics --reference ref_ligand.mol
```

## Real-World Application Examples

### Virtual Screening

```bash
# Fast screening with CPU parallelization
python -m pandadock -p target_protein.pdb -l library_compound.mol -a random --iterations 3000 --cpu-workers 16 --fast-mode --output vs_results

# Medium-accuracy screening with GPU acceleration
python -m pandadock -p target_protein.pdb -l library_compound.mol -a genetic --iterations 100 --population-size 50 --use-gpu --enhanced-scoring --output vs_results

# High-throughput hybrid screening
python -m pandadock -p target_protein.pdb -l library_compound.mol -a genetic --iterations 80 --population-size 40 --use-gpu --cpu-workers 12 --auto-tune --enhanced-scoring --output vs_results
```

### Lead Optimization

```bash
# Accurate pose prediction with reference compound
python -m pandadock -p target_protein.pdb -l derivative_compound.mol -a genetic --iterations 300 --population-size 120 --physics-based --local-opt --reference parent_compound.mol --output lead_opt_results

# SAR analysis with interaction fingerprinting
python -m pandadock -p target_protein.pdb -l derivative_compound.mol -a genetic --iterations 250 --population-size 100 --analyze-interactions --reference parent_compound.mol --output lead_opt_results --generate-analysis-report
```

### Binding Mode Analysis

```bash
# Detailed binding mode analysis
python -m pandadock -p target_protein.pdb -l ligand.mol -a genetic --iterations 300 --population-size 120 --physics-based --flex-residues A_42 A_57 --analyze-interactions --energy-decomposition --per-residue-energy --reference known_ligand.mol --output binding_analysis

# Multiple binding mode discovery
python -m pandadock -p target_protein.pdb -l ligand.mol -a genetic --iterations 250 --population-size 100 --exhaustiveness 10 --cluster-poses --discover-modes --n-modes 5 --reference known_ligand.mol --output binding_analysis
```
### More commands
```bash
# Cluster poses by RMSD
python -m pandadock -p protein.pdb -l ligand.mol --cluster-poses --rmsd-cutoff 2.5

# Analyze protein-ligand interactions
python -m pandadock -p protein.pdb -l ligand.mol --analyze-interactions

# Perform binding mode classification
python -m pandadock -p protein.pdb -l ligand.mol --classify-modes --discover-modes --n-modes 3

# Energy decomposition analysis
python -m pandadock -p protein.pdb -l ligand.mol --energy-decomposition --per-residue-energy

# Generate comprehensive analysis report
python -m pandadock -p protein.pdb -l ligand.mol --generate-analysis-report --analysis-report-format html

# Basic docking with genetic algorithm
python -m pandadock -p protein.pdb -l ligand.mol

# Specify output directory
python -m pandadock -p protein.pdb -l ligand.mol -o my_results

# Specify binding site coordinates and radius
python -m pandadock -p protein.pdb -l ligand.mol -s 10.5 15.2 20.0 -r 12.0

# Auto-detect binding pockets
python -m pandadock -p protein.pdb -l ligand.mol --detect-pockets

# Run in fast mode with fewer iterations
python -m pandadock -p protein.pdb -l ligand.mol --fast-mode -i 200

# Hybrid search (genetic algorithm + gradient-based optimization)
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search hybrid

# Gradient-based search with custom parameters
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search gradient --gradient-step 0.05 --convergence-threshold 0.005

# Replica exchange Monte Carlo
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search replica-exchange --n-replicas 6 --replica-temperatures 300 400 500 600 700 800

# Machine learning guided search
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search ml-guided --surrogate-model rf --exploitation-factor 0.7

# Fragment-based docking
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search fragment-based --fragment-min-size 4 --growth-steps 4

# Cluster poses by RMSD
python -m pandadock -p protein.pdb -l ligand.mol --cluster-poses --rmsd-cutoff 2.5

# Analyze protein-ligand interactions
python -m pandadock -p protein.pdb -l ligand.mol --analyze-interactions

# Perform binding mode classification
python -m pandadock -p protein.pdb -l ligand.mol --classify-modes --discover-modes --n-modes 3

# Energy decomposition analysis
python -m pandadock -p protein.pdb -l ligand.mol --energy-decomposition --per-residue-energy

# Generate comprehensive analysis report
python -m pandadock -p protein.pdb -l ligand.mol --generate-analysis-report --analysis-report-format html

# Enhanced docking with clustering and reporting
python -m pandadock -p protein.pdb -l ligand.mol --enhanced --cluster-poses --generate-analysis-report

# Advanced search with hardware acceleration
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search hybrid --use-gpu --ga-iterations 100 --lbfgs-iterations 50

# Reference-guided docking with energy analysis
python -m pandadock -p protein.pdb -l ligand.mol --reference reference.mol --energy-decomposition

# Flexible residue docking with interaction analysis
python -m pandadock -p protein.pdb -l ligand.mol --flex-residues A_42 A_86 B_23 --analyze-interactions

# Comprehensive advanced analysis workflow
python -m pandadock -p protein.pdb -l ligand.mol --advanced-search hybrid --enhanced-scoring --cluster-poses --energy-decomposition --analyze-interactions --generate-analysis-report

# Use physics-based scoring function
python -m pandadock -p protein.pdb -l ligand.mol --physics-based

# MMFF minimization
python -m pandadock -p protein.pdb -l ligand.mol --mmff-minimization

# Monte Carlo simulation
python -m pandadock -p protein.pdb -l ligand.mol --monte-carlo --mc-steps 2000 --temperature 310.0

```
