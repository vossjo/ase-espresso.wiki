### Running espresso
- How do I initialize a self-consistent calculation with the Kohn-Sham potential from a previous calculation?<BR>
Store the charge density with <tt>calc.save_chg(<i>filename</i>)</tt> and reload it for the new calculator with <tt>othercalc.load_chg(<i>filename</i>)</tt>. Use <tt>startingpot='file'</tt> in the new calculator definition to initialize the Kohn-Sham potential from the loaded charge density.

- How do I initialize a non-self-consistent calculation with the Kohn-Sham potential from a previous calculation?<BR>
Preferably use <tt>save_flev_chg</tt>/<tt>load_flev_chg</tt> so that the Fermi level <i>E</i><sub>F</sub> is stored in addition to the charge density, and band structure or density of states can be plotted with respect to <i>E</i><sub>F</sub>. See the [[Band structure calculation example]].

- Is the symmetry of the system conserved when using the ASE-optimizer and activating the use of symmetry, which is the default (<tt>nosym=False</tt>)? No, the ASE-optimizer may break the symmetry if ASE-imposed constraints don't obey it and you will then end up with a system with lower symmetry. Furthermore, if that is the case, the energy of this asymmetric structure will be wrong, because Quantum Espresso will still apply the initial symmetry to the current structure. Unless you are absolutely sure that your system will stay in the initial symmetry because it is the most stable geometry, you should set <tt>nosym=True</tt> when using the ASE-optimizer. Activating the dipole-correction will also disable the use of symmetry.

### Things to consider when switching from Dacapo to Espresso
- Density cut-offs are defined differently in Dacapo and Espresso; when using ultrasofts the rule of thumb for Espresso is dw=10*pw (when only norm-conserving pseudopotentials are used dw must be 4*pw.)
- Dacapo will turn on k-point parallelization automatically, use <tt>parflags='-npool <i>number_of_nodes</i>'</tt> to turn on k-point-/spin-parallelization in Espresso (make sure you have enough k-points to distribute (evenly)).
- With equivalent parameters and when using the same ultrasofts, total energies from Dacapo and Espresso can be compared. Note, however, that the default MP k-point grids of the form <i>n</i><sub>1</sub>x<i>n</i><sub>2</sub>x<i>n</i><sub>3</sub> with any <i>n<sub>i</sub></i> even are different because Espresso centers at &Gamma; (unless a non-zero kptshift is specified), while Dacapo does not perform centering.
- Espresso's default charge-density mixing parameter is large (70%). Espresso's mixer is actually able to handle this and it generally works well for bulk systems, but for slab calculations 30% is a safer choice (<tt>convergence={'mixing':0.3}</tt>; adding a preconditioner via <tt>'mixing_mode':'local-TF'</tt> can further improve convergence for slab calculations).
- While the same pseudopotentials used in Dacapo can be used with Quantum Espresso, too, newer pseudopotentials are often harder; make sure to check the minimum recommended cutoffs and run convergence tests accordingly.

### Using the interface to only create input for pw.x to run pw.x separately without the ase-espresso interface
- The following snippet will setup a simple <tt>pw.inp</tt> file (with most parameters at their default values)
```python
from espresso import espresso
from ase.lattice import bulk
atoms = bulk('Pt','fcc',4.0)
calc = espresso(pw=400,nbands=24,kpts=(12,12,12),mode='scf',
    onlycreatepwinp='pwscf.inp')
calc.initialize(atoms)
```
- Constraints on coordinates supported by Quantum Espresso are translated from ase constraints.
- More complex contraints require <tt>pw.x</tt> to be run by <tt>ase-espresso</tt>, which requires <tt><a href="https://github.com/vossjo/ase-espresso/wiki#espsitepy">espsite.py</a></tt> to be configured for the computers used (there are examples for this file for several schedulers in the git checkout).

### Miscellaneous
- In ```calc_pdos```, setting the option ```add_higher_channels``` to <tt>True</tt> yields better PDOS (default since <a href="https://github.com/vossjo/ase-espresso/commit/c91b4c272cccd800b0f3e49deb59d9f7ca8e24fb">c91b4c2</a>).