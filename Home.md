RユーザーのためのJulia100問100答
http://bicycle1885.hatenablog.com/entry/2016/12/13/205646

# Coding memo

## Pkg

using Pkg
Pkg.add("hoge")

## DataFrames

x = DataFrame(a = 1:5, b = 1:5)

## matrix

### Create
x = reshape(1:10, 2, 5)

### Calc

rowSums: `sum(x, dims = 2)`

## Random numbers

### Uniform
rand(Uniform(0, 1), N)

https://stats.biopapyrus.jp/julia/distributions.html

# Package development

## Pkg.Templates.jl

https://github.com/invenia/PkgTemplates.jl

