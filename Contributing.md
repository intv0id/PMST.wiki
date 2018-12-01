# Informations on code and project architecture

## Cluster pre

## Compiling

``` bash
cd code   
cmake -DBUILD\_TDEBUG=ON/OFF .
make  
./bin/exec  
```

## Writing Debug Code

``` C++
#ifdef DEBUG  
cout << x << endl;  
#endif 
```

## Cleaning folders

``` bash
cd code && ./clean.sh [cmake|rmout|rmlsb|mvlsb]
```