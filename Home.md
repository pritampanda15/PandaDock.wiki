Welcome to the PandaDock wiki!

# PandaDock: Python Molecular Docking Tool

PandaDock is a comprehensive molecular docking platform that implements multiple algorithms for protein-ligand docking with hardware acceleration support. Below is detailed documentation for each of the implemented algorithms and components.

## Core Docking Algorithms

### 1. Genetic Algorithm (GeneticAlgorithm)

The genetic algorithm in PandaDock applies evolutionary principles to optimize ligand poses in a protein binding site.

**Implementation Details:**
- **Population Initialization**: Randomly positions ligands within the defined binding site using a spherical distribution.
- **Selection**: Uses tournament selection to choose parent poses based on their fitness scores.
- **Crossover**: Combines features from two parent poses through coordinate mixing and rotation interpolation.
- **Mutation**: Applies random translations and rotations to ligand poses with a configurable mutation rate.
- **Local Optimization**: Periodically applies gradient-based local optimization to the best poses.

**Key Parameters:**
- `max_iterations`: Maximum number of generations
- `population_size`: Number of poses in each generation
- `mutation_rate`: Probability of mutation for each offspring
- `crossover_rate`: Probability of crossover between parents

**Performance Characteristics:**
- Provides a good balance between exploration and exploitation of the binding site
- Effectively handles the high-dimensional search space of ligand positioning
- Particularly effective for finding diverse binding modes

### 2. Random Search (RandomSearch)

A simple but effective algorithm that samples the binding site through random ligand placements.

**Implementation Details:**
- Samples random positions within a sphere centered at the binding site
- Applies random rotations to each sampled position
- Evaluates each pose with the scoring function
- Returns the best poses found during sampling

**Key Parameters:**
- `max_iterations`: Maximum number of random poses to evaluate

**Performance Characteristics:**
- Simple implementation with minimal complexity
- Provides a good baseline for comparison with more sophisticated methods
- Can be surprisingly effective for simple binding sites or when many evaluations are possible

### 3. Monte Carlo Sampling (MonteCarloSampling)

Implements the Metropolis Monte Carlo algorithm with optional simulated annealing for enhanced sampling.

**Implementation Details:**
- Starts from an initial ligand pose
- Iteratively proposes small random movements (translations and rotations)
- Accepts or rejects moves based on the Metropolis criterion:
  - Always accepts moves that improve the score
  - Accepts unfavorable moves with probability exp(-ΔE/kT)
- Optionally implements simulated annealing by gradually reducing temperature

**Key Parameters:**
- `temperature`: Simulation temperature that controls acceptance probability
- `n_steps`: Number of Monte Carlo steps
- `max_translation`: Maximum translation step size
- `max_rotation`: Maximum rotation step size
- `cooling_factor`: Temperature reduction factor for simulated annealing

**Performance Characteristics:**
- Better at navigating complex energy landscapes compared to random search
- Simulated annealing helps escape local minima
- More efficient than genetic algorithms for fine-tuning poses
- Particularly effective for flexible ligands

## Parallel Implementations

### 4. Parallel Genetic Algorithm (ParallelGeneticAlgorithm)

An enhanced version of the genetic algorithm that leverages multi-core CPUs for improved performance.

**Implementation Details:**
- Extends the base GeneticAlgorithm with parallel evaluation of poses
- Divides the population into batches for parallel processing
- Uses a process pool to distribute evaluations across CPU cores
- Implements μ + λ selection strategy to combine parent and offspring populations

**Key Parameters:**
- All parameters from GeneticAlgorithm plus:
- `n_processes`: Number of CPU cores to use
- `batch_size`: Number of poses to evaluate in each parallel batch
- `tournament_size`: Number of individuals in each tournament selection

**Performance Characteristics:**
- Significant speedup on multi-core systems
- Linear scaling with the number of CPU cores for evaluation-bound problems
- Particularly beneficial for computationally expensive scoring functions

### 5. Parallel Random Search (ParallelRandomSearch)

