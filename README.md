# knn

k-nearest neighbours on the Iris dataset, written in Julia from scratch.

`knn.ipynb` — loads Iris via MLDatasets, shuffles into an 80/20 train/test
split, plots the four features with Makie, then classifies by squared
Euclidean distance with a majority vote over k = 5 neighbours. 96.7% test
accuracy, with a confusion matrix at the end.

`learnings.ipynb` — scratch notes, including the first sort-the-whole-list
version of the neighbour search.

## Running it

```julia
using Pkg; Pkg.add(["MLDatasets", "DataFrames", "GLMakie", "StatsBase"])
```

Then open the notebook with [IJulia](https://github.com/JuliaLang/IJulia).
