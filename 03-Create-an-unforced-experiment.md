1. Get the source code modifications
```
cp $REPO/SRC/NEMO/MY_SRC_FORCED/* $CDIR/MY_SRC/.
```
2. Recompile
3. Get the namelist
```
cd $CDIR
mkdir EXP_unforced
cp $REPO/NAMELISTS/UNFORCED/namelist_cfg $CDIR/EXP_unforced
```
4. Run the experiment
```
sbatch runscript.slurm
```
