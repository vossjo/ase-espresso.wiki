<!-- ==================== CLASS DESCRIPTION ==================== -->
<h1 class="epydoc">Class espresso</h1><p class="nomargin-top"></p>
<pre class="base-tree">
ase.calculators.general.Calculator --+
                                     |
                                    <strong class="uidshort">espresso</strong>
</pre>

<hr />
<p>ase interface for Quantum Espresso</p>

<!-- ==================== INSTANCE METHODS ==================== -->
<a name="section-InstanceMethods"></a>
<table class="summary" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr bgcolor="#70b0f0" class="table-header">
  <td align="left" colspan="2" class="table-header">
    <span class="table-header">Instance Methods</span></td>
</tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#__init__" class="summary-sig-name">__init__</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">pw</span>=<span class="summary-sig-default">350.0</span>,
        <span class="summary-sig-arg">dw</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">nbands</span>=<span class="summary-sig-default">-10</span>,
        <span class="summary-sig-arg">kpts</span>=<span class="summary-sig-default">(1,1,1)</span>,
        <span class="summary-sig-arg">kptshift</span>=<span class="summary-sig-default">(0,0,0)</span>,
        <span class="summary-sig-arg">mode</span>=<span class="summary-sig-default">'ase3'</span>,
        <span class="summary-sig-arg">opt_algorithm</span>=<span class="summary-sig-default">'ase3'</span>,
        <span class="summary-sig-arg">constr_tol</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">fmax</span>=<span class="summary-sig-default">0.05</span>,
        <span class="summary-sig-arg">cell_dynamics</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">press</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">dpress</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">cell_factor</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">cell_dofree</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">dontcalcforces</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">nosym</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">noinv</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">nosym_evc</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">no_t_rev</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">xc</span>=<span class="summary-sig-default">'PBE'</span>,
        <span class="summary-sig-arg">beefensemble</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">printensemble</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">psppath</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">spinpol</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">noncollinear</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">spinorbit</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">outdir</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">txt</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">calcstress</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">smearing</span>=<span class="summary-sig-default">'fd'</span>,
        <span class="summary-sig-arg">sigma</span>=<span class="summary-sig-default">0.1</span>,
        <span class="summary-sig-arg">fix_magmom</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">U</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">J</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">U_alpha</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">U_projection_type</span>=<span class="summary-sig-default">'atomic'</span>,
        <span class="summary-sig-arg">tot_charge</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">charge</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">tot_magnetization</span>=<span class="summary-sig-default">-1</span>,
        <span class="summary-sig-arg">occupations</span>=<span class="summary-sig-default">'smearing'</span>,
        <span class="summary-sig-arg">dipole</span>=<span class="summary-sig-default">{'status': False}</span>,
        <span class="summary-sig-arg">field</span>=<span class="summary-sig-default">{'status': False}</span>,
        <span class="summary-sig-arg">output</span>=<span class="summary-sig-default">{'disk_io': 'default','avoidio': False,'removewf': True,'remov<code class="variable-ellipsis">...</code></span>,
        <span class="summary-sig-arg">convergence</span>=<span class="summary-sig-default">{'energy': 1e-6,'mixing': 0.7,'maxsteps': 100,'diag': 'david'}</span>,
        <span class="summary-sig-arg">startingpot</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">startingwfc</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">ion_positions</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">parflags</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">onlycreatepwinp</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">single_calculator</span>=<span class="summary-sig-default">True</span>,
        <span class="summary-sig-arg">procrange</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">numcalcs</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">verbose</span>=<span class="summary-sig-default">'low'</span>)</span><br />
      Construct an ase-espresso calculator.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="input_update"></a><span class="summary-sig-name">input_update</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="create_outdir"></a><span class="summary-sig-name">create_outdir</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#set" class="summary-sig-name">set</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">**kwargs</span>)</span><br />
      Define settings for the Quantum Espresso calculator object after it 
      has been initialized.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="__del__"></a><span class="summary-sig-name">__del__</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="atoms2species"></a><span class="summary-sig-name">atoms2species</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_nvalence"></a><span class="summary-sig-name">get_nvalence</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="writeinputfile"></a><span class="summary-sig-name">writeinputfile</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'pw.inp'</span>,
        <span class="summary-sig-arg">mode</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">overridekpts</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">overridekptshift</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">overridenbands</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">suppressforcecalc</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">usetetrahedra</span>=<span class="summary-sig-default">False</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="set_atoms"></a><span class="summary-sig-name">set_atoms</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="update"></a><span class="summary-sig-name">update</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_name"></a><span class="summary-sig-name">get_name</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_version"></a><span class="summary-sig-name">get_version</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_stress"></a><span class="summary-sig-name">get_stress</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="init_only"></a><span class="summary-sig-name">init_only</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="read"></a><span class="summary-sig-name">read</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#initialize" class="summary-sig-name">initialize</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>)</span><br />
      Create the pw.inp input file and start the calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="check_spinpol"></a><span class="summary-sig-name">check_spinpol</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="start"></a><span class="summary-sig-name">start</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="stop"></a><span class="summary-sig-name">stop</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="topath"></a><span class="summary-sig-name">topath</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="save_output"></a><span class="summary-sig-name">save_output</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'calc.tgz'</span>)</span><br />
      Save the contents of calc.save directory.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="load_output"></a><span class="summary-sig-name">load_output</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'calc.tgz'</span>)</span><br />
      Restore the contents of previously saved calc.save directory.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="save_flev_output"></a><span class="summary-sig-name">save_flev_output</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'calc.tgz'</span>)</span><br />
      Save the contents of calc.save directory + Fermi level &amp; on-site 
      density matrices (if present).</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="load_flev_output"></a><span class="summary-sig-name">load_flev_output</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'calc.tgz'</span>)</span><br />
      Restore the contents of previously saved calc.save directory + Fermi 
      level &amp; on-site density matrices (if present).</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="save_chg"></a><span class="summary-sig-name">save_chg</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'chg.tgz'</span>)</span><br />
      Save charge density.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="load_chg"></a><span class="summary-sig-name">load_chg</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'chg.tgz'</span>)</span><br />
      Load charge density.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="save_wf"></a><span class="summary-sig-name">save_wf</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'wf.tgz'</span>)</span><br />
      Save wave functions.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="load_wf"></a><span class="summary-sig-name">load_wf</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'wf.tgz'</span>)</span><br />
      Load wave functions.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#save_flev_chg" class="summary-sig-name">save_flev_chg</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'chg.tgz'</span>)</span><br />
      Save charge density and Fermi level.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#load_flev_chg" class="summary-sig-name">load_flev_chg</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">filename</span>=<span class="summary-sig-default">'efchg.tgz'</span>)</span><br />
      Load charge density and Fermi level.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_final_structure"></a><span class="summary-sig-name">get_final_structure</span>(<span class="summary-sig-arg">self</span>)</span><br />
      returns Atoms object according to a structure optimized internally by
      quantum espresso</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_potential_energy"></a><span class="summary-sig-name">get_potential_energy</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">atoms</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">force_consistent</span>=<span class="summary-sig-default">False</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_nonselfconsistent_energies"></a><span class="summary-sig-name">get_nonselfconsistent_energies</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">type</span>=<span class="summary-sig-default">'beefvdw'</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_xc_functional"></a><span class="summary-sig-name">get_xc_functional</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_final_stress"></a><span class="summary-sig-name">get_final_stress</span>(<span class="summary-sig-arg">self</span>)</span><br />
      returns 3x3 stress tensor after an internal unit cell relaxation in 
      quantum espresso (also works for calcstress=True)</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="checkerror"></a><span class="summary-sig-name">checkerror</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#relax_cell_and_atoms" class="summary-sig-name">relax_cell_and_atoms</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">cell_dynamics</span>=<span class="summary-sig-default">'bfgs'</span>,
        <span class="summary-sig-arg">opt_algorithm</span>=<span class="summary-sig-default">'bfgs'</span>,
        <span class="summary-sig-arg">cell_factor</span>=<span class="summary-sig-default">1.2</span>,
        <span class="summary-sig-arg">cell_dofree</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">fmax</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">press</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">dpress</span>=<span class="summary-sig-default">None</span>)</span><br />
      Simultaneously relax unit cell and atoms using Espresso's internal 
      relaxation routines.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#relax_atoms" class="summary-sig-name">relax_atoms</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">opt_algorithm</span>=<span class="summary-sig-default">'bfgs'</span>,
        <span class="summary-sig-arg">fmax</span>=<span class="summary-sig-default">None</span>)</span><br />
      Relax atoms using Espresso's internal relaxation routines.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="run_espressox"></a><span class="summary-sig-name">run_espressox</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">binary</span>,
        <span class="summary-sig-arg">inp</span>,
        <span class="summary-sig-arg">log</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">piperead</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">parallel</span>=<span class="summary-sig-default">True</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="run_ppx"></a><span class="summary-sig-name">run_ppx</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">inp</span>,
        <span class="summary-sig-arg">log</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">inputpp</span>=<span class="summary-sig-default">[]</span>,
        <span class="summary-sig-arg">plot</span>=<span class="summary-sig-default">[]</span>,
        <span class="summary-sig-arg">output_format</span>=<span class="summary-sig-default">5</span>,
        <span class="summary-sig-arg">iflag</span>=<span class="summary-sig-default">3</span>,
        <span class="summary-sig-arg">piperead</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">parallel</span>=<span class="summary-sig-default">True</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_fermi_level"></a><span class="summary-sig-name">get_fermi_level</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#calc_pdos" class="summary-sig-name">calc_pdos</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">Emin</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">Emax</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">DeltaE</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">nscf</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">tetrahedra</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">slab</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">kpts</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">kptshift</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">nbands</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">ngauss</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">sigma</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">nscf_fermilevel</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">add_higher_channels</span>=<span class="summary-sig-default">False</span>,
        <span class="summary-sig-arg">get_overlap_integrals</span>=<span class="summary-sig-default">False</span>)</span><br />
      Calculate (projected) density of states.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#calc_bandstructure" class="summary-sig-name">calc_bandstructure</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">kptpath</span>,
        <span class="summary-sig-arg">nbands</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">atomic_projections</span>=<span class="summary-sig-default">False</span>)</span><br />
      Calculate bandstructure along kptpath (= array of k-points).</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="__get_atomic_projections__"></a><span class="summary-sig-name">__get_atomic_projections__</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_eigenvalues"></a><span class="summary-sig-name">get_eigenvalues</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">kpt</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">efermi</span>=<span class="summary-sig-default">None</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="read_3d_grid"></a><span class="summary-sig-name">read_3d_grid</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">stream</span>,
        <span class="summary-sig-arg">log</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="read_2d_grid"></a><span class="summary-sig-name">read_2d_grid</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">stream</span>,
        <span class="summary-sig-arg">log</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_charge_density" class="summary-sig-name">extract_charge_density</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Obtains the charge density as a numpy array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_charge_density"></a><span class="summary-sig-name">xsf_charge_density</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Writes the charge density from a DFT calculation to an input file for
      xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_total_potential" class="summary-sig-name">extract_total_potential</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Obtains the total potential as a numpy array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_total_potential"></a><span class="summary-sig-name">xsf_total_potential</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Writes the total potential from a DFT calculation to an input file 
      for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_local_ionic_potential" class="summary-sig-name">extract_local_ionic_potential</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the local ionic potential as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_local_ionic_potential"></a><span class="summary-sig-name">xsf_local_ionic_potential</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the local ionic potential from a DFT calculation to an input 
      file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_local_dos_at_efermi" class="summary-sig-name">extract_local_dos_at_efermi</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the local DOS at the Fermi level as a numpy array after a DFT
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_local_dos_at_efermi"></a><span class="summary-sig-name">xsf_local_dos_at_efermi</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the local DOS at the Fermi level from a DFT calculation to an 
      input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_local_entropy_density" class="summary-sig-name">extract_local_entropy_density</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the local entropy density as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_local_entropy_density"></a><span class="summary-sig-name">xsf_local_entropy_density</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the local entropy density from a DFT calculation to an input 
      file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_stm_data" class="summary-sig-name">extract_stm_data</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">bias</span>)</span><br />
      Obtains STM data as a numpy array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_stm_data"></a><span class="summary-sig-name">xsf_stm_data</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">bias</span>)</span><br />
      Writes STM data from a DFT calculation to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_magnetization_density" class="summary-sig-name">extract_magnetization_density</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the magnetization density as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_magnetization_density"></a><span class="summary-sig-name">xsf_magnetization_density</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the magnetization density from a DFT calculation to an input 
      file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_wavefunction_density" class="summary-sig-name">extract_wavefunction_density</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">band</span>,
        <span class="summary-sig-arg">kpoint</span>=<span class="summary-sig-default">0</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'up'</span>,
        <span class="summary-sig-arg">gamma_with_sign</span>=<span class="summary-sig-default">False</span>)</span><br />
      Obtains the amplitude of a given wave function as a numpy array after
      a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_wavefunction_density"></a><span class="summary-sig-name">xsf_wavefunction_density</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">band</span>,
        <span class="summary-sig-arg">kpoint</span>=<span class="summary-sig-default">0</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'up'</span>,
        <span class="summary-sig-arg">gamma_with_sign</span>=<span class="summary-sig-default">False</span>)</span><br />
      Writes the amplitude of a given wave function from a DFT calculation 
      to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_electron_localization_function" class="summary-sig-name">extract_electron_localization_function</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the ELF as a numpy array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_electron_localization_function"></a><span class="summary-sig-name">xsf_electron_localization_function</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the ELF from a DFT calculation to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_density_minus_atomic" class="summary-sig-name">extract_density_minus_atomic</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the charge density minus atomic charges as a numpy array 
      after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_density_minus_atomic"></a><span class="summary-sig-name">xsf_density_minus_atomic</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the charge density minus atomic charges from a DFT calculation
      to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_int_local_dos" class="summary-sig-name">extract_int_local_dos</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>,
        <span class="summary-sig-arg">emin</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">emax</span>=<span class="summary-sig-default">None</span>)</span><br />
      Obtains the integrated ldos as a numpy array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_int_local_dos"></a><span class="summary-sig-name">xsf_int_local_dos</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>,
        <span class="summary-sig-arg">emin</span>=<span class="summary-sig-default">None</span>,
        <span class="summary-sig-arg">emax</span>=<span class="summary-sig-default">None</span>)</span><br />
      Writes the integrated ldos from a DFT calculation to an input file 
      for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_ionic_and_hartree_potential" class="summary-sig-name">extract_ionic_and_hartree_potential</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the sum of ionic and Hartree potential as a numpy array after
      a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_ionic_and_hartree_potential"></a><span class="summary-sig-name">xsf_ionic_and_hartree_potential</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the sum of ionic and Hartree potential from a DFT calculation 
      to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_sawtooth_potential" class="summary-sig-name">extract_sawtooth_potential</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the saw tooth potential as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_sawtooth_potential"></a><span class="summary-sig-name">xsf_sawtooth_potential</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the saw tooth potential from a DFT calculation to an input 
      file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_noncollinear_magnetization" class="summary-sig-name">extract_noncollinear_magnetization</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'all'</span>)</span><br />
      Obtains the non-collinear magnetization as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_noncollinear_magnetization"></a><span class="summary-sig-name">xsf_noncollinear_magnetization</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'all'</span>)</span><br />
      Writes the non-collinear magnetization as from a DFT calculation to 
      an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_ae_charge_density" class="summary-sig-name">extract_ae_charge_density</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Obtains the all-electron (PAW) charge density as a numpy array after 
      a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_ae_charge_density"></a><span class="summary-sig-name">xsf_ae_charge_density</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>,
        <span class="summary-sig-arg">spin</span>=<span class="summary-sig-default">'both'</span>)</span><br />
      Writes the all-electron (PAW) charge density from a DFT calculation 
      to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_noncollinear_xcmag" class="summary-sig-name">extract_noncollinear_xcmag</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the xc magnetic field for a non-collinear system as a numpy 
      array after a DFT calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_noncollinear_xcmag"></a><span class="summary-sig-name">xsf_noncollinear_xcmag</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the xc magnetic field for a non-collinear system from a DFT 
      calculation to an input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_reduced_density_gradient" class="summary-sig-name">extract_reduced_density_gradient</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the reduced density gradient as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_reduced_density_gradient"></a><span class="summary-sig-name">xsf_reduced_density_gradient</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the reduced density gradient from a DFT calculation to an 
      input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#extract_middle_density_hessian_eig" class="summary-sig-name">extract_middle_density_hessian_eig</a>(<span class="summary-sig-arg">self</span>)</span><br />
      Obtains the middle Hessian eigenvalue as a numpy array after a DFT 
      calculation.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="xsf_middle_density_hessian_eig"></a><span class="summary-sig-name">xsf_middle_density_hessian_eig</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">xsf</span>)</span><br />
      Writes the middle Hessian eigenvalue from a DFT calculation to an 
      input file for xcrysden.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="find_max_empty_space"></a><span class="summary-sig-name">find_max_empty_space</span>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">edir</span>=<span class="summary-sig-default">3</span>)</span><br />
      Assuming periodic boundary conditions, finds the largest continuous 
      segment of free, unoccupied space and returns its midpoint in scaled 
      coordinates (0 to 1) in the edir direction (default z).</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a href="#get_work_function" class="summary-sig-name">get_work_function</a>(<span class="summary-sig-arg">self</span>,
        <span class="summary-sig-arg">pot_filename</span>=<span class="summary-sig-default">&quot;pot.xsf&quot;</span>,
        <span class="summary-sig-arg">edir</span>=<span class="summary-sig-default">3</span>)</span><br />
      Calculates the work function of a calculation by subtracting the 
      electrostatic potential of the vacuum (from averaging the output of 
      pp.x num_plot 11 in the z direction by default) from the Fermi 
      energy.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="generate_dummy_data"></a><span class="summary-sig-name">generate_dummy_data</span>(<span class="summary-sig-arg">self</span>)</span><br />
      Generate calc.save/data-file.xml, with non-sense electronic 
      dispersion data (1-kpoint and 1 unconverged band), to be able to 
      extract charge-density-only-dependent output data in case only the 
      charge-density was stored.</td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
