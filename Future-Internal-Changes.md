## Implemented

Each estimator should provide it's own ```average``` method that should be invoked from TVFCGs.
This is needed because some of the estimators work with imaginary numbers while others are not.


## TODO
It could be useful to provide more data from the intermediate steps of the estimators.
This could be implemented by introducing a new simple structure in the form of:

```python

class Connectivity:
    def __init__(self):
         self.ts = None
         self.avg = None
```

Each estimator then would assign each member field, as well as provide more member fields if required.

```python

conn = Connectivity(ts, avg)
conn.df = np.angle(s1 - s2)

```