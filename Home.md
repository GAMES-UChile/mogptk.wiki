# Cited by
- [SAMBA: Safe Model-Based & Active Reinforcement Learning](https://arxiv.org/abs/2006.09436), uses the multi-output GPs of MOGPTK and used GPyTorch for training (why?).
- [Subnational Sustainable Development: The Role of Vertical Intergovernmental Transfers in Reaching Multidimensional Goals](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3837492), uses MOGPTK to imputate missing data and additionally employs data variation normalization to prevent big fluctuations in predictions.
- [How Does Government Expenditure Impact Sustainable Development? Studying the Multidimensional Link between Budgets and Development Gaps](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3800218), uses MOGPTK for data imputation (but mention that the toolkit uses neural networks, which is not so).
- [Federated Estimation of Causal Effects from Observational Data](https://arxiv.org/abs/2106.00456), mentions our paper in relation to federated learning.
- [Multi-output Gaussian process prediction for computationally expensive problems with multiple levels of fidelity](https://www.sciencedirect.com/science/article/pii/S0950705121004147?casa_token=9CDCb7EpGKUAAAAA:nn6LhsAIYn0b5o9JkRJgz4GlPY4pAYeKz-Xchf-1yxJ5czbLLw7jaBQRF3IXtcs6M1fUYkT0aEI), refers to our paper for more information about MOGPs

# Roadmap
Requested by users:
- Multi-input example notebook
- Multi-input plotting functionality, including 2D plots or 1D plots by fixing one dimension
- Improving performance and memory usage for our models, locate bottlenecks, and test high dimensional / large data sets. How does MOGPTK scale? (https://github.com/GAMES-UChile/mogptk/issues/#17, https://github.com/GAMES-UChile/mogptk/issues/#29)

Possible extensions:
- Variational GPs (https://github.com/GAMES-UChile/mogptk/issues/#3)
- Sparse GPs (https://github.com/GAMES-UChile/mogptk/issues/#3)
- Warped GPs (https://github.com/GAMES-UChile/mogptk/issues/#1)
- Sinc and other kernels
- Improve stability and performance of BNSE estimation (https://github.com/GAMES-UChile/mogptk/issues/#19)
- Different likelihood per channel (https://github.com/GAMES-UChile/mogptk/issues/#11)