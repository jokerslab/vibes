# EXP-002: Macaroon Attenuation for Team Hierarchy

**Status:** Planned  
**Goal:** Validate whether agent-creds' macaroon system can model platform → team → agent delegation

---

## Hypothesis

Macaroons support attenuation: a derived token can only be more restricted than its parent. This maps to:

```
Platform team mints root macaroon (all hosts allowed)
  └── Payments team attenuates (stripe.com only)
        └── billing-agent attenuates (GET only, /v1/charges/*, 1h TTL)
```

If this works, it's a compelling primitive for enterprise multi-team credential delegation — no team can escalate beyond what the platform granted.

## Test Steps

1. Clone agent-creds, run vault service
2. Mint root token (no restrictions)
3. Attenuate: add `host = api.stripe.com`
4. Attenuate further: add `method = GET`, `path = /v1/charges/*`, `valid-until = now+1h`
5. Use attenuated token to call Stripe — should succeed for GET /v1/charges
6. Use attenuated token to call non-Stripe host — should 403
7. Use attenuated token with POST — should 403
8. Wait for TTL to expire — should 401

## Questions to Answer

- Can you add caveats after minting without the original signing key? (Should be yes — that's the point of macaroons)
- Can a team lead distribute their team-scoped token to developers to mint agent tokens from?
- What happens with expired tokens in the sandbox? Does the agent get a meaningful error?
- Is there a way to revoke a macaroon before its TTL? (Standard macaroons don't support revocation — this may be a gap)

## Potential Gap: Revocation

Macaroons are stateless — the vault validates them by signature + caveat check, with no token registry. This means you can't revoke a token before its TTL expires (e.g., if an agent is suspected compromised). 

Mitigations:
- Use very short TTLs (15m)
- Add a stateful revocation list to the vault service (loses the stateless benefit but provides the control)
- Pair with network-level kill switch (kill the proxy session)
