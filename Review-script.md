# Introduction

`review.py` is a Python script to ease plaso and dfVFS [code reviews](https://github.com/log2timeline/l2tdocs/blob/master/process/Code%20review%20process.asciidoc)

Also see: [Code Review](https://github.com/log2timeline/plaso/wiki/Codereview)

Under the hood `review.py` uses `upload.py` from the [Rietveld codereview project](https://github.com/rietveld-codereview/rietveld) to interact with [Rietveld codereview](https://codereview.appspot.com).

The `BROWSER` environment variable can be used to have the `review.py` script use an alternate browser than the default e.g.
```
BROWSER=firefox ./utils/review.py
```