# Informations on code and project architecture

## Cluster pre

## Compiling

``` bash
cd code   
cmake -DBUILD\_TDEBUG=ON/OFF  
make  
./bin/exec  
```
### Required modules (EULER)

``` bash
module load new gcc/5.2.0 open_mpi/1.6.5 cmake/3.11.4 boost/1.62.0 
```

## Writing Debug Code

``` C++
#ifdef DEBUG  
cout << x << endl;  
#endif 
```

## Cleaning folders

``` bash
cd code && ./clean.sh [cmake|measures]
```