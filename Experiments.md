# Experiments

## Available graphs
``` bash
--Erdos-Renyi-graph 1000
--Erdos-Renyi-graph 10000
--Erdos-Renyi-graph 100000
--Erdos-Renyi-graph 1000000
--USA-graph NY d
--USA-graph COL d
--USA-graph NE d
--PA-graph 10000 50
--PA-graph 100000 50
```

## Avalable algorithms

### Slow
"ParallelSollinEL" "ParallelSollinAL" "ParallelSollinFAL" "Sollin" 
### Fast
"FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"

## Experiment list

### Exp1

```
--Erdos-Renyi-graph 1000
--Erdos-Renyi-graph 10000
--Erdos-Renyi-graph 100000
```
1.1 Slow algorithms

1.2 Fast algorithms

3 runs ; 10 times ; 2 clusters

### Exp2

```
--USA-graph NY d
--USA-graph COL d
```

2.1 Slow algorithms

2.2 Fast algorithms

5 runs ; 1 time ; 2 clusters

### Exp3

```
--PA-graph 10000 50
--PA-graph 100000 50
```

2.1 Slow algorithms

2.2 Fast algorithms

3 runs ; 10 times ; 2 clusters

### Exp4

```
--USA-graph NE d
```

4. Fast algorithms

5 runs ; 1 time ; 1 cluster


## Exp5

```
--Erdos-Renyi-graph 1000000
```

5. Fast algorithms

3 runs ; 5 times ; 1 cluster




## Clusters allocation

### Clément

1. Exp4
2. Exp3.1
3. Exp3.2

### Thibault

1. Exp5
2. Exp3.2
3. Exp3.1

### Raphaël

1. Exp1.1
2. Exp1.2 
3. Exp2.2
3. Exp2.1

### Thomas

1. Exp2.1
2. Exp1.1
3. Exp2.2
4. Exp1.2
