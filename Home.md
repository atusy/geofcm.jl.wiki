Welcome to the geofcm.jl wiki!

# Pkg

using Pkg
Pkg.add("hoge")

# DataFrames

x = DataFrame(a = 1:5, b = 1:5)

# matrix

x = reshape(1:10, 2, 5)

# Random numbers

## Uniform
rand(Uniform(0, 1), N)

https://stats.biopapyrus.jp/julia/distributions.html
