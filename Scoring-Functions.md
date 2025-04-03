# PandaDock's CPU-Based Scoring Functions**

## **Introduction**  
PandaDock's **scoring functions** evaluate how well a ligand binds to a protein by calculating various molecular interactions. This guide explains the **CPU-based scoring system**, including its components, calculations, and how different terms contribute to the final binding score.

---

## **Step 1: Base Scoring Function (Abstract Class)**  
The `ScoringFunction` class is the **parent class** for all scoring functions. It defines:  
✅ **Van der Waals radii** (e.g., Carbon = 1.7 Å, Oxygen = 1.52 Å).  
✅ **Atom well depths** (how strongly atoms attract/repel).  
❌ **No `score()` implementation** (must be defined by child classes).  

```python
class ScoringFunction:
    def __init__(self):
        self.vdw_radii = {'H': 1.2, 'C': 1.7, ...}  # Atomic parameters
        self.atom_depths = {'H': 0.1, 'C': 0.2, ...}  # Well depths
```

---

## **Step 2: Van der Waals (VdW) Scoring**  
**Purpose:** Measures **steric interactions** (repulsion & attraction).  
**Formula (Lennard-Jones potential):**  
\[
E_{\text{vdW}} = \left( \frac{\sigma}{r} \right)^{12} - 2 \left( \frac{\sigma}{r} \right)^6
\]  
**Key Features:**  
- **Optimal distance** = sum of atom radii.  
- **Penalizes clashes** (too close) and **rewards attraction** (optimal distance).  
- **Loops through all atom pairs** (CPU-intensive).  

```python
class VdwScoringFunction(ScoringFunction):
    def score(self, protein, ligand):
        for p_atom in protein_atoms:
            for l_atom in ligand.atoms:
                distance = np.linalg.norm(p_coords - l_coords)
                ratio = (p_radius + l_radius) / distance
                score += (ratio**12 - 2 * ratio**6)  # Lennard-Jones
```

---

## **Step 3: Hydrogen Bond (H-bond) Scoring**  
**Purpose:** Evaluates **directional dipole interactions**.  
**Key Rules:**  
- **Donors (N, O) ↔ Acceptors (N, O)** must be within **~3.5 Å**.  
- **Ideal distance:** ~2.9 Å (strongest H-bond).  
- **Penalty** if too close or too far.  

```python
class HBondScoringFunction(ScoringFunction):
    def score(self, protein, ligand):
        if distance < 3.5:  # Max H-bond distance
            hbond_score = 1.0 - abs(distance - 2.9) / 1.0
            score -= hbond_score * 5.0  # Negative = favorable
```

---

## **Step 4: Composite Scoring (Combining Terms)**  
The `CompositeScoringFunction` **combines multiple terms** with weights:  
| **Term**    | **Weight** | **Description**                     |
|-------------|-----------|-------------------------------------|
| **VdW**     | 1.0       | Steric interactions                 |
| **H-bond**  | 2.0       | Dipole interactions (strong weight) |
| **Clash**   | 10.0      | Severe steric clashes (high penalty)|

```python
class CompositeScoringFunction(ScoringFunction):
    def score(self, protein, ligand):
        total_score = (
            1.0 * vdw_score + 
            2.0 * hbond_score + 
            10.0 * clash_score
        )
```

---

## **Step 5: Enhanced Scoring (More Realistic)**  
The `EnhancedScoringFunction` adds **advanced terms**:  

| **Term**          | **Formula**                              | **Purpose**                          |
|-------------------|-----------------------------------------|--------------------------------------|
| **Electrostatics**| \( E = 332 \frac{q_i q_j}{\epsilon r} \) | Charge interactions (Coulomb’s law)  |
| **Desolvation**   | Gaussian penalty for removing water     | Penalizes buried polar atoms         |
| **Hydrophobic**   | Encourages nonpolar clustering          | Favors hydrophobic packing           |
| **Entropy**       | Penalizes flexible ligands              | Estimates conformational entropy cost|

**Example Calculation:**  
```python
class EnhancedScoringFunction(CompositeScoringFunction):
    def _calculate_electrostatics(self, protein, ligand):
        elec_energy = 332.0 * p_charge * l_charge / (4.0 * distance * distance)
        return elec_energy
```

---

## **Step 6: Tethered Scoring (Optional Restraint)**  
**Purpose:** Adds **RMSD penalty** to keep ligands near a reference pose.  
**Use Case:**  
- **Guided docking** (e.g., keeping a ligand near a crystallographic pose).  
- **Formula:**  
  \[
  \text{Penalty} = \min(\text{weight} \times \text{RMSD}, \text{max\_penalty})
  \]  

