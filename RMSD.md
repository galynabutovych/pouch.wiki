# RMSD
Calculate RMSD between 2 similar molecules:
```bash
obrms -m m1.xyz em2.xyz
```

Or python lib
```bash
python -m spyrmsd -m -n --hydrogens 1.xyz 2.xyz

python -m spyrmsd -h
usage: python -m spyrmsd [-h] [-m] [-c] [--hydrogens] [-n] reference molecules [molecules ...]

Symmetry-corrected RMSD calculations in Python.

positional arguments:
  reference       Reference file
  molecules       Input file(s)

options:
  -h, --help      show this help message and exit
  -m, --minimize  Minimize (fit)
  -c, --center    Center molecules at origin
  --hydrogens     Keep hydrogen atoms
  -n, --nosymm    No graph isomorphism

```
```python
from spyrmsd import rmsd
```


# Clustering
```
vmd > atomselect top "residue 0 and not type 85 and not type 740 and not type 739"
atomselect776308
```

Find 5 clusters by RMSD
```
measure cluster atomselect776308 num 5 distfunc rmsd first 1 selupdate true
```
The result is 6 sets of frame numbers: 5 clusters with similar RMSD inside the cluster and the last set - the frames which don't belong to the clusters
```
{186 162 163 174 175 176 178 179 180 181 182 184 185 187 188 189 190 192 193} {33 16 17 23 24 25 26 27 29 30 31 32 34 35} {75 64 67 69 70 71 72 73 74 76 77 78 79 80} {201 197 198 199 200 202 203 204 205 207 208 209 214 215} {7 1 2 3 4 5 6 8 9 10 11 12 13} {14 15 18 19 20 21 22 28 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 65 66 68 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 164 165 166 167 168 169 170 171 172 173 177 183 191 194 195 196 206 210 211 212 213 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255 256 257 258 259 260 261 262 263 264 265}
```
E.g. the first cluster
![image](https://github.com/galynabutovych/pouch/assets/4228641/45790caa-8a1c-4add-989d-43364fd59e91)
![image](https://github.com/galynabutovych/pouch/assets/4228641/53f145d4-2a5e-4e52-b76b-4b220b677802)


And the second cluster
![image](https://github.com/galynabutovych/pouch/assets/4228641/6d76a68e-07ce-48ee-b87e-2792fa1da232)
![image](https://github.com/galynabutovych/pouch/assets/4228641/d56584d2-d2f7-4246-8f53-99c4f9070d1a)

Different criteria for clustering (rgyrd, fitrmsd):
```
measure cluster atomselect776308 num 5 distfunc rgyrd first 1 selupdate true
measure cluster atomselect776308 num 5 distfunc fitrmsd first 1 selupdate true
```



