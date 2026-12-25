## ADDED Requirements

### Requirement: Desktop originator metadata permits auth recovery

Pre-output revoked-token recovery SHALL accept a nonblank string `client_metadata.originator` on an otherwise replayable native HTTP request. Explicit revocation SHALL retain the existing credential and ownership restrictions even when delivered as HTTP 401.

#### Scenario: Desktop first turn selects a revoked account
- **WHEN** a self-contained native first turn with an originator label receives an explicit token revocation before output
- **THEN** the proxy retries on another eligible account and future requests bypass the revoked credentials

#### Scenario: A revoked account owns non-transferable input
- **WHEN** a request with account-owned state receives an explicit 401 token revocation
- **THEN** the proxy surfaces the auth failure and does not redispatch the request
