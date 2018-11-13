## 1. Make sure [all libraries dependencies are satisfied](Installing-libraries-locally)
## 2. Import modules (EULER only)

``` bash
module load new gcc/5.2.0 open_mpi/1.6.5 cmake/3.11.4 boost/1.62.0 
```

## 3. Instructions 

  * EULER

``` bash
cd ~/PMST/code

# Compile executable & submit job
cmake . && make
bsub < clusters/euler_submit.sh
```

  * DCO

``` bash
cd ~/PMST/code

# Compile executable & submit job
cmake . && make
sbatch clusters/dco_submit.sh
```