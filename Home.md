## Development tips

### Remove old files from git history

* List largest files in git history
https://stackoverflow.com/a/46085465/3362993

* Remove locally and from git history with `git filter-repo` for example:
```bash
git filter-repo --path-glob '*/pb0*.csv' --invert-paths
```

* Detect non-used functions with `pkgnet`:
```r
library(pkgnet)
result <- CreatePackageReport('odem.data')
```
