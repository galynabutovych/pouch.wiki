1. Generate system.data with simple geometry using moltemplate.
2. Open system.data in vmd, make a selection of a molecule (or a complex) and save coordinates to .pdb file.
In case of a complex of e.g. a molecule and some ions - the ions should be bonded properly in the .pdb file and also be close to the bond neighbours, move them manually in avogadro if needed.
3. Use openbabel to generate conformations of the saved molecule.
```bash
obabel lmp.pdb --conformer --nconf 30 --sd --ff GAFF --steps 200000 --noh  --freq 1 --epsilon 80 --rele 20 -cut --rvdw 10 --crit 1e-7 --log -O c.pdb --writeconformers
```
Help:
```bash
obabel -L confab
obabel -L conformers
...
```
4. View the conformations in pymol: on the right-hand-side de-select "all" and select the conformations one by one. Copy the coordinates of the needed generated conformation and put them to the Atoms section of system.data instead of the old coordinates. [Save the needed conformation to a file.](https://github.com/galynabutovych/pouch/wiki/pymol#take-single-molecule-to-a-file-from-multi-molecule-pdb).
Note: vmd, openbabel, and pymol seem not to reorder the atoms, but the order should be checked.