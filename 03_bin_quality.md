BBD Metagenome: Bin Quality
================
Mackenzie Caffo
7/12/2026

Completeness and contamination of each bin, estimated with CheckM, and
selection of the most complete bins for further analysis. Commands for
this step were run in `checkm/`.

## Step 4

My own data did not fully load, so I have inputed the pre-made data

``` bash
cd ~/bbd-metagenome/flye
ln -s /pvol/data/mg/bbd/flye/bbd .

cd ../metabat
ln -s /pvol/data/mg/bbd/metabat/bins_bbd .

cd ../checkm
cp /pvol/data/mg/bbd/checkm/checkm_results_bbd.txt .

cd ..
```

I looked at the top of the results table to see the Marker lineage
assigned to each bin.

``` bash
cd ~/bbd-metagenome/checkm
```

``` bash
head checkm_results_bbd.txt 
```

``` bash
head -n 20 checkm_results_bbd.txt 
```

The most complete bins have a specific marker lineage (e.g. \[family or
class level\]), while lower down the lineage becomes very broad
(`k_Bacteria`), which means CheckM could not place those bins more
precisely.

I wanted to focus on the most complete bins, because they are likely to
be the most abundant and best assembled members of the community and
will contain most of the useful functional information. I kept bins with
completeness above 15% (column 13).

``` bash
cat checkm_results_bbd.txt | awk '$13>15'
```

``` bash
cat checkm_results_bbd.txt | awk '$13>15{print $1}'
```

``` bash
cat checkm_results_bbd.txt | awk '$13>15{print $1}' > bbd_topbins.txt
```
