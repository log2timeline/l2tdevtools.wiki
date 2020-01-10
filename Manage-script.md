# Introduction

`manage.py` is a Python script to ease managing plaso and dfVFS dependencies in l2tbinaries, GIFT PPA, GIFT COPR and PyPI.

# Running the script

```
PYTHONPATH=. ./tools/manage.py --build-directory ../l2tbuilds/srpm/ copr-diff-testing
```

```
Difference between: ../l2tbuilds/srpm/ and COPR project: testing

New packages:
  asn1crypto
  cffi
  cryptography
  enum34
  ipaddress

New versions:
  lz4
```