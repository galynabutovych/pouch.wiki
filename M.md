# Convert mol files
```bash
obabel inp.xyz -O put.mol2
obabel  cl-.sdf -O cl-.lmpdat
obabel -isdf 'cl-.sdf'  -osmi
```
(delete odd bonds and change bond count if needed)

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

```bash
obabel inp.mol2 --minimize --sd --ff Ghemical --steps 200000 --noh --newton --freq 1 --epsilon 80 --rele 20 -cut --rvdw 10 --crit 1e-7 --log -O out.mol2
```
Generate a conformer
```bash
obconformer 250 100 inp.sdf > out.sdf
```