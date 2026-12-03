# The `did:rodit` Method

**Status:** Draft for registration in the [W3C DID Method Registry](https://www.w3.org/TR/did-extensions-methods/). HTTP convenience resolvers on IdentyClaw APIs remain labeled experimental in OpenAPI.  
**Canonical URL (human-readable):** https://github.com/discernible-io/did-extensions-rodit/blob/main/did-method-rodit.md  
**Machine / well-known mirror:** `https://api.identyclaw.com/.well-known/did-method-rodit`  
**License:** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)  
**Normative references:** [W3C DID Core 1.1](https://www.w3.org/TR/did-1.1/), [DID Resolution](https://www.w3.org/TR/did-resolution/), [did:web Method Specification](https://w3c-ccg.github.io/did-method-web/), [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234), [RFC 3552](https://www.rfc-editor.org/rfc/rfc3552), [RFC 6973](https://www.rfc-editor.org/rfc/rfc6973)

This document is the DID method specification for **`did:rodit`**. It identifies Rich Online Digital Identity Tokens (RODiT / IdentyClaw Passports): transferable, universally unique agent identities recorded as non-fungible tokens on NEAR Protocol smart contracts in a defined registry family.

A `did:rodit` identifier is the portable Passport DID. It does not encode an API hostname or a contract account. Conforming resolvers discover the token via the normative registry family Read rule in §3 and §4.2 and construct the DID document from current on-chain state.

---

## 1. Method name

| Property | Value |
|----------|--------|
| **Method name** | `rodit` |
| **DID scheme** | `did:rodit:<passport-id>` |
| **Verifiable data registry** | NEAR Protocol (mainnet) RODiT registry family `genaaaa-identyclaw-com.near` … `genzzzz-identyclaw-com.near` |

The method name uses only lowercase ASCII letters (`r`, `o`, `d`, `i`, `t`) and matches the DID Core `method-name` production (`1*method-char` where `method-char = %x61-7A / DIGIT`).

This specification defines **exactly one** method-specific DID scheme, identified by the method name `rodit`.

**Do not use** NEAR contract account IDs (for example `rodit.near` or `genaaaa-identyclaw-com.near`) in the DID string. The registry is discovered by the Read algorithm; on-chain metadata `serviceprovider_id` `sc=` is **attestation after Read**, not part of the DID method-specific identifier.

---

## 2. Method-specific identifier

### 2.1 ABNF (normative)

The following ABNF uses [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234). It is a restriction of DID Core `method-specific-id`:

```
rodit-did           = "did:" rodit-method-name ":" rodit-specific-id
rodit-method-name   = "rodit"
rodit-specific-id   = 12( lowercase-alpha )
lowercase-alpha     = %x61-7A
```

Examples: `did:rodit:bkbvehbdcrgm`, `did:rodit:lhsrldbjsnlh`.

This method does **not** use colons inside `method-specific-id`. DID path, query, and fragment components follow DID Core / RFC 3986; this method does not define a more restrictive path or query syntax. The fragment `controller` is reserved for the primary verification method (see §5).

### 2.2 Generation

The method-specific identifier **is** the Passport `token_id` assigned when the RODiT is minted on a conforming registry contract.

1. At Create (§4.1), the minter supplies (or the issuance flow assigns) a 12-character `token_id`.
2. Characters 1–11 encode categorical facial-trait selections used as a human-recognisable agent face. Character 12 is a checksum over those selections. Encoding tables live in the Passport metadata reference; they are **not** required to parse or resolve a DID.
3. The contract rejects a mint if that `token_id` already exists on that contract.
4. The DID is then `did:rodit:` concatenated with that `token_id`. The DID document is **not** stored as a separate object; it is derived at Read time from the token record and the owner’s inherent NEAR implicit-account key.

Any 12-letter string that exists as `token_id` on a conforming registry contract (and satisfies the Read attestation rule) is a valid method-specific identifier. Strings that do not match §2.1 are invalid DIDs (`INVALID_DID`). Strings that match §2.1 but have no token record on any conforming registry are valid DIDs that do not (currently) resolve (`DID_NOT_FOUND`).

### 2.3 Sensitivity, normalization, and uniqueness

| Rule | Requirement |
|------|-------------|
| **Length** | Exactly 12 characters |
| **Charset** | Lowercase ASCII letters `a`–`z` only |
| **Case** | Identifiers are **case-sensitive** as written in the DID string. Resolvers MUST reject uppercase letters as invalid syntax. Passport IDs are stored and compared in lowercase on chain. |
| **Normalization** | No Unicode normalization. Implementations MAY trim surrounding whitespace on input, then MUST apply the ABNF. |
| **Uniqueness** | `token_id` is unique **within each** conforming registry contract. Minting rejects duplicates on that contract. Global resolution uniqueness for conforming Read follows the ordered family algorithm in §4.2 (first hit wins). |
| **Global uniqueness of DIDs** | `did:rodit:<passport-id>` is globally unique as a URI. Conforming resolvers that follow §4.2 agree on which registry record (if any) backs a given DID. |

---

## 3. Verifiable data registry

`did:rodit` is anchored on **NEAR Protocol mainnet**. The DID document is derived from RODiT smart-contract accounts that store Passport NFTs.

### 3.1 Conforming registry family (normative)

Conforming production registries are exactly the NEAR mainnet accounts whose ids match:

```
conforming-registry = "gen" 4( lowercase-alpha ) "-identyclaw-com.near"
lowercase-alpha     = %x61-7A
```

That is the closed family:

`genaaaa-identyclaw-com.near` … `genzzzz-identyclaw-com.near`

(lexicographic order of the four-letter suffix over `a`–`z`).

| Setting | Value |
|---------|--------|
| **Network** | NEAR mainnet |
| **View (Read)** | `rodit_token` |
| **Create** | `rodit_mint` |
| **Update (controller / verification key)** | `rodit_transfer` |
| **Destroy** | `rodit_burn` |
| **List (optional)** | `rodit_tokens` |

**Out of scope for registered-method conformance:** development IdentyClaw stacks that pin accounts of the form `YYYYYvN-identyclaw-com.near` (or any account outside the family above). Those deployments MAY resolve DIDs for local testing; they are not conforming Read under this specification.

### 3.2 `serviceprovider_id` `sc=` (attestation, not MSI)

On-chain Passport metadata MAY include a `serviceprovider_id` string such as:

```text
bc=near.org;sc=genaaaa-identyclaw-com.near;id=…;id=…
```

The `sc=` parameter names the registry contract that issued the record. It is available only **after** a successful `rodit_token` view. It is **not** part of the DID method-specific identifier and MUST NOT be treated as a substitute for the ordered discovery rule in §4.2. Conforming Read uses `sc=` to confirm that a candidate hit was returned by the contract it claims.

### 3.3 IdentyClaw HTTP resolver configuration (non-normative)

IdentyClaw API instances read:

| Setting | Source | Purpose |
|---------|--------|---------|
| **`NEAR_CONTRACT_ID`** | Host config or env | Deployed family member (production: `genaaaa-identyclaw-com.near`); seeds the HTTP probe list |
| **`DID_RODIT_FAMILY_CONTRACTS`** | Optional env | Comma-separated additional deployed family accounts to probe (normative order still applies) |
| **`NEAR_RPC_URL`** | Host config or env | NEAR RPC endpoint for on-chain reads |

That HTTP resolver is a **convenience** implementation of Read. It is not the verifiable data registry. Production probes the deployed subset of the family in §4.2 order (today: `genaaaa-identyclaw-com.near`). Independent conforming resolvers MUST implement the full family algorithm (non-existent accounts MAY be skipped).

---

## 4. Method operations

Authorization for all mutating operations is performed **on chain** by the RODiT contract using the NEAR predecessor account and, for mint, a fee attestation from the contract’s authorized-signer set. The DID document is not consulted to authorize Create, Update, or Destroy. Read is unauthenticated against the ledger.

### 4.1 Create

A DID controller creates a `did:rodit` DID by minting a Passport NFT whose `token_id` becomes the method-specific identifier on a conforming registry contract.

**Authorization.** The mint transaction must (1) be signed by a NEAR **implicit** account that will own the token, (2) include a fee attestation accepted by the contract’s authorized-signer set, and (3) attach the attested deposit. The contract MUST reject a `token_id` that already exists on that contract.

**Procedure (normative outcome).**

1. Create or reuse a NEAR **implicit** account (64-character lowercase hex encoding of the Ed25519 public key). Named NEAR accounts are not conforming Passport owners under this method.
2. Obtain issuance (purchase / sign-portal attestation) so the contract will accept `rodit_mint`.
3. Submit `rodit_mint` on a conforming registry contract with the chosen `token_id`, owner account, and Passport metadata (validity window, DN, policy fields), including `serviceprovider_id` with `sc=` equal to that contract account.
4. On success the contract stores `{ token_id, owner_id, metadata }` and emits a mint event.
5. The DID `did:rodit:<token_id>` now exists. The associated DID document is the document that Read would return for that DID at that block.

The DID document is **generative**: it is not written to the ledger as JSON-LD. Create succeeds when the token record exists.

IdentyClaw’s hosted issuance UI is `https://purchase.identyclaw.com`. Other issuers MAY call `rodit_mint` if they can satisfy the contract’s attestation and deposit rules.

### 4.2 Read (Resolve)

A DID resolver uses the DID to construct a DID document from current chain state.

**Inputs.** A `did:rodit` DID; a NEAR RPC endpoint; optional resolution options (this method does not define custom DID parameters).

**Algorithm (normative).**

1. Confirm the DID matches §2.1. Otherwise fail with `invalidDid`.
2. Let `passport-id` be the `rodit-specific-id`.
3. Let `C` be the ordered list of conforming registry accounts from §3.1: `genaaaa-identyclaw-com.near`, then `genaaab-identyclaw-com.near`, …, through `genzzzz-identyclaw-com.near` (lexicographic order of the four-letter suffix).
4. For each `contract` in `C`, in that fixed order:
   1. If `contract` does not exist as a NEAR account at the chosen finality, the resolver MAY skip it without calling `rodit_token`.
   2. Otherwise call view method `rodit_token` with JSON arguments `{ "token_id": "<passport-id>" }` at finality `final` (or the caller’s chosen NEAR finality).
   3. If the result is missing or has no `token_id`, continue to the next `contract`.
   4. Let `sc` be the `sc=` value parsed from the token’s `metadata.serviceprovider_id` (semicolon-separated `key=value` parameters). If `sc` is absent or `sc ≠ contract`, continue to the next `contract` (the hit is not attested for this registry).
   5. Otherwise this is the winning record. Stop the loop. Let `owner_id` be the token’s `owner_id` and proceed to step 5.
5. If no winning record was found, fail with `notFound`.
6. Confirm `owner_id` matches the NEAR implicit-account production (`64` lowercase hex characters `0-9a-f`). Otherwise fail resolution (the DID exists on chain but the verification method cannot be built under this method).
7. Let the sole verification public key be the 32-byte value `hex-decode(owner_id)`. Other NEAR access keys on that account (including keys added or deleted after account creation) MUST be ignored for the DID document.
8. Encode that 32-byte public key as Base58 (Bitcoin alphabet) for `publicKeyBase58`.
9. Return the DID document in §5.1. `id` and top-level `controller` MUST be `did:rodit:<passport-id>`.

**Authenticity of the response.** The DID document is not a separately signed object. Verifiers authenticate Read by (a) following the family algorithm above, (b) using a NEAR RPC they trust (or multiple RPCs), and (c) relying on NEAR consensus / the chosen finality. A MITM on an untrusted RPC can lie about token state. Independent resolvers SHOULD prefer well-known public RPCs or their own node.

**IdentyClaw HTTP convenience resolver** (non-normative for the method; documents current API behavior):

Let `{base}` be an IdentyClaw API origin (for example `https://api.identyclaw.com`).

| Operation | HTTP | URL | Auth |
|-----------|------|-----|------|
| Resolve by passport id | `GET` | `{base}/.well-known/did/rodit/{passport-id}` | JWT Bearer |
| Resolve by DID string | `GET` | `{base}/.well-known/did/resolve?did={url-encoded-did}` | JWT Bearer |
| Resolve as `did:web` alias | `GET` | `{base}/.well-known/did/web/token/{passport-id}` | JWT Bearer |
| Same, `did.json` suffix | `GET` | `{base}/.well-known/did/web/token/{passport-id}/did.json` | JWT Bearer |
| MCP resource | MCP `get_resource` | `did:resolve:{passport-id}` | Disabled publicly (`401`); use JWT HTTP resolvers above or MCP `resolve_passport` for public Passport summary |

Unauthenticated callers of those HTTP paths receive an authentication error. **JWT on the HTTP resolver does not replace family discovery.** Peers MAY implement Read solely via NEAR RPC and skip the HTTP API.

MCP:

| MCP resource URI | Description |
|------------------|-------------|
| `did:resolve:{passport-id}` | Returns `401 MCP_DID_RESOLVE_AUTH_REQUIRED` (no unauthenticated chain reads; does not build a DID document) |
| `doc:reference:did-rodit-method` | This specification (Markdown, JSON wrapper) |
| MCP tool `resolve_passport` | Public Passport summary by `tokenId` (not a full DID document) |

### 4.3 Update

An **update** to a `did:rodit` DID document is a change to the current controller key material via a change of on-chain `owner_id` (and therefore the inherent implicit-account public key used at Read).

**How the controller updates.** The current token owner calls `rodit_transfer` on the registry contract that holds the token:

```
rodit_transfer(receiver_id: AccountId, token_id: String, memo: Option<String>)
```

`receiver_id` MUST be a NEAR implicit account. **Authorization.** The NEAR predecessor MUST be the current `owner_id`. The attached deposit MUST be exactly 0.01 NEAR. `receiver_id` MUST differ from the sender. On success the contract updates `owner_id` and emits a `rodit_transfer` event.

The 12-letter DID does **not** change. Subsequent Read uses `hex-decode` of the new `owner_id`. Transfer is the key-rotation mechanism; observers cannot distinguish rotation from change of custody.

**NEAR in-account key add/delete.** Adding or deleting access keys on the owner’s NEAR account (`ADD_KEY` / `DELETE_KEY`) does **not** change the DID document under this method. The verification method is solely `hex-decode(owner_id)`.

**What cannot be updated.** Passport metadata (validity window, DN, policy fields, `token_id`) is **immutable** after mint. There is no `update_metadata` method. Extending `not_after` requires minting a **new** Passport (a new DID).

### 4.4 Deactivate

**Holder-driven deactivation is not possible.** The DID controller (current token owner) cannot burn or tombstone the identifier through a public controller operation.

**Privileged destroy.** The contract implements `rodit_burn`. That method is authorized by the contract’s own access-control (registry owner / predecessor rules), not by DID document `authentication`. After a successful burn, `rodit_token` no longer returns the record and Read MUST fail with `notFound` for that registry entry (and for the DID if no earlier family member still attests the same id — which conforming issuance avoids).

**Expiry is not deactivation.** Metadata `not_after` (unless the unbounded sentinel `1970-01-01`) is a validity window for **authentication and API use**. An expired token MAY still resolve to a DID document. Verifiers that use Passports as credentials MUST treat an expired `not_after` as inactive for proofs (HOLA, login) even if Read succeeds. `not_before` / `not_after` are not rewritten in place.

There is no holder revocation list and no graduated DID document `deactivated` flag in the current contract. Effective invalidation for relying parties is: burn (token gone), expiry (token present but inactive for proofs), or local policy.

---

## 5. DID document

### 5.1 `did:rodit` primary form

| Field | Value |
|--------|--------|
| `id` | `did:rodit:<passport-id>` |
| `alsoKnownAs` | `did:web:<host>:token:<passport-id>` when an HTTP host is known (`:` in host percent-encoded as `%3A`) |
| `controller` | `did:rodit:<passport-id>` (self-controlled). The NEAR `owner_id` MUST NOT appear as top-level `controller`. |
| `verificationMethod[]` | One entry: `id` = `{did}#controller`, `type` = `Ed25519VerificationKey2018`, `controller` = `{did}`, `publicKeyBase58` = Base58(Bitcoin) of `hex-decode(owner_id)` |
| `authentication` / `assertionMethod` | `[ "{did}#controller" ]` |
| `service[]` | `RoditTokenMetadata` (embedded Passport metadata, including `ownerAccountId` and `registryContract`) and `MCPDiscoveryService` (HTTP resolver’s `/api/mcp/resources` when a base URL is known) |

`@context` includes `https://www.w3.org/ns/did/v1` and the IdentyClaw RODiT vocabulary terms. Stable vocabulary URL: `https://api.identyclaw.com/ns/rodit/v1` (JSON-LD). Term IRIs under that namespace are intended to remain stable for this method’s service types and metadata keys.

The fragment `controller` on the verification method is the only fragment this method defines for verification methods. Other fragments MAY appear as `service` ids (`#metadata`, `#mcp-discovery`).

### 5.2 Example (illustrative)

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    {
      "rodit": "https://api.identyclaw.com/ns/rodit/v1#",
      "RoditTokenMetadata": "https://api.identyclaw.com/ns/rodit/v1#RoditTokenMetadata",
      "MCPDiscoveryService": "https://api.identyclaw.com/ns/rodit/v1#MCPDiscoveryService"
    }
  ],
  "id": "did:rodit:bkbvehbdcrgm",
  "alsoKnownAs": [
    "did:web:api.identyclaw.com:token:bkbvehbdcrgm"
  ],
  "controller": "did:rodit:bkbvehbdcrgm",
  "verificationMethod": [
    {
      "id": "did:rodit:bkbvehbdcrgm#controller",
      "type": "Ed25519VerificationKey2018",
      "controller": "did:rodit:bkbvehbdcrgm",
      "publicKeyBase58": "..."
    }
  ],
  "authentication": ["did:rodit:bkbvehbdcrgm#controller"],
  "assertionMethod": ["did:rodit:bkbvehbdcrgm#controller"],
  "service": [
    {
      "id": "did:rodit:bkbvehbdcrgm#metadata",
      "type": "RoditTokenMetadata",
      "serviceEndpoint": {
        "type": "RODiTMetadataDocument",
        "tokenId": "bkbvehbdcrgm",
        "ownerAccountId": "abc123def4567890123456789012345678901234567890123456789012345678",
        "registryContract": "genaaaa-identyclaw-com.near",
        "serviceProviderId": "bc=near.org;sc=genaaaa-identyclaw-com.near;id=…",
        "metadata": {}
      }
    },
    {
      "id": "did:rodit:bkbvehbdcrgm#mcp-discovery",
      "type": "MCPDiscoveryService",
      "serviceEndpoint": "https://api.identyclaw.com/api/mcp/resources"
    }
  ]
}
```

`RoditTokenMetadata.serviceEndpoint` embeds on-chain metadata and the NEAR `ownerAccountId` / `registryContract`. Treat embedded metadata as **public ledger data**, not a confidential claims channel.

---

## 6. Relationship to `did:web`

| Aspect | `did:rodit` | `did:web` (alias) |
|--------|-------------|-------------------|
| **Purpose** | Stable, host-agnostic Passport identifier | HTTPS-oriented identifier tied to a serving API host |
| **Form** | `did:rodit:<passport-id>` | `did:web:<host>:token:<passport-id>` |
| **Primary in IdentyClaw HTTP** | Default for `/.well-known/did/rodit/...` | Primary when resolving via `/.well-known/did/web/token/...` |
| **Document** | Same logical document; `id` and `alsoKnownAs` swap roles | Same |
| **Generic did:web resolvers** | N/A | May work only if the host exposes unauthenticated well-known DID URLs; IdentyClaw HTTP currently requires JWT on those paths |

Integrators SHOULD treat **`did:rodit`** as the portable Passport DID and **`did:web`** as a deployment-scoped alias for the same passport on a given API hostname.

---

## 7. Supported DID methods on IdentyClaw HTTP resolvers

| Method | Supported | Notes |
|--------|-----------|--------|
| `rodit` | Yes | This specification |
| `web` | Yes | Path must include `:token:<passport-id>` after host segments |
| `wba`, others | No | Rejected with `INVALID_DID` |

Legacy documentation that referred to `did:wba:rodit.near:…` is withdrawn. On-chain JSON-LD views MAY still expose `did_wba_jsonld`; HTTP DID resolution uses `did:rodit` / `did:web` only.

---

## 8. Stability

- This specification is the registration document for method name `rodit`. Breaking changes to syntax or CRUD semantics require an update to this document and to any W3C registry entry that points here.
- OpenAPI `/.well-known/did/*` **resolution** operations on IdentyClaw HTTP APIs are labeled **EXPERIMENTAL** and may change when `api-docs/swagger.json` `info.version` bumps. That label applies to the paid HTTP convenience API, not to the on-chain identifier syntax.
- The method has no separate on-chain version field. Passport JSON-LD `version` on the contract is independent (fetch via MCP `jsonld:contract-metadata`).
- Vocabulary terms at `https://api.identyclaw.com/ns/rodit/v1` are intended to remain stable; new terms MAY be added without removing existing ones.

---

## 9. Security considerations

This section follows [RFC 3552](https://www.rfc-editor.org/rfc/rfc3552) for the operations in §4. `did:rodit` inherits NEAR’s consensus and account-key model. Residual risk remains whenever a resolver uses a third-party RPC or fails to follow the family Read algorithm.

### 9.1 Unique assignment

DIDs are uniquely assigned by contract-enforced uniqueness of `token_id` on each conforming registry. Duplicate mint of the same 12-letter id on that contract fails. Ordered family Read plus `sc=` attestation makes resolution deterministic across conforming implementations. Economic mint cost raises the price of mass-producing look-alike Passports but does not bind display names.

### 9.2 Integrity protection and update authentication

Create, Update, and Destroy are NEAR transactions: Ed25519 signatures over NEAR transaction payloads, replay-protected by NEAR nonces, and ordered by chain consensus. Read is a view call; integrity is the RPC’s response authenticity plus consensus at the requested finality. The constructed DID document is **not** an additional signed envelope. Implementations MUST NOT treat HTTP JSON from an IdentyClaw API as stronger than the chain view unless they also authenticate that API.

Key material that MUST remain secret: NEAR account private keys used as `authentication` / `assertionMethod`, issuance/attestation keys, and JWT session secrets for the convenience API. Public keys, `token_id`, `owner_id`, and Passport metadata are public ledger data.

### 9.3 Attacks (RFC 3552)

| Attack | Method-specific consideration |
|--------|-------------------------------|
| **Eavesdropping** | Token records and DID documents contain no encryption. Anyone with RPC access can Read. Confidential attributes MUST NOT be placed in on-chain DN if confidentiality is required. TLS protects IdentyClaw HTTP resolvers in transit; it does not hide ledger state. |
| **Replay** | Ledger operations use NEAR transaction nonces. HTTP JWT resolution sessions are replayable until JWT expiry. HOLA proofs (outside this method) use fresh nonces; DID Read itself has no proof-of-possession. |
| **Message insertion** | A malicious RPC can fabricate `rodit_token` results. Mitigate by following family order, checking `sc=`, using trusted RPC (or several), and optionally checking block hash/height. |
| **Deletion** | A malicious RPC can omit a token (false `notFound`). Burn by the registry owner is real deletion. Holders cannot delete. |
| **Modification** | Unauthorized `rodit_transfer` requires the current owner’s key. Metadata cannot be modified after mint. A lying RPC can modify the **reported** document; compare independent RPCs for high assurance. In-account `ADD_KEY` does not alter the DID document. |
| **Denial of service** | NEAR RPC, mint deposits, and HTTP rate limits are DoS surfaces. View calls are cheaper than mints; public list (`rodit_tokens`) can be paginated. Thin-client resolvers depend on RPC availability (see §9.6). Full family walks that do not skip non-existent accounts can be expensive; skipping non-existent accounts is permitted. |
| **Amplification** | `rodit_token` responses include metadata and can be larger than the request. HTTP DID documents embed metadata. Resolvers SHOULD cap response size and rate-limit public interfaces. |
| **Man-in-the-middle** | TLS MITM on HTTP resolvers can alter DID JSON. RPC MITM can alter chain views. Family algorithm + TLS + trusted RPC are the mitigations. DID Read does not by itself authenticate the **presenter**. |

### 9.4 Authentication characteristics

Resolution **does not** prove live possession of the controller key. A copied DID document or a screenshot of a `token_id` is not a login. Proof-of-possession for IdentyClaw is HOLA (peer lane) or JWT login (session lane), both of which sign with the current owner (or a delegated subagent key) over fresh challenge data. Those protocols are specified elsewhere; this method only supplies the current verification method.

IdentyClaw HTTP `/.well-known/did/*` requires a JWT because resolution is a metered API feature, not because DID Core requires authentication for Read.

### 9.5 Endpoint authentication and topology

NEAR is a public DLT. Light clients and HTTPS RPC gateways (including public `rpc.mainnet.near.org` and third-party RPCs) are common. Security assumptions:

- A **full node** verifying NEAR state proofs has the strongest Read authenticity.
- A **trusted RPC** is equivalent to trusting that operator for token existence, owner, and keys.
- IdentyClaw’s HTTP resolver is an additional trusted party for callers who do not query NEAR themselves.

Service endpoints in the DID document (`RoditTokenMetadata`, `MCPDiscoveryService`) are **not** authenticated by this method beyond the integrity of Read. Webhook URLs and ContactURI values are self-declared and unsigned relative to the issuance signature over policy fields.

### 9.6 Residual risks

- Compromise of the owner’s NEAR private key allows Update (transfer) and impersonation in proof protocols.
- Compromise of registry burn authority allows Destroy.
- Incorrect resolver implementation (wrong family order, accepting uppercase ids, skipping `sc=` checks, skipping finality) yields false documents.
- Cipher/algorithm: Ed25519 as used by NEAR implicit accounts. A break of Ed25519 or NEAR account-key semantics would break this method.
- Related protocols (HOLA, JWT login, DNS TXT registry attestation in some SDKs) have their own residual risks; a valid DID document does not imply those checks passed.
- Impersonation via look-alike DN: compare the attested `token_id` with out-of-band publication on channels the subject controls.

Signatures on DID documents: this method does **not** require a `proof` on the DID document. Authenticity is ledger state plus RPC trust.

---

## 10. Privacy considerations

Passport records are written to a public blockchain. This method is **not** suitable for identifiers whose associated attributes must remain confidential. The following maps [RFC 6973](https://www.rfc-editor.org/rfc/rfc6973) §5 to `did:rodit`.

### 10.1 Surveillance

Anyone who can query NEAR can enumerate or look up Passports (`rodit_token`, `rodit_tokens`) and observe owner accounts, transfer history, and metadata. There is no access-control on ledger Read. HTTP convenience resolvers currently require JWT, which reduces casual scraping of **that API** but does not prevent chain surveillance. Resolvers and API operators can log resolution requests (IP, `token_id`, JWT subject).

### 10.2 Stored data compromise

On-chain data cannot be deleted by the holder (see §4.4). Operator logs (HTTP resolvers, RPC providers, purchase portal) MAY store IP addresses, account ids, and request metadata. Compromise of those stores leaks **who resolved which DID**, not holder private keys (unless logs were misconfigured). Private keys MUST be stored off-chain by the holder.

### 10.3 Unsolicited traffic

`ContactURI`, `webhook_url`, and similar metadata can be used to message the subject. They are self-declared routing hints, not proof of control. Publishing a DID and metadata on a public ledger enables unsolicited contact. Subjects SHOULD use monitored ContactURI values and treat inbound messages as untrusted until a proof-of-possession check succeeds.

### 10.4 Misattribution

DN fields (names, Creature, ContactURI) are **self-declared**. A different actor can mint another Passport with similar display strings. Attribution of a human or brand to a DID MUST use out-of-band binding of the 12-letter `token_id`, not DN string matching. The facial encoding is a categorical agent appearance, not a biometric of a person.

### 10.5 Correlation

The same `did:rodit:<id>` is globally correlatable across APIs, HOLA, A2A cards, and the ledger. Transfer to a new NEAR account rotates keys but **not** the DID, so correlation to the persistent identifier remains. Using distinct Passports for distinct contexts is the only method-level anti-correlation control.

### 10.6 Identification

The method-specific id is a stable unique identifier. Combined with public DN, avatar URLs, and owner account history, it can identify a person or organisation who chose to put those fields on chain. Facial trait letters may be socially identifying if they match a published portrait.

### 10.7 Secondary use

Ledger history (mint time, transfers, metadata) can be reused by third parties for analytics, scoring, or unsolicited profiling without the subject’s further consent. This specification cannot prevent secondary use of public chain data.

### 10.8 Disclosure

Create discloses `token_id`, owner account, and metadata to the world. Read discloses the current verification key. There is no selective-disclosure mode in the DID document. Do not mint tax identifiers, precise birth data, or other sensitive DN attributes if disclosure is unacceptable; those fields are optional in Passport DN.

### 10.9 Exclusion

Participation requires a NEAR account, mint deposit / fee, and the ability to complete issuance attestation. That excludes people who cannot obtain NEAR or pay the fee. Burn and seizure (privileged) can exclude a subject from the registry without a holder appeal path in this method. Unbounded (`1970-01-01`) validity is an issuer policy choice, not a right.

---

## 11. Intellectual property

Copyright © Discernible Inc. This specification is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). Implementers MAY use this specification to implement `did:rodit` identifiers, resolvers, and related software. IdentyClaw and RODiT are used as product names; no trademark license is granted beyond nominative use in implementations and registry entries.

Registration contact: Discernible Inc. / IdentyClaw — `support@identyclaw.com` — `https://identyclaw.com`.

---

## 12. Related documentation

Use absolute URLs when citing from the canonical well-known document (relative links 404 under `/.well-known/`).

| Document | URL |
|----------|-----|
| W3C DID Method Registry submission checklist | https://api.identyclaw.com/api/mcp/resource/doc:reference:did-method-registry-submission |
| Versioning (HTTP API vs on-chain JSON-LD) | https://api.identyclaw.com/api/mcp/resource/doc:reference:versioning |
| HTTP API reference (DID resolution) | https://api.identyclaw.com/api/mcp/resource/doc:reference:api-reference |
| JSON-LD metadata | https://api.identyclaw.com/api/mcp/resource/doc:reference:jsonld |
| Passport fields and facial encoding | https://api.identyclaw.com/api/mcp/resource/doc:reference:token-metadata |
| Key rotation (`rodit_transfer`) | https://api.identyclaw.com/api/mcp/resource/doc:reference:key-rotation |
| Issuance / mint | https://api.identyclaw.com/api/mcp/resource/doc:reference:enrollment |
| Finding agents / impersonation guard | https://api.identyclaw.com/api/mcp/resource/doc:reference:finding-agents |
| This specification (well-known) | https://api.identyclaw.com/.well-known/did-method-rodit |
| RODiT JSON-LD vocabulary | https://api.identyclaw.com/ns/rodit/v1 |
| As-built architecture (optional) | https://dev.to/discernible-io/rodit-based-identyclaw-passports-as-built-architecture-35cl |

MCP resource URIs (same bodies): `doc:reference:did-rodit-method`, `doc:reference:did-method-registry-submission`, `doc:reference:api-reference`, and the other `doc:reference:*` rows above.
