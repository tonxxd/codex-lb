## Why

Current Codex Desktop sends an originator label in client metadata. The auth recovery classifier rejects this otherwise self-contained first turn after a revoked token.

## What Changes

Recognize the textual client label during unanchored auth recovery. Preserve the upstream revocation when a request cannot move to another account.

## Impact

HTTP Responses retry handling and account-routing regression coverage.
