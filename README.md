# From One Quantile to All Thresholds under Local Privacy

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/locally-private-quantile-lists.html) | [DOI](https://doi.org/10.5281/zenodo.25775756) | [alphaXiv](https://www.alphaxiv.org/abs/2701.quantile-thresholds-local-privacy)

We determine the price of asking for many quantiles under local differential privacy. Each user has one value from an ordered domain of size $m$. For rank error $\varepsilon$, privacy budget $\alpha\le1$ and constant confidence, put $H=\log(2m)$ and $J=\log(2\min\{q,m,1/\varepsilon\})$. Here $q$ is the packing number of the requested levels at scale $\varepsilon$, after removing trivial endpoints. For $q\ge1$ the sample complexity of this particular list is of order $H^2J/(\alpha\varepsilon)^2$ with fixed channels and $(H+J^3)/(\alpha\varepsilon)^2$ with interaction. Both upper bounds use one bit per user. These results hold for population and empirical ranks. They give the exact noninteractive rate for a single median and close a logarithmic gap for simultaneous release of all thresholds at fixed accuracy. The noninteractive decoder follows a noisy path using independent reports for choosing a branch and updating its rank. The interactive algorithm compresses the partition after each search so that it needs to recalibrate only a short list of endpoints.

Research question: How expensive is simultaneous estimation of many quantiles under local differential privacy (LDP)? The relevant count is the number of well-separated requested levels after removing trivial endpoints.

Keywords: local differential privacy, quantile estimation, empirical rank, median, threshold release
