# Overview

PROPTIMUS RAPHAN stands for *Per-residue optimisation of protein structures: Rapid alternative to optimisation with constrained alpha carbons.* This approach divides a protein structure into overlapping substructures, allowing each to be optimised independently. As a result, the computation time is linear with respect to the size of the structure. Our approach can achieve results comparable to the overall optimisation of the structure with constrained alpha carbons in significantly less time. PROPTIMUS RAPHAN employs an almost quantum-mechanical-accurate force field, [GFN-FF](https://onlinelibrary.wiley.com/doi/10.1002/anie.202004239). This force field is generic, physics-based, and suitable optimised for large molecular systems.

# Method

The PROPTIMUS RAPHAN method employs a divide-and-conquer approach, dividing the protein into overlapping residual substructures for each residue. Each substructure is then optimised separately. The time required to optimise one substructure is approximately constant, as the substructures are similar in size.

We investigate how closely the protein structures optimised by PROPTIMUS RAPHAN GFN-FF are aligned with the nearest local minimum on the GFN-FFCα potential energy hypersurface. In order to evaluate PROPTIMUS RAPHAN GFN-FF relatively, we also included a comparison of the original structures with structures optimised using PROPTIMUS RAPHAN GFN-FF + GFN-FFCα. The structures are compared as mean absolute deviation (MAD) of atom positions, bond lengths, bond angles and dihedral angles. The results of these structural comparisons are presented in Table 1.

**Table 1:** omparison of the original protein structures and structures optimised by the PROPTIMUS RAPHAN GFN-FF with protein structures optimised by PROPTIMUS RAPHAN GFN-FF + GFN-FFCα. Mean absolute deviation of atom positions, bond lengths, bond angles, dihedral angles and four characteristic dihedral angles are included.

|                          | Original structures | PROPTIMUS-RAPHAN\textsubscript{GFN-FF} |
| ------------------------ | ------------------- | -------------------------------------- |
| MAD atomic position [Å] | 0.429               | 0.046                                  |
| MAD bond length [pm]     | 4.862               | 0.067                                  |
| MAD angle [°]           | 2.068               | 0.112                                  |
| MAD dihedral angle [°]  | 12.231              | 1.038                                  |
| MAD$\phi$ [°]         | 10.117              | 1.362                                  |
| MAD$\psi$ [°]         | 9.164               | 1.203                                  |
| MAD$\omega$ [°]       | 5.781               | 0.946                                  |
| MAD$\chi_1$ [°]       | 8.246               | 0.848                                  |

A comparison of the structures shows that the structures optimised with the PROPTIMUS RAPHAN GFN-FF are almost identical to the structures optimised by PROPTIMUS RAPHAN GFN-FF + GFN-FFCα across all tested metrics. From the tested metrics, the MAD of bond lengths achieved the best results, with the difference being at the level of accuracy of atomic coordinate recording in the PDB file. The MAD of atomic positions and bond angles also shows excellent agreement between structures. For visual comparison, the smallest structure from the testing dataset optimised by PROPTIMUS RAPHAN GFN-FF and PROPTIMUS RAPHAN GFN-FF + GFN-FFCα is shown in Figure 2.

![1761209936368](image/wiki/1761209936368.jpg)

**Figure 2:** The smallest structure from the testing dataset with UniProtKB AC P82617 optimised by PROPTIMUS RAPHANGFN-FF (red) and PROPTIMUS RAPHANGFN-FF + GFN-FFCα (blue). The MAD of atomic positions is 0.032 ˚A. The [Mol*](https://academic.oup.com/nar/article/49/W1/W431/6270780?login=false) visualisation software was used to create the figure.

For each PROPTIMUS RAPHAN GFN-FF and GFN-FFCα optimisation, the computational time was compared. This comparison is illustrated in Figure 3. In the case of GFN-FFCα, the computation time increases quadratically. In contrast, the computation time of PROPTIMUS RAPHAN GFN-FF increases approximately linearly with respect to the number of atoms. All PROPTIMUS RAPHAN GFN-FF optimisations took less than 1.5× the number of atoms in seconds. The high variability in PROPTIMUS RAPHAN GFN-FF calculation duration is due to the fact that the total calculation time is not linear with respect to the number of atoms, but rather to the number and size of residual substructures.

![1761202821132](image/wiki/1761202821132.png)

**Figure 3:** Comparison of computational times of PROPTIMUS-RAPHANGFN-FF and GFN-FFCα optimisations.