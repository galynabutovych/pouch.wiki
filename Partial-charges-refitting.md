# OPLS-AA
Question: [Is it correct to re-evaluate and use the charges obtained by GAMESS calculations as a substitute to OPLS-AA force-field non-bonded parameters ?](https://www.researchgate.net/post/Is-it-correct-to-re-evaluate-and-use-the-charges-obtained-by-GAMESS-calculations-as-a-substitute-to-OPLS-AA-force-field-non-bonded-parameters)
Question: [question about charge fitting method and FF compatibility](https://www.charmm.org/ubbthreads/ubbthreads.php?ubb=showflat&Number=31031)

## From what people are doing:

QM; charge derivation methods CM1A,13 CM3P,14 CM5,15 AM1-BCC with OPLS and then scale charges - but for neutral molecules. (10.1021/acs.jpcb.7b00272)

QM/DFT in implicit solvent instead of charge scaling for non-neutral molecules?

RESP fitting with OPLS - [10.3390/polym13071131](https://doi.org/10.3390/polym13071131)

Averaging charges over conformations of a molecule, or for fragments in different molecules, checking energies

From 10.1002/qua.22967

```Molecular mechanics (MM) methods have become an important complement to experiments for the study of biochemical systems. Such methods are based upon an empirical force field, with parameters derived either from experiments or quantum mechanical (QM) calculations. One of the most important and critical part of the force field is the treatment of electrostatic interactions. In most force fields designed for simulations of macromolecules, electrostatics are treated by Coulomb interactions between partial point charges, located at the position of each atom. Naturally, the quality of the charges will strongly affect the performance of the force field.1,2 One of the most common methods to obtain such atomic charges is to fit them to the electrostatic potential (ESP), calculated at a large number of points around the molecule with QM methods.3,4,5 However, there are two problems with such charges. First, charges on atoms that are buried by the other atoms are poorly determined, meaning that they may become unphysically large and that different charges may give fits of a similar quality.34,1 Second, it is well-known that ESP charges depend quite strongly on the conformation of the molecule.6,7,8,9,10 Several methods have been suggested to cure these problems, e.g. by fixing some charges,11 fitting to several conformations simultaneously,12,13 fitting to the ESP of one conformation with restraints to the dipole moment of another molecule,2 restraining the charges towards zero,50,14 (or to Mulliken or other less conformational-dependent charges15,16), or averaging the charges obtained for different conformations.17 Alternative methods to determine geometry-dependent charges, not based on ESP fits, also exist.18,19 However, the only method that has been extensively employed in general-purpose macromolecular force field is the restrained ESP (RESP) method.50 This method restrains the charges toward zero, employing a hyperbolic restraint. RESP is the standard method to obtain charges in the Amber force-field family, typically using two conformations for each residue in the fitting procedure.20```


### R.E.D.

From [R.E.D.](https://upjv.q4md-forcefieldtools.org/Tutorial/Tutorial-1.php)

```
The charge values computed by R.E.D. can be used not only by one force field, but by any force fields (for examples by AMBER, CHARMM, OPLS and GLYCAM force fields), while specific molecular mechanics programs can be used to assign its own atom types, accordingly. 
```

[APPROACH COMPATIBLE WITH OPLS](https://upjv.q4md-forcefieldtools.org/Tutorial/Tutorial-4-demo6.pdf) 10.1002/(SICI)1096-987X(19990415)20%3A5<483%3A%3AAID-JCC2>3.0.CO%3B2-4

[RESP-O1 - for OPLS, available only on their server, not in the local version](https://upjv.q4md-forcefieldtools.org/REDServer-Development/Documentation/Charge-models.php)