<tr>
    <td width="15%" align="right" valign="top" class="summary">
      <span class="summary-type">&nbsp;</span>
    </td><td class="summary">
      <table width="100%" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td><span class="summary-sig"><a name="get_world"></a><span class="summary-sig-name">get_world</span>(<span class="summary-sig-arg">self</span>)</span></td>
          <td align="right" valign="top">
            
            
          </td>
        </tr>
      </table>
      
    </td>
  </tr>
</table>
<!-- ==================== METHOD DETAILS ==================== -->
<a name="section-MethodDetails"></a>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr bgcolor="#70b0f0" class="table-header">
  <td align="left" colspan="2" class="table-header">
    <span class="table-header">Method Details</span></td>
</tr>
</table>
<a name="__init__"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">__init__</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">atoms</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">pw</span>=<span class="sig-default">350.0</span>,
        <span class="sig-arg">dw</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">nbands</span>=<span class="sig-default">-10</span>,
        <span class="sig-arg">kpts</span>=<span class="sig-default">(1,1,1)</span>,
        <span class="sig-arg">kptshift</span>=<span class="sig-default">(0,0,0)</span>,
        <span class="sig-arg">mode</span>=<span class="sig-default">'ase3'</span>,
        <span class="sig-arg">opt_algorithm</span>=<span class="sig-default">'ase3'</span>,
        <span class="sig-arg">constr_tol</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">fmax</span>=<span class="sig-default">0.05</span>,
        <span class="sig-arg">cell_dynamics</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">press</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">dpress</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">cell_factor</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">cell_dofree</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">dontcalcforces</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">nosym</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">noinv</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">nosym_evc</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">no_t_rev</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">xc</span>=<span class="sig-default">'PBE'</span>,
        <span class="sig-arg">beefensemble</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">printensemble</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">psppath</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">spinpol</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">noncollinear</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">spinorbit</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">outdir</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">txt</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">calcstress</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">smearing</span>=<span class="sig-default">'fd'</span>,
        <span class="sig-arg">sigma</span>=<span class="sig-default">0.1</span>,
        <span class="sig-arg">fix_magmom</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">U</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">J</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">U_alpha</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">U_projection_type</span>=<span class="sig-default">'atomic'</span>,
        <span class="sig-arg">tot_charge</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">charge</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">tot_magnetization</span>=<span class="sig-default">-1</span>,
        <span class="sig-arg">occupations</span>=<span class="sig-default">'smearing'</span>,
        <span class="sig-arg">dipole</span>=<span class="sig-default">{'status': False}</span>,
        <span class="sig-arg">field</span>=<span class="sig-default">{'status': False}</span>,
        <span class="sig-arg">output</span>=<span class="sig-default">{'disk_io': 'default','avoidio': False,'removewf': True,'remov<code class="variable-ellipsis">...</code></span>,
        <span class="sig-arg">convergence</span>=<span class="sig-default">{'energy': 1e-6,'mixing': 0.7,'maxsteps': 100,'diag': 'david'}</span>,
        <span class="sig-arg">startingpot</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">startingwfc</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">ion_positions</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">parflags</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">onlycreatepwinp</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">single_calculator</span>=<span class="sig-default">True</span>,
        <span class="sig-arg">procrange</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">numcalcs</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">verbose</span>=<span class="sig-default">'low'</span>)</span>
    <br /><em class="fname">(Constructor)</em>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <pre class="literalblock">

    Construct an ase-espresso calculator.
    Parameters (with defaults in parentheses):
     atoms (None)
        list of atoms object to be attached to calculator
        atoms.set_calculator can be used instead
     onlycreatepwinp (None)
        if not None but 'filename', create input file 'filename' for pw.x
        but do not run pw.x
        calc.initialize(atoms) will trigger 'filename' to be written
     pw (350.0)
        plane-wave cut-off in eV
     dw (10*pw)
        charge-density cut-off in eV
     nbands (-10)
        number of bands, if negative: -n extra bands
     kpts ( (1,1,1) )
        k-point grid sub-divisions, k-point grid density,
        or explicit list of k-points
     kptshift ( (0,0,0) )
        shift of k-point grid
     mode ( 'ase3' )
        relaxation mode:
        - 'ase3': dynamic communication between Quantum Espresso and python
        - 'relax', 'scf', 'nscf': corresponding Quantum Espresso standard modes
     opt_algorithm ( 'ase3' )
        - 'ase3': ase updates coordinates during relaxation
        - 'relax' and other Quantum Espresso standard relaxation modes:
                  Quantum Espresso own algorithms for structural optimization
                  are used
        Obtaining Quantum Espresso with the ase3 relaxation extensions is
        highly recommended, since it allows for using ase's optimizers without
        loosing efficiency:
