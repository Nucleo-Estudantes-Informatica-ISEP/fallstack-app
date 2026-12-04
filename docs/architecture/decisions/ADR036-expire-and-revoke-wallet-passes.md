# ADR036: Expire and revoke Wallet passes

Status: Accepted
Date: 2026-12-04

## Context

A Google Wallet pass can keep a student's name and permanent code after the edition ends or the account is deleted. A pass issued while the account is being deleted could come back to life, and a Google failure must not lose the only local record from which revocation can be retried (website ADR 0010).

## Decision

We will send the edition's validity dates on every pass issuance. Before a student is deleted, we will expire and anonymise the recorded pass. A `WalletPass` record is committed before the call to Google, so a failed call cannot lose the revocation target. Issuance and deletion for one user are serialised. If Google fails, the account is kept and the API answers with a 502.

## Consequences

Deactivating an account does not revoke its pass, but deleting it does. Passes issued before the record existed need an inventory and a backfill before the switch.
