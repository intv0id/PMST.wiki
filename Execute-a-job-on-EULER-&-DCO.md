1. Make sure [all libraries dependencies are satisfied](Installing-libraries-locally)
2. Import modules


3. Instructions 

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