svn co --username anonymous http://qeforge.qe-forge.org/svn/q-e/branches/espresso-dynpy-beef
     fmax (0.05)
        max force limit for Espresso-internal relaxation (eV/Angstrom)
     constr_tol (None)
        constraint tolerance for Espresso-internal relaxation
     cell_dynamics (None)
        algorithm (e.g. 'BFGS') to be used for Espresso-internal
        unit-cell optimization
     press (None)
        target pressure for such an optimization
     dpress (None)
        convergence limit towards target pressure
     cell_factor (None)
        should be &gt;&gt;1 if unit-cell volume is expected to shrink a lot during
        relaxation (would be more efficient to start with a better guess)
     cell_dofree (None)
        partially fix lattice vectors
     nosym (False)
     noinv (False)
     nosym_evc (False)
     no_t_rev (False)
        turn off corresp. symmetries
     xc ('PBE')
        xc-functional to be used
     beefensemble (False)
        calculate basis energies for ensemble error estimates based on
        the BEEF-vdW functional
     printensemble (False)
        let Espresso itself calculate 2000 ensemble energies
     psppath (None)
        Directory containing the pseudo-potentials or paw-setups to be used.
        The ase-espresso interface expects all pot. files to be of the type
        element.UPF (e.g. H.UPF).
        If None, the directory pointed to be ESP_PSP_PATH is used.
     spinpol (False)
        If True, calculation is spin-polarized
     noncollinear (False)
        Non-collinear magnetism.
     spinorbit (False)
        If True, spin-orbit coupling is considered.
        Make sure to provide j-dependent pseudo-potentials in psppath
        for those elements where spin-orbit coupling is important
     outdir (None)
        directory where Espresso's output is collected,
        default: qe&lt;random&gt;
     txt (None)
        If not None, direct Espresso's output to a different file than
        outdir/log
     calcstress (False)
        If True, calculate stress
     occupations ('smearing')
        Controls how Kohn-Sham states are occupied.
        Possible values: 'smearing', 'fixed' (molecule or insulator),
        or 'tetrahedra'.
     smearing ('fd')
        method for Fermi surface smearing
        - 'fd','Fermi-Dirac': Fermi-Dirac
        - 'mv','Marzari-Vanderbilt': Marzari-Vanderbilt cold smearing
        - 'gauss','gaussian': Gaussian smearing
        - 'mp','Methfessel-Paxton': Methfessel-Paxton
     sigma (0.1)
        smearing width in eV
     tot_charge (None)
        charge the unit cell,
        +1 means 1 e missing, -1 means 1 extra e
     charge (None)
        overrides tot_charge (ase 3.7+ compatibility)
     tot_magnetization (-1)
        Fix total magnetization,
        -1 means unspecified/free,
        'hund' means Hund's rule for each atom
     fix_magmom (False)
        If True, fix total magnetization to current value.
     U (None)
        specify Hubbard U values (in eV)
        U can be list: specify U for each atom
        U can be a dictionary ( e.g. U={'Fe':3.5} )
        U values are assigned to angular momentum channels
        according to Espresso's hard-coded defaults
        (i.e. l=2 for transition metals, l=1 for oxygen, etc.)
     J (None)
        specify exchange J values (in eV)
        can be list or dictionary (see U parameter above)
     U_alpha
        U_alpha (in eV)
        can be list or dictionary (see U parameter above)
     U_projection_type ('atomic')
        type of projectors for calculating density matrices in DFT+U schemes
     dipole ( {'status':False} )
        If 'status':True, turn on dipole correction; then by default, the
        dipole correction is applied along the z-direction, and the dipole is
        put in the center of the vacuum region (taking periodic boundary
        conditions into account).
        This can be overridden with:
        - 'edir':1, 2, or 3 for x-, y-, or z-direction
        - 'emaxpos':float percentage wrt. unit cell where dip. correction
          potential will be max.
        - 'eopreg':float percentage wrt. unit cell where potential decreases
        - 'eamp':0 (by default) if non-zero overcompensate dipole: i.e. apply
          a field
     output ( {'disk_io':'default',  # how often espresso writes wavefunctions to disk
               'avoidio':False,  # will overwrite disk_io parameter if True
               'removewf':True,
               'removesave':False,
               'wf_collect':False} )
        control how much io is used by espresso;
        'removewf':True means wave functions are deleted in scratch area before
        job is done and data is copied back to submission directory
        'removesave':True means whole .save directory is deleted in scratch area
     convergence ( {'energy':1e-6,
                    'mixing':0.7,
                    'maxsteps':100,
                    'diag':'david'} )
        Electronic convergence criteria and diag. and mixing algorithms.
        Additionally, a preconditioner for the mixing algoritms can be
        specified, e.g. 'mixing_mode':'local-TF' or 'mixing_mode':'TF'.
     startingpot (None)
        By default: 'atomic' (use superposition of atomic orbitals for
        initial guess)
        'file': construct potential from charge-density.dat
        Can be used with load_chg and save_chg methods.
     startingwfc (None)
        By default: 'atomic'.
        Other options: 'atomic+random' or 'random'.
        'file': reload wave functions from other calculations.
        See load_wf and save_wf methods.
     parflags (None)
        Parallelization flags for Quantum Espresso.
        E.g. parflags='-npool 2' will distribute k-points (and spin if
        spin-polarized) over two nodes.
        

