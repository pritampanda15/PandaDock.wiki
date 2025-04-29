#### 1. Genetic Algorithm (GeneticAlgorithm)

An evolutionary algorithm that optimizes ligand poses through selection, crossover, and mutation operations.

**Implementation Details:**
- Population-based evolutionary optimization
- Tournament selection for parent selection
- Structure-based crossover for pose combination
- Random translation and rotation mutations
- Optional local optimization for refinement

**Key Parameters:**
- `--algorithm genetic`: Select genetic algorithm
- `--iterations`: Maximum number of generations
- `--population-size`: Number of poses per generation
- `--mutation-rate`: Probability of mutation (internal parameter)

**Best For:** General purpose docking with good balance of exploration and refinement

#### 2. Random Search (RandomSearch)

A simple but effective algorithm that samples the binding site through random placements.

**Implementation Details:**
- Uniform random sampling within binding sphere
- Random rotational sampling
- No memory of previous evaluations
- Simple implementation with minimal complexity

**Key Parameters:**
- `--algorithm random`: Select random search
- `--iterations`: Number of random poses to evaluate

**Best For:** Initial exploration, baseline comparisons, or simple binding sites

#### 3. Monte Carlo Sampling (MonteCarloSampling)

Implements Metropolis Monte Carlo with optional simulated annealing for enhanced sampling.

**Implementation Details:**
- Iterative proposal and acceptance based on energy
- Metropolis criterion for move acceptance
- Simulated annealing with temperature cooling
- Smaller, more focused moves compared to genetic algorithm

**Key Parameters:**
- `--monte-carlo`: Use Monte Carlo sampling
- `--mc-steps`: Number of Monte Carlo steps
- `--temperature`: Simulation temperature in Kelvin
- `--cooling-factor`: Temperature reduction factor (internal parameter)

**Best For:** Refining poses, navigating complex energy landscapes, induced-fit docking

### Parallel Implementations

#### 4. Parallel Genetic Algorithm (ParallelGeneticAlgorithm)

Multi-core CPU version of the genetic algorithm for improved performance.

**Implementation Details:**
- Parallelizes pose evaluation across CPU cores
- Implements μ + λ selection strategy
- Uses process pools for worker management
- Optimized communication patterns for efficiency

**Key Parameters:**
- `--algorithm genetic`: Select genetic algorithm
- `--cpu-workers`: Number of CPU cores to use
- `--cpu-affinity`: Enable CPU affinity optimization

**Best For:** Large-scale docking campaigns on multi-core systems

#### 5. Parallel Random Search (ParallelRandomSearch)

A multi-core implementation of the random search algorithm.

**Implementation Details:**
- Distributes random evaluations across CPU cores
- Uses batched evaluations to minimize overhead
- Maintains result quality identical to serial version
- Nearly linear scaling with CPU cores

**Key Parameters:**
- `--algorithm random`: Select random search
- `--cpu-workers`: Number of CPU cores to use
- `--cpu-affinity`: Enable CPU affinity optimization

**Best For:** High-throughput initial screening on multi-core systems

### Scoring Functions

#### 6. Composite Scoring Function (CompositeScoringFunction)

A basic scoring function combining van der Waals, hydrogen bonding, and clash penalties.

**Implementation Details:**
- Simple Lennard-Jones potential for van der Waals
- Distance and angle-based hydrogen bond detection
- Penalty function for steric clashes
- Efficient implementation for quick screening

**Key Parameters:**
- Default scoring (no flag needed)
- `--fast-mode`: Uses simplified version for maximum speed

**Best For:** Initial screening, fast evaluations

#### 7. Enhanced Scoring Function (EnhancedScoringFunction)

An extended scoring function with additional energy terms for higher accuracy.

**Implementation Details:**
- Adds electrostatics with distance-dependent dielectric
- Includes desolvation based on atomic solvation parameters
- Models hydrophobic interactions between non-polar atoms
- Accounts for ligand conformational entropy

**Key Parameters:**
- `--enhanced-scoring`: Enable enhanced scoring

**Best For:** More accurate pose evaluation with reasonable speed

#### 8. GPU-Accelerated Scoring (GPUAcceleratedScoringFunction)

Hardware-accelerated implementation of the enhanced scoring function.

**Implementation Details:**
- Executes compute-intensive calculations on GPU
- Supports both PyTorch and CuPy as backends
- Performs batched calculations for all atom pairs
- Achieves orders of magnitude speedup on compatible hardware

**Key Parameters:**
- `--use-gpu`: Enable GPU acceleration
- `--gpu-id`: Select specific GPU device
- `--gpu-precision`: Set numerical precision

**Best For:** Large systems or high-throughput virtual screening

#### 9. Physics-Based Scoring (PhysicsBasedScoring)

