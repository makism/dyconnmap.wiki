After lots of changes, iterations and thought, the API has been finalized to be as demonstrated in the following example:

### Methods
```python
from dyfunconn.fc import plv_within

fb = [1.0, 4.0]
fs = 128

ts, avg = plv_within(data, fb, fs)
```

***

The object oriented approach is mainly used internally in order to implement the TVFCGs.
### Objects
```python
from dyfunconn import tvfcg
from dyfunconn.fc import PLI

fb = [1.0, 4.0]
fs = 128
pairs = None
n_jobs = 1
cc = 2.0
step = 5

pli = PLI(fb, fs, pairs)
fcgs = tvfcg(data, pli, fb, fs, cc, step)
```