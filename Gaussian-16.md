[Geometry Optimization](https://www.cup.uni-muenchen.de/ch/compchem/geom/basic.html)

[Gaussian man](https://gaussian.com/opt/)

Partial opt [blog](https://kyrylch.uk/?p=65) [blog](https://joaquinbarroso.com/2015/11/09/partial-optimizations-with-gaussian09/)

[pop](https://gaussian.com/population/)

[DFT](https://gaussian.com/dft/)

```bash
obabel -ipdb f.pdb -Of.com
```

# Avogadro
Open the log file in Avogadro:
```bash
mv f.log f.g16
readlink -f f.g16
avogadro <full path to the .g16 file>
avogadro `readlink -f f.g16`
```
Generate input: Input->Gaussian

# Checkpoint
In .com file to let it make a checkpoint file
```
%Chk=name.chk
```
Convert .chk file into fchk
```
formchk -3 edtahg.chk edtahg.fchk
```

# HOMO, LUMO
[HOMO, LUMO](https://answers.illinois.edu/scs/page.php?id=103204)

# Analyze Gaussian results
Apart from GaussView, open babel can also generate some useful information:
* Visualize partial charges in pymol after taking them from the log file (mol2 format stores charge information):
```bash
obabel -ig16 f.log -Of.mol2
pymol f.mol2
```
* Generate text reports with total, partial charges, atom indices, interatomic distances, bonds, angles:
```bash
obabel -ig16 f.log -Of.report
obabel -ig16 f.log -Of.molreport
```