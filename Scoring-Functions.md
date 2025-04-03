Yes, the scoring functions in your code utilize various energy models to calculate interaction energies between protein and ligand atoms. Below are the formulas that underlie the different components of the scoring functions:

### 1. **Van der Waals (vdW) Scoring** (`VdwScoringFunction`):
This scoring function uses a simplified version of the **Lennard-Jones potential** to calculate the van der Waals interaction energy between atoms.

The formula for the **Lennard-Jones potential** is:

\[
V_{\text{LJ}}(r) = \epsilon \left( \left( \frac{\sigma}{r} \right)^{12} - 2 \left( \frac{\sigma}{r} \right)^{6} \right)
\]

Where:
- \( r \) is the distance between the two atoms.
- \( \sigma \) is the distance at which the potential is zero (related to the sum of the atomic radii).
- \( \epsilon \) is the depth of the potential well (related to the strength of the interaction).

In your code:
- The radii are defined in the `vdw_radii` dictionary.
- The optimal distance \( r_{\text{opt}} \) is the sum of the radii of the two atoms.
- The score is calculated using a simplified version of the Lennard-Jones potential, which doesn't explicitly include \( \epsilon \) and uses a ratio-based form for the interaction term.

The score is calculated as:

\[
\text{vdW Energy} = \left( \frac{\sigma}{r} \right)^{12} - 2 \left( \frac{\sigma}{r} \right)^{6}
\]

Where:
- \( \sigma = r_{\text{protein}} + r_{\text{ligand}} \) (sum of radii of the two interacting atoms).
- \( r \) is the distance between the atoms.

### 2. **Hydrogen Bond (H-bond) Scoring** (`HBondScoringFunction`):
For hydrogen bonds, the distance between hydrogen bond donor and acceptor atoms is important. The scoring function considers a favorable interaction at a distance close to the ideal H-bond distance of approximately 2.8–3.0 Å.

The formula for H-bond scoring is:

\[
\text{H-bond score} = 1 - \frac{|r - 2.9|}{1.0}
\]

Where:
- \( r \) is the distance between the donor and acceptor atoms.
- 2.9 Å is the ideal hydrogen bond distance.
- If the distance is less than 3.5 Å, the score is adjusted based on how close \( r \) is to 2.9 Å.

If the distance is too far, the score becomes negative and decreases with increasing distance, penalizing the interaction.

### 3. **Clash Scoring** (`_calculate_clashes`):
This function penalizes steric clashes where atoms are too close to each other. The penalty increases quadratically if the atoms are closer than their combined van der Waals radii.

The formula for clash scoring is:

\[
\text{Clash score} = \left( \frac{r_{\text{min}} - r}{r_{\text{min}}} \right)^2
\]

Where:
- \( r_{\text{min}} = (r_{\text{protein}} + r_{\text{ligand}}) \times 0.7 \) (a threshold distance where overlap is allowed).
- \( r \) is the distance between two atoms.
- If \( r \) is less than \( r_{\text{min}} \), a penalty is applied to the score.

### 4. **Composite Scoring Function** (`CompositeScoringFunction`):
The composite score is the weighted sum of individual scores from different interactions (vdW, H-bond, and clashes). The final score is calculated as:

\[
\text{Total Score} = w_{\text{vdw}} \cdot \text{vdW score} + w_{\text{hbond}} \cdot \text{H-bond score} + w_{\text{clash}} \cdot \text{Clash score}
\]

Where:
- \( w_{\text{vdw}}, w_{\text{hbond}}, w_{\text{clash}} \) are the weights assigned to each interaction type (e.g., 1.0 for vdW, 2.0 for H-bond, and 10.0 for clashes).
- The weighted contributions from each term are summed to give the final score.

### 5. **Enhanced Scoring Function** (`EnhancedScoringFunction`):
This extends the composite scoring by adding terms for electrostatics, desolvation, hydrophobicity, and entropy. The final enhanced score is:

\[
\text{Total Enhanced Score} = w_{\text{vdw}} \cdot \text{vdW score} + w_{\text{hbond}} \cdot \text{H-bond score} + w_{\text{elec}} \cdot \text{Electrostatic score} + w_{\text{desolv}} \cdot \text{Desolvation score} + w_{\text{hydrophobic}} \cdot \text{Hydrophobic score} + w_{\text{clash}} \cdot \text{Clash score} + w_{\text{entropy}} \cdot \text{Entropy score}
\]

Where:
- **Electrostatics**: The energy is calculated using Coulomb’s law, with a distance-dependent dielectric constant:

\[
V_{\text{elec}}(r) = \frac{q_{\text{protein}} \cdot q_{\text{ligand}}}{\epsilon \cdot r}
\]

Where \( q_{\text{protein}} \) and \( q_{\text{ligand}} \) are the charges of the interacting atoms, \( r \) is the distance between them, and \( \epsilon \) is a dielectric constant.

- **Desolvation**: Desolvation effects are modeled using a Gaussian-like function for atomic solvation:

\[
V_{\text{desolv}}(r) = S_{\text{protein}} \cdot S_{\text{ligand}} \cdot e^{-\frac{r^2}{2 \cdot \sigma^2}}
\]

Where \( S_{\text{protein}} \) and \( S_{\text{ligand}} \) are solvation parameters for the protein and ligand atoms, and \( r \) is the distance between them.

- **Hydrophobicity**: Hydrophobic interactions are modeled by penalizing high-energy states (larger distances between hydrophobic atoms):

\[
V_{\text{hydrophobic}}(r) = \frac{r_{\text{cutoff}} - r}{r_{\text{cutoff}}}
\]

Where \( r_{\text{cutoff}} \) is the cutoff distance for hydrophobic interactions, and \( r \) is the distance between hydrophobic atoms.

- **Entropy**: The entropy penalty is based on the number of rotatable bonds in the ligand:

\[
\text{Entropy penalty} = 0.5 \times \text{Number of rotatable bonds}
\]

### Summary of the Final Score Formula:

\[
\text{Final Score} = w_{\text{vdw}} \cdot \text{vdW Energy} + w_{\text{hbond}} \cdot \text{H-bond Energy} + w_{\text{elec}} \cdot \text{Electrostatic Energy} + w_{\text{desolv}} \cdot \text{Desolvation Energy} + w_{\text{hydrophobic}} \cdot \text{Hydrophobic Energy} + w_{\text{clash}} \cdot \text{Clash Energy} + w_{\text{entropy}} \cdot \text{Entropy Penalty}
\]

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