</pre>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="set"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">set</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">**kwargs</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Define settings for the Quantum Espresso calculator object after it 
  has been initialized. This is done in the following way:</p>
  <p>&gt;&gt; calc = espresso(...) &gt;&gt; atoms = set.calculator(calc) 
  &gt;&gt; calc.set(xc='BEEF')</p>
  <p>NB: No input validation is made</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="initialize"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">initialize</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">atoms</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Create the pw.inp input file and start the calculation. If 
  onlycreatepwinp is specified in calculator setup, only the input file 
  will be written for manual submission.</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="save_flev_chg"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">save_flev_chg</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">filename</span>=<span class="sig-default">'chg.tgz'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Save charge density and Fermi level. Useful for subsequent 
  bandstructure or density of states calculations.</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="load_flev_chg"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">load_flev_chg</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">filename</span>=<span class="sig-default">'efchg.tgz'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Load charge density and Fermi level. Useful for subsequent 
  bandstructure or density of states calculations.</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="relax_cell_and_atoms"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">relax_cell_and_atoms</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">cell_dynamics</span>=<span class="sig-default">'bfgs'</span>,
        <span class="sig-arg">opt_algorithm</span>=<span class="sig-default">'bfgs'</span>,
        <span class="sig-arg">cell_factor</span>=<span class="sig-default">1.2</span>,
        <span class="sig-arg">cell_dofree</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">fmax</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">press</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">dpress</span>=<span class="sig-default">None</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Simultaneously relax unit cell and atoms using Espresso's internal 
  relaxation routines. fmax,press are convergence limits and dpress is the 
  convergence criterion wrt. reaching the target pressure press 
  atoms.get_potential_energy() will yield the final energy, but to obtain 
  the structure use relaxed_atoms = calc.get_final_structure() If you want 
  to continue calculations in relax_atoms, use 
  relaxed_atoms.set_calculator(some_espresso_calculator)</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="relax_atoms"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">relax_atoms</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">opt_algorithm</span>=<span class="sig-default">'bfgs'</span>,
        <span class="sig-arg">fmax</span>=<span class="sig-default">None</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Relax atoms using Espresso's internal relaxation routines. fmax is the
  force convergence limit atoms.get_potential_energy() will yield the final
  energy, but to obtain the structure use relaxed_atoms = 
  calc.get_final_structure() If you want to continue calculations in 
  relax_atoms, use 
  relaxed_atoms.set_calculator(some_espresso_calculator)</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="calc_pdos"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">calc_pdos</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">Emin</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">Emax</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">DeltaE</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">nscf</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">tetrahedra</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">slab</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">kpts</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">kptshift</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">nbands</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">ngauss</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">sigma</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">nscf_fermilevel</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">add_higher_channels</span>=<span class="sig-default">False</span>,
        <span class="sig-arg">get_overlap_integrals</span>=<span class="sig-default">False</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <pre class="literalblock">

        Calculate (projected) density of states.
        - Emin,Emax,DeltaE define the energy window.
        - nscf=True will cause a non-selfconsistent calculation to be performed
          on top of a previous converged scf calculation, with the advantage
          that more kpts and more nbands can be defined improving the quality/
          increasing the energy range of the DOS.
        - tetrahedra=True (in addition to nscf=True) means use tetrahedron
          (i.e. smearing-free) method for DOS
        - slab=True: use triangle method insead of tetrahedron method
          (for 2D system perp. to z-direction)
        - sigma != None sets/overrides the smearing to calculate the DOS
          (also overrides tetrahedron/triangle settings)
        - get_overlap_integrals=True: also return k-point- and band-resolved
          projections (which are summed up and smeared to obtain the PDOS)

        Returns an array containing the energy window,
        the DOS over the same range,
        and the PDOS as an array (index: atom number 0..n-1) of dictionaries.
        The dictionary keys are the angular momentum channels 's','p','d'...
        (or e.g. 'p,j=0.5', 'p,j=1.5' in the case of LS-coupling).
        Each dictionary contains an array of arrays of the total and
        m-resolved PDOS over the energy window.
        In case of spin-polarization, total up is followed by total down, by
        first m with spin up, etc...

        Quantum Espresso with the tetrahedron method for PDOS can be
        obtained here:
