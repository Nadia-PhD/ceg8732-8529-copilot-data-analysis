# Eight checks before you trust a result

1. **Row counts**: printed before and after every filter, merge or drop.
2. **Units**: stated in column names and labels; conversions done the right way.
3. **Ranges**: values are physically plausible (no negative flow, no 5,000 MPa concrete).
4. **Aggregation**: sum volumes and totals, average rates and levels; never average ratios of different sizes.
5. **Space**: CRS printed; distances, areas and buffers in metres.
6. **Time and groups**: no random split of a time series; keep repeated measurements of the same item together; scale after splitting.
7. **Spot check**: one value checked by hand.
8. **Claims**: every statement is backed by a printed number.