A parallelized version of the random search algorithm for improved efficiency.

**Implementation Details:**
- Distributes random pose generation and evaluation across multiple CPU cores
- Batches evaluations to minimize communication overhead
- Combines results from all workers for final sorting and selection

**Key Parameters:**
- `max_iterations`: Maximum number of poses to evaluate
- `n_processes`: Number of CPU cores to use
- `batch_size`: Number of poses to evaluate in each parallel batch

**Performance Characteristics:**
- Nearly linear speedup with the number of CPU cores
- Minimal communication overhead compared to more complex algorithms
- Simple implementation that benefits greatly from parallelization

## Scoring Functions

### 6. Composite Scoring Function (CompositeScoringFunction)

A modular scoring function that combines multiple energy terms to evaluate protein-ligand interactions.

**Implementation Details:**
- Combines van der Waals, hydrogen bonding, and clash penalties
- Uses simple Lennard-Jones-like potentials for van der Waals interactions
- Detects hydrogen bonds based on atom types and distances
- Penalizes steric clashes between protein and ligand atoms

**Energy Terms:**
- Van der Waals: Attractive and repulsive forces between atoms
- Hydrogen bonds: Directional interactions between donors and acceptors
- Steric clashes: Penalties for overlapping atoms

**Performance Characteristics:**
- Computationally efficient with reasonable accuracy
- Suitable for initial screening of large numbers of poses
- Good base for more sophisticated scoring functions

### 7. Enhanced Scoring Function (EnhancedScoringFunction)

An extended scoring function with additional energy terms for more accurate pose evaluation.

**Implementation Details:**
- Builds upon CompositeScoringFunction with additional physics-based terms
- Incorporates electrostatics with a distance-dependent dielectric
- Models desolvation effects using atomic solvation parameters
- Captures hydrophobic interactions between non-polar atoms
- Accounts for configurational entropy of the ligand

**Energy Terms:**
- All terms from CompositeScoringFunction plus:
- Electrostatics: Coulombic interactions with distance-dependent dielectric
- Desolvation: Energy cost of displacing water molecules
- Hydrophobic effect: Favorable interactions between non-polar atoms
- Entropy: Penalty for ligand conformational freedom loss

**Performance Characteristics:**
- More accurate than the basic composite scoring function
- Better discrimination between near-native and incorrect poses
- Computationally more expensive but still practical for standard docking

### 8. GPU-Accelerated Scoring Function (GPUAcceleratedScoringFunction)

A hardware-accelerated version of the enhanced scoring function that utilizes GPU computing power.

**Implementation Details:**
- Reimplements computation-intensive calculations for GPU execution
- Supports both PyTorch and CuPy as backend frameworks
- Performs batched calculations for all atom pairs simultaneously
- Automatically falls back to CPU if GPU is unavailable

**Optimized Energy Terms:**
- Van der Waals: Batched Lennard-Jones potential calculation
- Electrostatics: Batched Coulomb interaction calculation
- Desolvation: Batched solvation term calculation
- Hydrophobic interactions: Batched contact scoring

**Performance Characteristics:**
- Orders of magnitude faster than CPU implementation for large systems
- Enables more extensive sampling with complex scoring functions
- Particularly beneficial for systems with many atoms
- Automatically adapts to available hardware

### 9. Physics-Based Scoring Function (PhysicsBasedScoring)

A comprehensive scoring function based on molecular mechanics principles for highest accuracy.

**Implementation Details:**
- Combines molecular mechanics energy terms with implicit solvation
- Uses improved electrostatics with Poisson-Boltzmann-inspired model
- Incorporates Generalized Born solvation model for water effects
- Models hydrogen bonds with geometric and energetic criteria
- Accounts for entropy loss upon binding

**Energy Terms:**
- Van der Waals: Lennard-Jones potential with atom-specific parameters
- Electrostatics: Enhanced model with dielectric effects
- Solvation: Generalized Born model for polar and non-polar contributions
- Hydrogen bonds: Directional donor-acceptor interactions
- Entropy: Configurational and conformational entropy loss

