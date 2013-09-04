### Running espresso
- How do I initialize a self-consistent calculation with the Kohn-Sham potential from a previous calculation?<BR>
Store the charge density with <tt>calc.save_chg(<i>filename</i>)</tt> and reload it for the new calculator with <tt>othercalc.load_chg(<i>filename</i>)</tt>. Use <tt>startingpot='file'</tt> in the new calculator definition to initialize the Kohn-Sham potential from the loaded charge density.

- ...