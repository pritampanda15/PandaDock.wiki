In terms of **PandaDock command-line usage**, `parallel_search.py` and search.py likely represent different functionalities or algorithms for docking. Here's how they might differ in terms of command-line usage:

---

### **`search.py`**
- **Purpose**: Implements general docking search algorithms, including rigid docking, reference-guided docking, and local optimization.
- **Command-Line Usage**:
  ```bash
  python search.py --protein protein.pdb --ligand ligand.pdb --site 10,20,30 --radius 15 --algorithm rigid --local-opt
  ```
- **Key Command-Line Arguments**:
  - `--protein`: Path to the protein file (e.g., `protein.pdb`).
  - `--ligand`: Path to the ligand file (e.g., `ligand.pdb`).
  - `--site`: Coordinates of the active site center (e.g., `10,20,30`).
  - `--radius`: Radius of the active site (default: 15 Å).
  - `--algorithm`: Specifies the docking algorithm (`rigid`, `reference-guided`, etc.).
  - `--local-opt`: Enables local optimization of docking poses.

---

### **`parallel_search.py`**
- **Purpose**: Implements a **parallelized genetic algorithm** for docking, focusing on optimization through crossover, mutation, and selection.
- **Command-Line Usage**:
  ```bash
  python parallel_search.py --protein protein.pdb --ligand ligand.pdb --site 10,20,30 --radius 15 --algorithm genetic --population-size 100 --mutation-rate 0.3
  ```
- **Key Command-Line Arguments**:
  - `--protein`: Path to the protein file (e.g., `protein.pdb`).
  - `--ligand`: Path to the ligand file (e.g., `ligand.pdb`).
  - `--site`: Coordinates of the active site center (e.g., `10,20,30`).
  - `--radius`: Radius of the active site (default: 15 Å).
  - `--algorithm`: Specifies the docking algorithm (`genetic` for parallel search).
  - `--population-size`: Number of individuals in the genetic algorithm population.
  - `--mutation-rate`: Mutation rate for the genetic algorithm (default: 0.2).

---

### **Key Differences in Command-Line Usage**
1. **Algorithm Selection**:
   - search.py supports general algorithms like `rigid` and `reference-guided`.
   - `parallel_search.py` focuses on the `genetic` algorithm.

2. **Parallelism**:
   - search.py does not explicitly support parallel processing.
   - `parallel_search.py` is designed for parallel execution, making it suitable for large-scale docking tasks.

3. **Genetic Algorithm Parameters**:
   - `parallel_search.py` allows additional parameters like `--population-size` and `--mutation-rate` to control the genetic algorithm.

4. **Optimization**:
   - search.py includes local optimization (`--local-opt`) as part of its workflow.
   - `parallel_search.py` integrates local optimization within the genetic algorithm generations.

---

### Example Scenarios
1. **Rigid Docking**:
   ```bash
   python search.py --protein protein.pdb --ligand ligand.pdb --site 10,20,30 --radius 15 --algorithm rigid
   ```

2. **Genetic Algorithm Docking**:
   ```bash
   python parallel_search.py --protein protein.pdb --ligand ligand.pdb --site 10,20,30 --radius 15 --algorithm genetic --population-size 100 --mutation-rate 0.3
   ```

3. **Reference-Guided Docking**:
   ```bash
   python search.py --protein protein.pdb --ligand ligand.pdb --reference-ligand reference.pdb --algorithm reference-guided
   ```

4. **Parallel Genetic Algorithm with Local Optimization**:
   ```bash
   python parallel_search.py --protein protein.pdb --ligand ligand.pdb --site 10,20,30 --radius 15 --algorithm genetic --population-size 50 --mutation-rate 0.2 --local-opt
   ```

---

### Summary
- Use **`search.py`** for general docking tasks, including rigid docking and reference-guided docking.
- Use **`parallel_search.py`** for advanced docking tasks that require a parallelized genetic algorithm with crossover, mutation, and selection.