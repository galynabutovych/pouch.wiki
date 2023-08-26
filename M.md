# Convert mol files
```bash
obabel inp.xyz -O put.mol2
obabel  cl-.sdf -O cl-.lmpdat
obabel -isdf 'cl-.sdf'  -osmi
obabel --gen3D -:"C(CN(CC(=O)O)CC(=O)[O-])N(CC(=O)O)CC(=O)[O-]" -O edta2-.sdf
obabel inp.xyz -Ooutput.mol2 --partialcharges fromfile ch.txt # convert and use custom partial charges
```
(delete odd bonds and change bond count if needed)

# Print open babel supported formats
```bash
obabel -L formats
```

# Take last coordinates from Gaussian log file, make the next Gaussian input file from the log file

the same precisions as in the log file, works after both successful and failed runs.
```bash
obabel -ig16 g.log -O c.txyz
obabel -ig16 g.log -Onext.com
```

# moltemplate

```
ltemplify.py -name "EDTA2-" ligpargen_edta2-.data > edta2-.lt
```

```
moltemplate.sh  -atomstyle "full" system.lt
```

# Optimize geometry with obabel
List obabel minimize options
```bash
obabel -L minimize
```
List force fields
```bash
obminimize
```
Example: optimize some molecule(s) in water at room temperature
(take 1 molecule, put an ion very close to some atoms at the center, it moves it further away)
```bash
obabel inp.mol2 --minimize --sd --ff Ghemical --steps 200000 --noh --newton --freq 1 --epsilon 80 --rele 20 -cut --rvdw 10 --crit 1e-7 --log -O out.mol2
```
Generate a conformer
```bash
obconformer 250 100 inp.sdf > out.sdf
```

# Generate Gaussian input in Avogadro
On the toolbar: Input > Gaussian

Freq, also equilibrium geometry
![image](https://github.com/galynabutovych/pouch/assets/4228641/b9d1056b-8504-4fea-99b6-32bc27b16475)

# ASE
[ASE traj](https://wiki.fysik.dtu.dk/ase/tips.html)

[ASE and LAMMPS compiled with python interface](https://wiki.fysik.dtu.dk/ase/ase/calculators/lammps.html)
