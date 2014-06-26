# DistArray -- PyTrilinos communication via the DA protocol

The overall objective is to support bi-directional sharing of distributed arrays via the [distributed array protocol](http://distributed-array-protocol.readthedocs.org/en/rel-0.10.0/).

## Usecase 1: roundtrip communication with simple array

* User creates simple block-distributed one-dimensional distributed array with DistArray.  Local arrays are created and initialized on engines:

```python
c = Context()
dist = Distribution.from_shape(c, (10**6,), ('b',))
dist_arr = c.zeros(dist)
```

* User defines local function to be run on engines with local array as argument:

```python
def handoff(la):
    from PyTrilinos.Domi import from_distarray
    domi_array = from_distarray(la) # uses protocol.
    domi_array.something_interesting()
```

* User applies `handoff` function to `dist_arr` and PyTrilinos modifications are visible:

```python
c.apply(handoff, (dist_arr,))
return dist_arr.sum()  # or something else to indicate that distarray can see Domi's changes.
```