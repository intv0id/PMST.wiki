# Normal experiments

### Threads
From 1 to 32
-> (1 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32)

### Graphs
* USA BAY
* USA NY
* ER(50 000, 100)
* PA(50 000, 50)
* ER(10 000, 2 000)
* PA(10 000, 1 000)

### Algos
* Kruskal
* FilterKruskal
* ParallelSollinAL
* ParallelSollinFAL
* FilterSollin

# Baselines

### Threads
From 1 to 18
-> (1 2 4 6 8 10 12 14 16 18)

### Graphs
* PA(2 000, 20)
* PA(1 000, 100)

### Algos
* The list above
* BoostBoruvka
* BoostMergeLocal
* BoostBoruvkaMixedMerge
* BoostBoruvkaThenMerge

# Images

For each configuration {Normal experiment | Baseline} x {Graphe}, plot:
* Speedup of all algorithms
* Absolute runtime of all algorithms (maybe log/log)