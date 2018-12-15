# Experiments

## Available graphs

--Erdos-Renyi-graph 1000
--Erdos-Renyi-graph 10000
--Erdos-Renyi-graph 100000
--Erdos-Renyi-graph 1000000
--USA-graph NY d
--USA-graph COL d
--USA-graph NE d
--PA-graph 10000 50
--PA-graph 100000 50

## Avalable algorithms

"ParallelSollinEL" "ParallelSollinAL" "ParallelSollinFAL" "Sollin" "FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"

## Experiment list

### Exp1

```
--Erdos-Renyi-graph 1000
--Erdos-Renyi-graph 10000
--Erdos-Renyi-graph 100000

"ParallelSollinEL" "ParallelSollinAL" "ParallelSollinFAL" "Sollin" "FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"
```

3 runs ; 10 times ; 2 clusters


### Exp2

```
--USA-graph NY d
--USA-graph COL d

"ParallelSollinEL" "ParallelSollinAL" "ParallelSollinFAL" "Sollin" "FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"
```

5 runs ; 1 time ; 2 clusters

### Exp3

```
--PA-graph 10000 50
--PA-graph 100000 50

"ParallelSollinEL" "ParallelSollinAL" "ParallelSollinFAL" "Sollin" "FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"
```

3 runs ; 10 times ; 2 clusters

### Exp4

```
--USA-graph NE d

"FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"
```

5 runs ; 1 time ; 1 cluster


## Exp5

```
--Erdos-Renyi-graph 1000000

"FilterKruskal" "Kruskal" "BoostKruskal" "FilterSollin"
```

3 runs ; 5 times ; 1 cluster




## Clusters allocation

### Clément

1. Exp4
2. Exp3

### Thibault

1. Exp5
2. Exp3

### Raphaël

1. Exp1
2. Exp2

### Thomas

1. Exp2
2. Exp1
