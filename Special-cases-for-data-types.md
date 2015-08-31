Not implemented features for temporal bounds `ts` and `te`:
* Floating-point Types: `NaN` is not allowed
* `NULL` is not allowed
* `ts < te` 
* Range Types: `[ts, te)` where `[)` is the _only_ allowed range bound (=Postgres default)