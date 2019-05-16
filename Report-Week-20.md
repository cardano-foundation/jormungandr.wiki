## Summary

Steady progress towards our first network-less milestone, bringing refinement and the last major bits of work linked to the state tracking, and block creation/approval. The ledger is mostly complete, with a few small items to improve and refactor

## Status update 📊 

### Update proposal

* Vote is restricted to BFT nodes (even when running in genesis-praos mode)
* Delayed Application of the change to the next epoch through a simple majority process

### Time rework integration 🕐 

* Rework the API to handle multiples ticking mechanism in parallel
* Integration in the ledger/leadership
* Better handling of slotting / block dates
* Redesigned handling of cryptographic material updates

### Leadership rework
* Major rework on how we deal with consensus and epoch transition on a running basis (finalizing)
* Scheduling of leader slot election per epoch for performance and power-efficiency optimisation
* Integration of multi local leaders in the leadership evaluation for flexibility, and testing
* Linked to the time rework integration

### Security design improvement :lock:

* Start work on separating sensitive cryptographic information (e.g. secret keys) from the rest of the node
* Design taking in consideration possible hardware & SGX handling, and the information flow between different 
interfaces.

### Network :computer:

* Protocol for downloading/rejecting block from a peer announcing a block header
* Various misc improvements to primitives and management of connections

### Wallet backend integration has started 👥 

* Introducing node to wallet backend team leader: Installation and usage.
* Guided tour on format block&messages formats and REST APIs.

### Multi-signature 🔑:key:

* Initial integration in ledger of a simple protocol/native level recursive scheme

### Improvement to documentation 📖 

* Block format updates linked to other improvements and discrepancies
* documentation about update system and multi-signature
* Start of a user guide: [User Guide](https://input-output-hk.github.io/jormungandr/)

### QA

* QA and testing is still far behind, but is currently catching up, adding new test scenarios and automation in the picture 

## Next ⏭ 

* Reaching first milestone