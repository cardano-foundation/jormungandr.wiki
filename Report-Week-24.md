# Summary

# Completed :100:

* fixed fee miscalculation in the ledger
* remove enforcement of number of input/output in the ledger.
  fees enforce this aspect already if they are non-0.
* fixed epoch leadership miscalculation that would cause a panic
  in the leadership thread
* Added a bootstrap script for creation of the genesis / BFT
  initial state with configurable options
* Shell script to deal with the faucet and certificate
* Add Dockerfile

# In-Progress / Pending :construction:

* more property tests on the ledger