svn co --username anonymous http://qeforge.qe-forge.org/svn/q-e/branches/espresso-dynpy-beef
        

</pre>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="calc_bandstructure"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">calc_bandstructure</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">kptpath</span>,
        <span class="sig-arg">nbands</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">atomic_projections</span>=<span class="sig-default">False</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Calculate bandstructure along kptpath (= array of k-points). If nbands
  is not None, override number of bands set in calculator. If 
  atomic_projections is True, calculate orbital character of each band at 
  each k-point.</p>
  <p>Returns an array of energies. (if spin-polarized spin is first index; 
  the next index enumerates the k-points)</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_charge_density"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_charge_density</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'both'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the charge density as a numpy array after a DFT calculation. 
  Returns (origin,cell,density).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_total_potential"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_total_potential</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'both'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the total potential as a numpy array after a DFT calculation. 
  Returns (origin,cell,potential).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_local_ionic_potential"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_local_ionic_potential</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the local ionic potential as a numpy array after a DFT 
  calculation. Returns (origin,cell,potential).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_local_dos_at_efermi"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_local_dos_at_efermi</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the local DOS at the Fermi level as a numpy array after a DFT 
  calculation. Returns (origin,cell,ldos).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_local_entropy_density"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_local_entropy_density</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the local entropy density as a numpy array after a DFT 
  calculation. Returns (origin,cell,density).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_stm_data"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_stm_data</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">bias</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains STM data as a numpy array after a DFT calculation. Returns 
  (origin,cell,stmdata).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_magnetization_density"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_magnetization_density</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the magnetization density as a numpy array after a DFT 
  calculation. Returns (origin,cell,density).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_wavefunction_density"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_wavefunction_density</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">band</span>,
        <span class="sig-arg">kpoint</span>=<span class="sig-default">0</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'up'</span>,
        <span class="sig-arg">gamma_with_sign</span>=<span class="sig-default">False</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the amplitude of a given wave function as a numpy array after 
  a DFT calculation. Returns (origin,cell,amplitude).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_electron_localization_function"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_electron_localization_function</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the ELF as a numpy array after a DFT calculation. Returns 
  (origin,cell,elf).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_density_minus_atomic"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_density_minus_atomic</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the charge density minus atomic charges as a numpy array after
  a DFT calculation. Returns (origin,cell,density).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_int_local_dos"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_int_local_dos</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'both'</span>,
        <span class="sig-arg">emin</span>=<span class="sig-default">None</span>,
        <span class="sig-arg">emax</span>=<span class="sig-default">None</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the integrated ldos as a numpy array after a DFT calculation. 
  Returns (origin,cell,ldos).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_ionic_and_hartree_potential"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_ionic_and_hartree_potential</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the sum of ionic and Hartree potential as a numpy array after 
  a DFT calculation. Returns (origin,cell,potential).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_sawtooth_potential"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_sawtooth_potential</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the saw tooth potential as a numpy array after a DFT 
  calculation. Returns (origin,cell,potential).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_noncollinear_magnetization"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_noncollinear_magnetization</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'all'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the non-collinear magnetization as a numpy array after a DFT 
  calculation. Returns (origin,cell,magnetization).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_ae_charge_density"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_ae_charge_density</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">spin</span>=<span class="sig-default">'both'</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the all-electron (PAW) charge density as a numpy array after a
  DFT calculation. Returns (origin,cell,density)</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_noncollinear_xcmag"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_noncollinear_xcmag</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the xc magnetic field for a non-collinear system as a numpy 
  array after a DFT calculation. Returns (origin,cell,field).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_reduced_density_gradient"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_reduced_density_gradient</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the reduced density gradient as a numpy array after a DFT 
  calculation. Returns (origin,cell,gradient).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="extract_middle_density_hessian_eig"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">extract_middle_density_hessian_eig</span>(<span class="sig-arg">self</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Obtains the middle Hessian eigenvalue as a numpy array after a DFT 
  calculation. Returns (origin,cell,density).</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<a name="get_work_function"></a>
<div>
<table class="details" border="1" cellpadding="3"
       cellspacing="0" width="100%" bgcolor="white">
<tr><td>
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr valign="top"><td>
  <h3 class="epydoc"><span class="sig"><span class="sig-name">get_work_function</span>(<span class="sig-arg">self</span>,
        <span class="sig-arg">pot_filename</span>=<span class="sig-default">&quot;pot.xsf&quot;</span>,
        <span class="sig-arg">edir</span>=<span class="sig-default">3</span>)</span>
  </h3>
  </td><td align="right" valign="top"
    >&nbsp;
    </td>
  </tr></table>
  
  <p>Calculates the work function of a calculation by subtracting the 
  electrostatic potential of the vacuum (from averaging the output of pp.x 
  num_plot 11 in the z direction by default) from the Fermi energy. Values 
  used for average.x come from the espresso example for work function for a
  surface</p>
  <dl class="fields">
  </dl>
</td></tr></table>
</div>
<br />