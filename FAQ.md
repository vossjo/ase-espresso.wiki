### Running espresso
- How do I initialize a self-consistent calculation with the Kohn-Sham potential from a previous calculation?<BR>
Store the charge density with <tt>calc.save_chg(<i>filename</i>)</tt> and reload it for the new calculator with <tt>othercalc.load_chg(<i>filename</i>)</tt>. Use <tt>startingpot='file'</tt> in the new calculator definition to initialize the Kohn-Sham potential from the loaded charge density.

- How do I initialize a non-self-consistent calculation with the Kohn-Sham potential from a previous calculation?<BR>
Preferably use <tt>save_flev_chg</tt>/<tt>load_flev_chg</tt> so that the Fermi level <i>E</i><sub>F</sub> is stored in addition to the charge density, and band structure or density of states can be plotted with respect to <i>E</i><sub>F</sub>. See the [[Band structure calculation example]].