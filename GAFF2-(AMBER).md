# Install conda
```bash
https://docs.anaconda.com/free/miniconda/
```

# Install Amber tools:
```bash
#https://ambermd.org/GetAmber.php#ambertools
conda create --name AmberTools23
conda init bash
conda activate AmberTools23
conda install -c conda-forge ambertools=23
```

Every time before using Amber:
```bash
conda activate AmberTools23
```

# Get GAFF2 FF atom types for a molecule:

~/.conda/envs/AmberTools23/bin/atomtype

```bash
atomtype -p gaff2 -a 1 -f mol2 -i file.mol2 -o file.ac
```

The last column in file.ac - atom types, according to doi/10.1002/jcc.20035.

Or with charge calculation [example from Internet](https://docs.bioexcel.eu/2020_06_09_online_ambertools4cp2k/04-parameters/index.html):
```bash
antechamber -i i.mol2 -fi mol2 -o o.mol2 -fo mol2 -c bcc -nc 0 -rn NAME -at gaff2
parmchk2 -i GWS.mol2 -f mol2 -o GWS.frcmod -s gaff2
```

# Get Lennard-Jones parameters for metal ions in water solution
The parameters depend on water model.
Here are ready parameters per ion and water model: [AmberModels_ions](https://ambermd.org/AmberModels_ions.php)

~/.conda/envs/AmberTools23/dat/leap/parm/frcmod.ions234lm_1264_spce
```bash
locate frcmod.ions234lm_1264_spce
```
In the NONBON section of this file the first column is an ion, the second c2 = r_min/2 (half of the distance between 2 atoms when LJ potential reaches its minimum, A) and the third column c3 is epsilon (the corresponding well depth at this minimum, kcal/mol).

See "Systematic Parametrization of Divalent Metal Ions for the OPC3, OPC, TIP3P-FB, and TIP4P-FB Water Models" ([10.1021/acs.jctc.0c00194](https://doi.org/10.1021%2Facs.jctc.0c00194)).
>
 ```
 Hg2+ 200.59
 NONBON
 Hg2+  1.641  0.10128575    12-6-4 set for SPC\E water from Li and Merz, JCTC, 2014, 10, 289
```

Sigma (distance at when LJ potential is 0) is c2*2./pow(2.,1./6.). Sigma(Hg2+) = 2.9239295929365934

Epsilon and sigma are the first 2 parameters (after 2 atom types) of [pair_coeff](https://docs.lammps.org/pair_coeff.html), for real units the units are also A and kcal/mol.


***

May also try to run the calculations for the nonbonded parameters, but I didn't finish. (Use [numpy.around](https://numpy.org/doc/stable/reference/generated/numpy.around.html#numpy.around) instead of round in case of the corresponding error)

Ion-oxygen distance is used as a target - of the first shell around ion ([10.1107/S2052252520005928](https://doi.org/10.1107%2FS2052252520005928), 10.1088/1742-6596/1156/1/012012) or hydration free energy can be used as a target ([10.1021/acs.jpca.9b05140](https://doi.org/10.1021/acs.jpca.9b05140)).

[AMBER man](https://ambermd.org/doc12/Amber23.pdf)
```bash
IPMach.py -i hg.inp
```
hg.inp should be something like this (need to add more variables from publications)
```bash
resname HG
atname HG
element Hg
attype Hg2+
attype 2
charge 2
iod 2.429
iod_tol 0.249
hfe -420.36896
tisteps 2
watermodel spce
```


***

For bonded parameters with metal ions can look at MCPB.py (https://ambermd.org/tutorials/advanced/tutorial20/).

# Water

frcmod.spce [AMBER man](https://ambermd.org/doc12/Amber23.pdf)