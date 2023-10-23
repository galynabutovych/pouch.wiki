### create many molecules using a template file [molecule command](https://docs.lammps.org/molecule.html)

Template file: [SPCE](https://docs.lammps.org/Howto_spc.html) with [shake](https://docs.lammps.org/fix_shake.html) constraints to make it rigid.

[AMBER SPCE link1](http://archive.ambermd.org/201202/0277.html),[AMBER link2](https://github.com/shirtsgroup/InterMol/issues/364)

Assigning a temperature via the create style to a system with [rigid bodies](https://docs.lammps.org/fix_rigid.html) or [SHAKE constraints](https://docs.lammps.org/fix_shake.html).

[minimize restrictions (no shake)](https://docs.lammps.org/minimize.html#restrictions)

https://www.researchgate.net/post/Bond-atoms-missing-on-proc-0-at-step-65-and-Out-of-range-atoms-cannot-compute-pppm

https://www.researchgate.net/post/Bond-atoms-missing-on-proc-0-at-step-65-and-Out-of-range-atoms-cannot-compute-pppm

[LAMMPS howto](https://bioweb.pasteur.fr/docs/modules/lammps/19Sep13/Section_howto.html#howto_9)

```bash
delete_atoms overlap 0.1 all all mol yes
reset_timestep 0
hermo_modify lost warn
```