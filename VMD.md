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

```
pbc join connected -all
pbc join fragment -bondlist -all
```

![A distorted drawing](https://user-images.githubusercontent.com/4228641/234215056-90af3d9c-c946-428d-8941-e03702561cdc.png)


6. Draw the bounding box. And remove it.
```
pbc box -center bb
pbc box -off
```

7. (Optionally) For AA simulations guess element by mass if there are unusual element names. Then in Representations use coloring by element.
`topo guessatom element mass`

8. In Representations choose drawing methods: Bonds, Licorice or CPK.

![image](https://user-images.githubusercontent.com/4228641/234214024-8e13c631-9659-4c24-865b-9bb21e0e7423.png)



# Custom unusual selection in VMD from MDAnalysis

https://docs.mdanalysis.org/stable/documentation_pages/selections_modules.html#single-atomgroup 

# Visualize charges
```
set sel [atomselect top "residue 0"]
set offset {0.5 0.5 0.5}
foreach pos [$sel get {x y z}] q [$sel get charge] {
  set txt "  $q"
  draw text $pos $txt
}
```
Using labels:
```
set sel [atomselect top "residue 0"]
set i 0
set mid [$sel molid]
foreach aid [$sel get index] {
? label add Atoms [$sel molid]/$aid
label textformat Atoms $i %q
incr i
? }

set i 0
vmd > foreach aid [$sel get index] {
label textformat Atoms $i %q
? }

```
Label text formats:
```
// '%a' atom name 
// '%d' resid 
// '%i' atom index (0-based) 
// '%1i' atom index (1-based) 
// '%e' atomic element 
// '%b' beta 
// '%c' chain 
// '%C' conformation 
// '%f' user-applied force 
// '%F' current trajectory frame 
// '%m' mass 
// '%n' molecule index 
// '%N' molecule name 
// '%o' occupancy 
// '%p' atom periodic element number 
// '%q' atom charge 
// '%R' resname in upper-case 
// '%1R' 1-char resname in upper-case 
// '%r' resname in camel case 
// '%s' segname 
// '%t' atom type 
// '%T' physical time 
// '%x', '%y', '%z' 
 ```


(lassign [$sel get {x y z}] coord)

[draw command](https://www.ks.uiuc.edu/Research/vmd/current/ug/node127.html)

[graphics command](https://www.ks.uiuc.edu/Research/vmd/vmd-1.9.1/ug/node128.html)

```bash
draw sphere { 0 0 0 } radius 11
draw text [measure center atomselect46996 ] 'C'
```


[useful VMD scripts](https://www.ks.uiuc.edu/Research/vmd/vmd-1.7.1/ug/node182.html)

[VMD tutorial](https://www.ks.uiuc.edu/Training/Tutorials/science/membrane/mem-tutorial.pdf)

# Save coordinates from VMD frames
File -> Save Coordinates

# Measure bond distances between 2 atoms for all frames (using atom ids)
```bash
measure bond {77 88} frame all
```

# Show atoms around another atom(s)
```bash
(type 907 or type 908) and within 3 of element Hg
```
