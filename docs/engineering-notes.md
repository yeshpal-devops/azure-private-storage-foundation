# Private Azure Storage — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

A workload outside this Terraform configuration must supply authorization and private connectivity.

## Security boundaries

Private DNS resolves the storage host to its private-endpoint IP; Entra data-plane RBAC remains necessary.

The account disables public access and shared keys, enables retention/versioning and Blob diagnostics.

## Verification and failure behavior

Mock tests verify configuration; actual DNS, connectivity, logging and restore exercises remain sandbox acceptance steps.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Extend with workload identity, secure state, least privilege, production retention and redundancy policy.
