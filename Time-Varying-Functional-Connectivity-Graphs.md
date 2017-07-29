This module provides two different approches in calculating the Time-Varying Functional Connectivity Graphs (TVFCGs).

1. The most common and straight-forward usage, is in combination with an estimator object. In this approach, first the given are preprocessed by the estimator and then, the functional connectivity graph (FCG) is computed in each sliding window.

2. The other approach, is to compute the functional connectivity timeseries first and then use the function `tvfcg_ts` to compute the average FCG across each sliding window.