**Performance Characteristics:**
- Highest accuracy among available scoring functions
- Significantly more computationally expensive
- Most suitable for final refinement of poses
- Particularly effective for systems where solvation effects are important

## Hardware Acceleration

### 10. Hybrid Docking Manager (HybridDockingManager)

A sophisticated system that optimally distributes docking workloads between CPU and GPU resources.

**Implementation Details:**
- Detects available hardware resources (CPU cores, GPU devices)
- Benchmarks hardware performance to determine optimal workload distribution
- Manages GPU memory to prevent out-of-memory errors
- Creates optimization algorithms with appropriate hardware-specific versions
- Supports both PyTorch and CuPy for GPU acceleration

**Key Features:**
- Automatic workload balancing between CPU and GPU
- Dynamic adaptation to available hardware
- Optimized resource utilization
- Seamless fallback to CPU when GPU is unavailable
- Support for ensemble docking across multiple hardware devices

**Performance Characteristics:**
- Maximizes throughput by utilizing all available computing resources
- Adapts to heterogeneous computing environments
- Particularly beneficial for high-throughput virtual screening campaigns

## Specialized Components

### 11. Flexible Residue Modeling (FlexibleResidue)

Implements protein flexibility by allowing selected residues to adapt during docking.

**Implementation Details:**
- Models rotatable bonds in amino acid side chains
- Propagates rotations correctly through connected atoms
- Tracks original positions to enable reset
- Builds adjacency lists for efficient bond rotation
- Integrates with the genetic algorithm for simultaneous optimization

**Key Features:**
- Support for user-specified flexible residues
- Automatic detection of rotatable bonds
- Efficient rotation implementation with proper atom selection
- Reset capability to return to original conformation

**Performance Characteristics:**
- Significantly improves docking accuracy for induced-fit binding
- Computationally more expensive than rigid docking
- Scales with the number of flexible bonds
- Particularly important for binding sites with mobile gate-keeping residues

### 12. MMFF Minimization (MMFFMinimization)

Provides molecular mechanics force field-based energy minimization for ligands and complexes.

**Implementation Details:**
- Uses the MMFF94 force field from RDKit for energy calculations
- Supports both isolated ligand minimization and protein-ligand complex minimization
- Implements constrained minimization with frozen protein atoms
- Falls back to UFF force field if MMFF setup fails

**Key Features:**
- Force field-based energy minimization for final pose refinement
- Support for constrained minimization in protein environment
- Integration with docking workflow for post-docking refinement
- Automatic handling of atom types and parameters

**Performance Characteristics:**
- Significantly improves geometric quality of docking poses
- Removes unrealistic atom contacts and strain
- Moderately computationally expensive
- Particularly important for accurate binding energy estimation

### 13. Generalized Born Solvation (GeneralizedBornSolvation)

Implements an implicit solvent model to account for solvent effects on binding.

**Implementation Details:**
- Follows the Generalized Born formalism for electrostatic solvation
- Calculates effective Born radii based on atom burial
- Computes both polar (electrostatic) and non-polar (cavity formation) contributions
- Estimates binding-related solvation changes

**Key Features:**
- Implicit modeling of water without explicit water molecules
- Physics-based calculation of solvation energetics
- Support for different solvent and protein dielectric constants
- Integration with physics-based scoring

**Performance Characteristics:**
- Significantly improves scoring accuracy for solvent-exposed binding sites
- Computationally expensive but more efficient than explicit solvent
- Particularly important for charged ligands or polar binding sites

### 14. Improved Electrostatics (ImprovedElectrostatics)

An enhanced electrostatics model that accounts for screening and dielectric effects.

**Implementation Details:**
- Implements a Poisson-Boltzmann-inspired electrostatics model
- Accounts for ionic strength effects through Debye-Hückel screening
- Estimates atom burial and solvent accessibility effects on dielectric
- Calculates charge-charge interactions with distance-dependent dielectric

