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