A comprehensive scoring function based on molecular mechanics with implicit solvation.

**Implementation Details:**
- Full molecular mechanics force field calculations
- Poisson-Boltzmann inspired electrostatics model
- Generalized Born implicit solvation model
- Accounts for entropy, hydrogen bonding, and desolvation

**Key Parameters:**
- `--physics-based`: Enable physics-based scoring
- `--mmff-minimization`: Add MMFF94 minimization

**Best For:** Highest accuracy needs, binding free energy estimation

### Specialized Components

#### 10. Hybrid Docking Manager (HybridDockingManager)

A system that distributes workload between CPU and GPU resources for optimal performance.

**Implementation Details:**
- Detects available hardware capabilities
- Benchmarks devices to determine optimal distribution
- Manages GPU memory and multiple search processes
- Seamlessly integrates CPU and GPU algorithms

**Key Parameters:**
- `--use-gpu`: Enable GPU usage
- `--cpu-workers`: Set number of CPU workers
- `--workload-balance`: Control CPU/GPU workload ratio
- `--auto-tune`: Enable automatic hardware tuning

**Best For:** Maximizing performance on heterogeneous computing systems

#### 11. Flexible Residue Modeling (FlexibleResidue)

Implements protein flexibility by allowing selected residues to adapt during docking.

**Implementation Details:**
- Rotatable bond detection in amino acid side chains
- Proper rotation propagation through connected atoms
- Integration with search algorithms for simultaneous optimization
- Support for both manual and automatic flexible residue selection

**Key Parameters:**
- `--flex-residues`: Manually specify flexible residue IDs
- `--auto-flex`: Automatically detect flexible residues
- `--max-flex-residues`: Control number of flexible residues
- `--max-flex-bonds`: Limit rotatable bonds per residue

**Best For:** Induced-fit docking, accounting for protein adaptability

#### 12. MMFF Minimization (MMFFMinimization)

Provides force field-based energy minimization of ligands and complexes.

**Implementation Details:**
- Uses MMFF94 force field via RDKit
- Supports isolated ligand minimization
- Implements constrained minimization in protein environment
- Falls back to UFF force field if needed

**Key Parameters:**
- `--mmff-minimization`: Enable MMFF minimization
- Works with `--local-opt` for pose refinement

**Best For:** Final pose refinement, strain reduction

#### 13. Generalized Born Solvation (GeneralizedBornSolvation)

Implements an implicit solvent model to account for solvation effects.

**Implementation Details:**
- Calculates effective Born radii for atoms
- Computes polar (electrostatic) solvation energy
- Accounts for non-polar (cavity formation) contributions
- Estimates protein-ligand desolvation effects

**Key Parameters:**
- Used internally by physics-based scoring
- No direct command-line parameters

**Best For:** Accurately modeling solvent effects without explicit water

#### 14. Improved Electrostatics (ImprovedElectrostatics)

Enhanced electrostatics model accounting for screening and dielectric effects.

**Implementation Details:**
- Poisson-Boltzmann-inspired calculation
- Accounts for ionic strength through Debye-Hückel screening
- Models burial-dependent dielectric effects
- Distance-dependent dielectric implementation

**Key Parameters:**
- Used internally by physics-based scoring
- No direct command-line parameters

**Best For:** More accurate electrostatics calculations

## Version 1.0 Latest Improvements

### New Core Features

1. **Reference-Guided Docking**
   - `--reference` flag to guide docking based on known ligand poses
   - `--exact-alignment` option for direct superimposition with reference structures
   - `--no-local-optimization` to preserve exact alignment without refinement

2. **Flexible Residue Handling**
   - `--flex-residues` option for manual selection of flexible protein side chains
   - `--auto-flex` for automatic detection of flexible residues in binding sites
   - `--max-flex-residues` to control number of automatically detected flexible residues
   - `--max-flex-bonds` to limit rotatable bonds per residue

3. **Enhanced Search Algorithms**
   - Improved rigid docking with multi-stage optimization
   - Aggressive atom-by-atom refinement for better clash resolution
   - Advanced clash detection and energy minimization

4. **Hardware Acceleration**
   - GPU acceleration with `--use-gpu` flag
   - Hybrid CPU/GPU workload balancing
   - Automatic hardware tuning with `--auto-tune`

### Refinement Techniques

1. **Clash Resolution Methods**
   - Gentle clash relief to maintain structural integrity
   - Atom-by-atom adjustment for problematic interactions
   - Systematic directional shifts to escape local minima

2. **Local Optimization Improvements**
   - Multi-stage optimization with decreasing step sizes
   - Enhanced rotational sampling with diagonal axes
   - Retreat-and-approach strategy for complex binding sites
