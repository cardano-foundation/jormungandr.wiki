# Summary

First delivery of the self-node :rocket:

Further progress on the main tasks, although we re-prioritize the expected features
to include less and instead prioritize tasks related to a working self-node and
its delivery.

# Completed :100:

## Secure enclave integration

Integrated the secure enclave, mostly as placeholder to the internal interfaces.
Further separation requires a re-organisation of duties of the leadership / leader
tasks, which is pending.

## fragment pool handling

The first version of the fragment pool is now available, which allow specially
better tracking of the lifetime of a fragment, specially to know what fragment
(certificate, transaction, ..) has been accepted, rejected (and specially for
which reason). This is particularly useful to improve the reliability to our
integration tests, but will be useful for wallet clients to be able
to report status of submitted fragments.

## improvement of logging flexibility of output and format

Improve our logging flexibilities on the output (stdout, systemd, syslog) and
the format used (plain, json), allowing different axis of combinaisons.

## public key handling overhaul

Better UX for public key handling; The cryptographic infrastructure was
assuming bijection between secret and public types, which made handling the
normal ed25519 and extended ed25519 tweaks. The infrastructure is now
surjective, and now all the public key are now of the ed25519 format instead of
ed25519 extended, which let the user choose its key management strategy and
remain completely transparent for the public network.

### Deployment / Documentation

* Script to create a single node with a stake pool and faucet account
* Documentation improvements towards certificates, stake declaration/delegation and genesis-praos mode
* Tweak building script to finalize our releasing mechanism to automatically
  release binaries on Windows, Macos and Linux (on 8 architectures).

# In-Progress / Pending :construction:

* Overhaul of the certificate metadata for security and flexibility
* fragment pool: tests
* control API: separate from normal rest API and provide a permission framework
* leadership: minimalize the leader tasks to allow further use of the secure enclave and better handling
  of the phase for preparation of a block
* secure enclave: dynamic adjustement of cryptographic material management (e.g. loading leaders)
* secure enclave: started looking at the system interface available to us, to do
  this with the cooperation of the system, e.g. [Macos security-framework](https://docs.rs/security-framework/).
