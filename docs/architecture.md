# Architecture

## Current implementation

The package currently exports only its version string. It has no serving contract, inference
endpoint, routing or batching behavior, health contract, deployment adapter, or integration with the
`orbit-ai` contracts. Runtime dependencies are not declared because no runtime implementation uses
them.

## Intended boundary

Future serving integrations should define ownership of concurrency, cancellation, timeouts, retries,
shutdown, and readiness. Vendor serving engines and cloud deployment details should remain in
replaceable adapters. No serving or operational behavior is currently provided by this package.
