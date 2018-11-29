## 1. Make sure [all libraries dependencies are satisfied](Installing-libraries-locally)
## 2. Compile

### EULER

``` bash
cd ~/PMST/code
cluster/eulercompile.sh
```

### DCO

First launch a bash environment
``` bash
bash
```

Then
``` bash
cd /mnt/team10/PMST/code
cmake . && make && ./clean.sh cmake
```

## 3. Execute

### EULER

``` bash
cd /mnt/team10/PMST/code
bsub < clusters/euler_submit.sh
```

You'll receive a mail when the job is finished

### DCO


``` bash
cd /mnt/team10/PMST/code
sbatch clusters/dco_submit.sh
```

## 4. Clean and get results

### EULER

``` bash
cd ~/PMST/code
./clean.sh mvlsb rmout
```

Then git commit and push. Interpret on you computer.

### DCO

> TODO