```python
class TetheredScoringFunction:
    def score(self, protein, ligand):
        rmsd = self._calculate_rmsd(ligand.xyz)
        penalty = min(10.0 * rmsd, 100.0)  # Example: weight=10, max=100
        return base_score + penalty
```

---

## **Conclusion**  
PandaDock’s **CPU-based scoring functions** work by:  
1. **Calculating individual interaction terms** (VdW, H-bonds, electrostatics, etc.).  
2. **Combining them with weights** into a **total binding score**.  
3. **Optionally adding restraints** (e.g., RMSD penalty).  


# **PandaDock Scoring Functions: Mathematical Formulation**  

## **Overview**  
PandaDock uses physics-based and empirical scoring functions to evaluate protein-ligand binding. This article explains the **mathematical models** behind each energy term, their parameters, and how they combine into a final binding score.  

---

## **1. Van der Waals (vdW) Interactions**  
**Purpose:** Models steric repulsion and dispersion attraction between atoms.  

### **Lennard-Jones Potential**  
\[
E_{\text{vdW}} = \left( \frac{\sigma}{r} \right)^{12} - 2 \left( \frac{\sigma}{r} \right)^6  
\]  
**Where:**  
- \( \sigma = r_{\text{protein}} + r_{\text{ligand}} \) (sum of atomic radii)  
- \( r \) = interatomic distance  
- **Cutoff:** 10 Å (ignores distant pairs)  

**Key Features:**  
- \( r^{12} \) term → **strong repulsion** at short distances  
- \( r^6 \) term → **weak attraction** at optimal distance  

---

## **2. Hydrogen Bonding (H-bond)**  
**Purpose:** Evaluates favorable dipole-dipole interactions.  

### **Distance-Based Scoring**  
\[
E_{\text{HB}} = -5.0 \times \left( 1 - \frac{|r - 2.9|}{1.0} \right)  
\]  
**Where:**  
- \( r \) = donor-acceptor distance (Å)  
- **Ideal distance:** 2.9 Å  
- **Cutoff:** 3.5 Å (beyond this, \( E_{\text{HB}} = 0 \))  

**Scoring Rules:**  
- **Strongest at 2.9 Å** → Max score = −5.0  
- **Linear penalty** for deviations  

---

## **3. Steric Clash Penalty**  
**Purpose:** Penalizes severe atomic overlaps.  

### **Quadratic Penalty Function**  
\[
E_{\text{clash}} = \left( \frac{r_{\text{min}} - r}{r_{\text{min}}} \right)^2  
\]  
**Where:**  
- \( r_{\text{min}} = 0.7 \times (r_{\text{protein}} + r_{\text{ligand}}) \)  
- **Applied only if \( r < r_{\text{min}} \)**  

**Effect:**  
- **Small overlaps** → Mild penalty  
- **Severe clashes** → Large penalty (e.g., \( E_{\text{clash}} \gg 0 \))  

---

## **4. Electrostatics (Coulomb’s Law)**  
**Purpose:** Models charge-charge interactions.  

### **Distance-Dependent Dielectric**  
\[
E_{\text{elec}} = 332.0 \times \frac{q_i q_j}{\epsilon \cdot r}  
\]  
**Where:**  
- \( q_i, q_j \) = atomic charges  
- \( \epsilon = 4.0 \times r \) (distance-dependent dielectric)  
- **Cutoff:** 12 Å  

**Notes:**  
- **Attractive** (\( +q \cdot -q \)) → Negative energy  
- **Repulsive** (\( +q \cdot +q \)) → Positive energy  

---

## **5. Desolvation Penalty**  
**Purpose:** Penalizes burying polar atoms (losing water interactions).  

### **Gaussian Solvation Model**  
\[
E_{\text{desolv}} = S_i S_j \exp\left( -\frac{r^2}{7.5} \right)  
\]  
**Where:**  
- \( S_i, S_j \) = solvation parameters (e.g., O: −0.3, C: 0.4)  
- **Cutoff:** 8 Å  

**Interpretation:**  
- **Polar atoms (\( S < 0 \))** → Penalty for desolvation  
- **Nonpolar atoms (\( S > 0 \))** → No penalty  

---

## **6. Hydrophobic Interactions**  
**Purpose:** Favors clustering of nonpolar atoms.  

### **Linear Contact Potential**  
\[
E_{\text{hydro}} = -\left( \frac{r_{\text{cutoff}} - r}{r_{\text{cutoff}}} \right)  
\]  
**Where:**  
- \( r_{\text{cutoff}} = 4.5 \) Å  
- **Applies only to hydrophobic atoms (C, S, Cl, Br, I)**  

