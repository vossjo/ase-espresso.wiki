- [About](#aboutlink)
- [Installation](#installation)
- [Manual](#manual)
- [Tutorials](#tutorials)

***

<a id="toplink"></a>
# <a id="aboutlink"></a>About
<font color="#010330"><b>ase-espresso</b></font> is a python interface for [Quantum Espresso](http://www.quantum-espresso.org/) using the Atomic Simulation Environment [ase](https://wiki.fysik.dtu.dk/ase/).

The main purpose of the ase-espresso interface is to allow for python-controlled ionic updates (e.g. ase-based structural relaxation) and to provide post-processed Quantum Espresso output (e.g. charge densities, DOS) as [numpy](http://www.numpy.org/) arrays. While the [ase-espresso](https://github.com/vossjo/ase-espresso) interface can be used to create input files for Quantum Espresso only, there are alternative python interfaces for input file generation (or for running static calculations ionic step by ionic step): [ase_qe_intrfce](http://www.qe-forge.org/gf/project/ase_qe_intrfce/), [PWscfInput](http://physics.ucf.edu/%7Edle/blog.php?id=2), and [qecalc](https://pypi.python.org/pypi/qecalc/0.3.0).

[Top](#toplink)

# <a id="installation"></a>Installation

- Get the ase from <https://wiki.fysik.dtu.dk/ase/> and install it along with its prerequisites.
- Get the ase-espresso interface via
<tt>git clone https://github.com/vossjo/ase-espresso</tt>
- From within [ase-espresso](https://github.com/vossjo/ase-espresso)'s source directory, run
<tt>python setup.py install --prefix=<i>prefix</i></tt>.
- Add <tt><i>prefix</i>/lib/python<i>X</i>.<i>Y</i>/site-packages</tt> to your <tt>PYTHONPATH</tt> variable.
- In <tt><i>prefix</i>/lib/python<i>X</i>.<i>Y</i>/site-packages</tt>, choose an <tt>espsite.py</tt> example, copy it to <tt>espsite.py</tt>, and adjust it to your cluster setup. More info about <tt>espsite.py</tt> [below](#espsitepy).
- Optional: Get the following branch of Quantum Espresso: <strike><http://www.qe-forge.org/gf/project/q-e/scmsvn/?action=browse&path=%2Fbranches%2Fespresso-dynpy-beef%2F> via<br><tt>svn co --username anonymous http://qeforge.qe-forge.org/svn/q-e/branches/espresso-dynpy-beef</tt><br>(blank password)</strike><br><http://www.slac.stanford.edu/~vossj/espresso.5.1.r11289.pybeef.tgz>, to take advantage of dynamic python control of Quantum Espresso and e.g. PDOS based on the tetrahedron method. A newer version of Quantum Espresso with the dynamic python binding functionality + BEEF compatibility can be found here: https://github.com/vossjo/q-e
- Optional: <tt>git clone https://github.com/vossjo/libbeef</tt> for calculating Bayesian error estimates with Quantum Espresso.<BR>To enable the functional, configure espresso with <tt>BEEF_LIBS="-Lpathtobeeflibrary/lib -lbeef"</tt>.<BR>It is used via specifying <tt>input_dft="BEEF-vdW"</tt> in the <tt>&SYSTEM</tt> section of your <tt>pw.x</tt> input (or <tt>xc='BEEF-vdW'</tt> in the ase interface). Calculation of ensemble energies for the error estimates is turned on by furthermore adding <tt>ensemble_energies=.true.</tt> to the input.<BR>Further instructions and precompiled binaries can be found [here](https://confluence.slac.stanford.edu/display/SUNCAT/BEEF+Functional+Software).
- <tt><a name="espsitepy">espsite.py</a></tt> contains cluster/scheduler specific functions, including for how scheduler environment variables for submission directory etc. are to be interpreted or in which path the quantum espresso binaries can be found, the path to local scratch, etc. The examples use either stdio or named pipes for communication between python and quantum espresso (the latter are only needed if the mpi implementation cuts off stdio file descriptors). There are furthermore three mpiexec-based command strings to be defined: one for running one process on each node for copying from and to node-local scratch, one for running <tt>pw.x</tt> (or e.g. <tt>pp.x</tt>) in parallel, and one for running several groups of <tt>pw.x</tt>. The latter is needed for NEBs, where one <tt>mpiexec ... pw.x</tt> is run for each image (with ideally one or more nodes per image); for this to work, <tt>espsite.py</tt> needs to know the allocated nodes and also how to tell <tt>mpiexec</tt> to run on a subset of the nodes.

[Top](#toplink)

# <a id="manual"></a>Manual

- [[espresso calculator class]]
- [[multiespresso class]]
- [[vibespresso class]]
- [[FAQ]]
- Also make sure to consult the [ase documentation](https://wiki.fysik.dtu.dk/ase/ase/ase.html).
- The documententation of Quantum Espresso's plane wave code <tt>pw.x</tt> can be found here:<br><http://www.quantum-espresso.org/wp-content/uploads/Doc/INPUT_PW.html><br>the documentation of the post-processing tool <tt>pp.x</tt> can be found here:<br><http://www.quantum-espresso.org/wp-content/uploads/Doc/INPUT_PP.html>

[Top](#toplink)

# <a id="tutorials"></a>Tutorials

- [[Band structure calculation example]]
- [[Electrostatic potential example]]
- [[Density of States]]
- [[Calculating Vibrational Modes Example]]
- ase-related tutorials in general can be found [here](https://wiki.fysik.dtu.dk/ase/tutorials/tutorials.html).

[Top](#toplink)
