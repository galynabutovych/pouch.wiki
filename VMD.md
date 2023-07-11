# LAMMPS data and trajectory files in VMD

Reguires VMD TopoTools and PBCTools plugins.
[https://sites.google.com/site/akohlmey/software/topotools/documentation](https://sites.google.com/site/akohlmey/software/topotools/documentation)
[https://www.ks.uiuc.edu/Research/vmd/plugins/topotools/](https://www.ks.uiuc.edu/Research/vmd/plugins/topotools/)
[https://www.ks.uiuc.edu/Research/vmd/plugins/pbctools/](https://www.ks.uiuc.edu/Research/vmd/plugins/pbctools/)

1. Open vmd.

2. In vmd console load lammps data file to get topology information:
`topo readlammpsdata <filename>.data`.
VMD main window will now show the contents as a molecule and a file name.

3. (Optionally) In VMD main window right-click on the file name and "Delete frames" (i.e. the only frame) to start a trajectory from frame 0.

4. In VMD main window right-click on the file name and select "Load data into Molecule". (The same can be done using menus File->New Molecule and selecting existing molecule file name.)

5. If bonds drawing is distorted by periodic boundary conditions: for all frames join remains of a broken molecule to the side of the box.
`pbc join connected -all`
Better:
```
pbc join fragment -bondlist -all
```

![A distorted drawing](https://user-images.githubusercontent.com/4228641/234215056-90af3d9c-c946-428d-8941-e03702561cdc.png)


6. (Optionally) Draw the bounding box.
`pbc box `

7. (Optionally) For AA simulations guess element by mass if there are unusual element names. Then in Representations use coloring by element.
`topo guessatom element mass`

8. In Representations choose drawing methods: Bonds, Licorice or CPK.

![image](https://user-images.githubusercontent.com/4228641/234214024-8e13c631-9659-4c24-865b-9bb21e0e7423.png)



# Custom unusual selection in VMD from MDAnalysis

https://docs.mdanalysis.org/stable/documentation_pages/selections_modules.html#single-atomgroup 
