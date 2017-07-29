Progress report on implementing the Microstates framework.

| Method                     | Module      | Status  |
|----------------------------|-------------|:-------:|
| Global Dissimilarity Index | gdi         | ✓       |
| Global Explained Variance  | gev         |         |
| Global Field Power         | gfp         | ✓       |
| Global Map Dissimilarity   | gmd         |         |
| Microstates                | microstates | ✓       |
| Clustering                 | ms_cluster  |         |
<br/>
<br/>
Notes
- - - -
1. In our implementation, we use only GFP and GDI. For clustering we use K-Means. We should provide the Spatial clustering algorithm proposed in the original paper as a comparison also.
2. We use the code from xiaoshanhuang' [repo](https://github.com/xiaoshanhuang/hxs_matlab) as a reference; but some parts can be definitely modified. 