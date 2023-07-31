[Geometry Optimization](https://www.cup.uni-muenchen.de/ch/compchem/geom/basic.html)

[Gaussian man](https://gaussian.com/opt/)

Partial opt [blog](https://kyrylch.uk/?p=65) [blog](https://joaquinbarroso.com/2015/11/09/partial-optimizations-with-gaussian09/)

[pop](https://gaussian.com/population/)

[DFT](https://gaussian.com/dft/)

# Avogadro
Open the log file in Avogadro:
```bash
mv f.log f.g16
readlink -f f.g16
avogadro <full path to the .g16 file>
avogadro `readlink -f f.g16`
```
Generate input: Input->Gaussian