**Effect:**  
- **Closer atoms** → More favorable (negative energy)  

---

## **7. Entropy Penalty**  
**Purpose:** Penalizes ligand flexibility.  

### **Rotatable Bond Model**  
\[
E_{\text{entropy}} = 0.5 \times N_{\text{rot}}  
\]  
**Where:**  
- \( N_{\text{rot}} \) = number of rotatable bonds  

**Rationale:**  
- More flexible ligands lose entropy upon binding → Higher penalty  

---

## **8. Composite Scoring Function**  
The **final binding score** combines all terms with weights:  

\[
E_{\text{total}} = 
\begin{aligned}
&1.0 \cdot E_{\text{vdW}} \\
+ &2.5 \cdot E_{\text{HB}} \\
+ &1.5 \cdot E_{\text{elec}} \\
+ &1.0 \cdot E_{\text{desolv}} \\
+ &1.0 \cdot E_{\text{hydro}} \\
+ &10.0 \cdot E_{\text{clash}} \\
+ &0.5 \cdot E_{\text{entropy}}
\end{aligned}
\]  

**Interpretation:**  
- **Lower scores** = better binding (negative values are favorable).  
- **Clash penalty dominates** (weight = 10.0) to avoid unrealistic poses.  

---

## **Key Takeaways**  
1. **Physics-Based Terms:**  
   - VdW (Lennard-Jones), Electrostatics (Coulomb), Desolvation.  
2. **Empirical Terms:**  
   - H-bonds, Hydrophobic, Entropy.  
3. **Weighted Sum:**  
   - Weights balance different forces (e.g., H-bonds > VdW).  


Here’s how the scoring works:

### 1. **Van der Waals Scoring (`VdwScoringFunction`)**:
   - The van der Waals score evaluates the interaction between the atoms of the protein and the ligand based on the Lennard-Jones potential (a commonly used model for describing non-bonded interactions).
   - The distance between atoms is calculated, and a potential energy is assigned based on how far the atoms are from their optimal interaction distance. When atoms are very close (less than 0.1 Å), a large penalty is applied.

### 2. **Hydrogen Bond Scoring (`HBondScoringFunction`)**:
   - This function calculates hydrogen bond interactions between the protein and ligand atoms, focusing on donor and acceptor atoms such as nitrogen or oxygen.
   - If a donor and acceptor are within a favorable range (e.g., 2.8-3.0 Å), a positive score is assigned. If the distance is too large or small, the score is penalized.
   
### 3. **Clash Scoring (`_calculate_clashes`)**:
   - This function checks if atoms in the protein and ligand are too close to each other (based on their van der Waals radii), which could cause steric clashes. A penalty is added for these clashes, and the penalty grows quadratically as the distance between the atoms decreases.

### 4. **Composite Scoring Function**:
   - The `CompositeScoringFunction` combines these different scoring functions (vdW, H-bond, clash) into a single score, weighted according to the significance of each term (e.g., the clash score has a much higher weight).
   
### 5. **Enhanced Scoring Function**:
   - This extends the composite scoring by adding additional interaction terms such as electrostatics, desolvation effects, hydrophobic interactions, and entropy.
   - The weighted sum of all these terms is used to calculate the final score, making it more nuanced and accounting for a wider range of molecular interactions.

### **Why is the energy range from -100 to -133?**
   The negative energy range suggests that the scoring function is based on energy calculations, where lower (more negative) scores represent better binding affinity. This is a typical convention in molecular docking simulations, where the goal is to minimize the energy of the system. 

   - **Negative values**: Indicate favorable interactions, where the system is in a lower-energy state (more stable).
   - **Positive values**: Would represent unfavorable interactions or worse fits between the ligand and the protein.

   The range of values, such as -100 to -133, could stem from the specific parameters and weights in the scoring functions. For example, the large weight assigned to the clash term (10) means that severe steric clashes can lead to a very large penalty. Similarly, the interaction terms like electrostatics or hydrophobicity might be adding significant contributions to the total score.

   These values are typical of docking simulations where a ligand’s binding score is calculated, and the goal is to find the lowest energy configuration (usually represented as a negative score) since that would indicate the most stable binding pose.

### Summary:
- **Scoring calculation**: The final score is a weighted sum of various interaction energies (vdW, hydrogen bonds, clashes, etc.).
- **Energy range**: The negative energy range is typical of energy-based scoring systems in molecular docking, where more negative values correspond to better (more stable) interactions between the ligand and the protein.

The lower (more negative) the total score, the better the binding pose of the ligand in the protein's active site.