**Key Features:**
- Physics-based treatment of electrostatic interactions
- Support for different solvent conditions (ionic strength, temperature)
- Estimation of effective dielectric based on atom environment
- Integration with physics-based scoring

**Performance Characteristics:**
- Provides more accurate electrostatics than simple Coulomb model
- Computationally more expensive than basic electrostatics
- Particularly important for systems with charged or polar groups

## Preparation and Utilities

### 15. Molecule Preparation (Preparation Module)

Tools for preparing protein and ligand structures for docking.

**Implementation Details:**
- Supports both RDKit and Open Babel backends
- Adds hydrogen atoms at specified pH
- Generates 3D coordinates for ligands if needed
- Minimizes structures to remove strain
- Generates multiple conformers for flexible ligands

**Key Features:**
- Automated structure preparation workflow
- pH-dependent protonation state assignment
- 3D conformation generation and optimization
- Support for multiple input file formats
- Fallback mechanisms for missing dependencies

**Performance Characteristics:**
- Essential for accurate docking results
- Moderate computational cost depending on molecule size
- Particularly important for structures from 2D sources or with missing atoms

### 16. Binding Site Detection (Protein.detect_pockets)

Implements automatic detection of potential binding sites on protein surfaces.

**Implementation Details:**
- Uses a clustering approach to identify cavities
- Focuses on surface atoms to identify potential binding regions
- Returns identified pockets with their centers and radii
- Integrated with the main docking workflow

**Key Features:**
- Automatic detection of potential binding sites
- No need for prior knowledge of binding location
- Support for blind docking applications
- Integration with clustering libraries for robust detection

**Performance Characteristics:**
- Helpful for exploratory docking without known binding sites
- Moderate computational cost
- Variable accuracy depending on pocket characteristics
- Best used in conjunction with experimental information when available

### 17. Validation Tools (Validation Module)

Tools for validating docking accuracy against reference structures.

**Implementation Details:**
- Calculates RMSD between docked and reference ligand poses
- Provides per-atom deviation analysis
- Supports validation of multiple poses from ensemble docking
- Generates detailed validation reports

**Key Features:**
- Quantitative assessment of docking accuracy
- Support for multiple validation metrics
- Detailed reporting for method comparison
- Integration with the main docking workflow

**Performance Characteristics:**
- Essential for method validation and comparison
- Minimal computational cost
- Particularly useful for benchmarking and method development

## Hardware Requirements and Recommendations

For optimal performance with PandaDock:

1. **CPU Docking:**
   - Modern multi-core processor (8+ cores recommended)
   - 16+ GB RAM for standard proteins
   - Suitable for most docking applications

2. **GPU-Accelerated Docking:**
   - CUDA-compatible NVIDIA GPU with 4+ GB VRAM
   - Compatible with PyTorch or CuPy
   - Provides 10-100x speedup for scoring-intensive calculations
   - Recommended for virtual screening or physics-based scoring

3. **Hybrid CPU/GPU Configuration:**
   - Combination of multi-core CPU and GPU
   - Allows optimal workload distribution
   - Best performance for large-scale docking campaigns

## Recommended Usage Scenarios

1. **Virtual Screening:**
   - Use Random Search or Genetic Algorithm with CompositeScoringFunction
   - Enable GPU acceleration for larger libraries
   - Maximize throughput with hybrid CPU/GPU mode

2. **Accurate Pose Prediction:**
   - Use Genetic Algorithm with EnhancedScoringFunction
   - Enable flexible residues if induced fit is expected
   - Apply MMFF minimization for final pose refinement

3. **Binding Affinity Estimation:**
   - Use Monte Carlo with PhysicsBasedScoring
   - Include flexible residues in the binding site
   - Apply MMFF minimization with physics-based scoring

4. **Known Binding Mode Refinement:**
   - Use tethered docking with reference structure
   - Apply Monte Carlo with small translation/rotation steps
   - Use PhysicsBasedScoring for accurate energy assessment