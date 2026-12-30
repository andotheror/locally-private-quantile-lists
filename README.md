# From One Quantile to All Thresholds under Local Privacy

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/locally-private-quantile-lists.html) | [DOI](https://doi.org/10.5281/zenodo.25775756)

What is the cost of estimating a specific list of quantiles when each user sends a locally private bit?

The answer depends on how many requested ranks remain distinguishable at the desired error ε. For an ordered domain of size m, let H = log(2m) and J = log(2 min{q,m,1/ε}), where q counts separated nontrivial requests. For privacy budget α ≤ 1 and constant confidence, fixed channels require order H²J/(αε)² users, while interaction reduces the order to (H + J³)/(αε)². The bounds apply to both empirical and population ranks, including distributions with atoms. A noisy tree search separates branch selection from rank estimation to limit accumulated error.

Keywords: local differential privacy, quantile estimation, empirical rank, median, threshold release
