# Key-Scoped Data Lifecycle

> Keep distributed encrypted payloads while centralizing access to keys scoped by subject, data category and service; treat revocation as a verified end-to-end transition.

## 1. Context Path Trigger

Use when immutable or widely distributed datasets need subject-level access revocation, category-specific retention or a consistent encryption boundary across autonomous services.

Triggers: `key-scoped data lifecycle`, `revoke access without rewriting every dataset`, `derived keys by service`, `cached keys after revocation`, `restore must not resurrect deleted access`.

Prompt seed:

```text
Map plaintext, ciphertext, root keys, derived keys, caches and backups separately.
Define what access revocation actually removes and which copies can still decrypt.
Test that boundary after client caching, partitions, retries and recovery.
```

## 2. Problem Shape

Deleting a subject's records by scanning every service and historical dataset becomes expensive and difficult to account for. A centralized plaintext-token store may also fail to meet diverse latency, throughput and payload needs.

Encryption offers another control boundary: distributed payloads remain ciphertext while a key owner controls whether services can obtain decryption material. This reduces some data-rewrite work, but only under explicit coverage and key-lifecycle assumptions. A deleted database row cannot revoke plaintext or keys already copied elsewhere.

## 3. Source Domain

Spotify's [Scalable User Privacy](https://engineering.atspotify.com/2018/9/scalable-user-privacy) describes Padlock, a user-key management service. The complete article and its architecture diagram were read. It uses root keys per user and data category, with service-specific derived keys. Root keys are not exposed to callers; services retrieve derived material for encryption and decryption.

The source reports an initial design capacity of one million lookups per second, a p99 target below 15 ms, normal p99 below 5 ms and an availability target of 99.95%. These are historical publisher observations and targets, not local measurements or current guarantees. The two service deployment groups have separate caches but share a Cassandra cluster; the diagram does not show independent database failure domains.

The article says deleting a user's keychain makes their data inaccessible. It does not provide the complete algorithm, cache invalidation contract, backup destruction proof or a survey of plaintext copies. Treat that result as conditional on all relevant decryption material and plaintext being controlled. This blueprint is an engineering design lens, not evidence of legal compliance or a cryptographic implementation audit.

## 4. Core Principles

1. **Separate payload location from access control.** Distributed encrypted data can share a lifecycle owner without centralizing all plaintext storage.
2. **Bind key identity to purpose.** Preserve subject, category, service and version distinctions through derivation and payload metadata.
3. **Encrypt before persistence.** A key lifecycle cannot control unencrypted logs, temporary files, exports or derived copies.
4. **Make cached access explicit.** Revocation latency includes every permitted cached key and in-flight operation.
5. **Preserve revocation through recovery.** A backup restore must not silently reactivate revoked access.
6. **Keep availability and revocation separate.** Redundant lookup services can improve uptime while retaining shared storage and stale-access risks.

The detailed contracts below are proposed transfer requirements; the source does not establish their implementation.

## 5. Operating Model

```text
Classify payload and bind subject/category/service identity
  -> authorize a key lookup or derivation
  -> encrypt before durable storage
  -> serve decryption only within the current access policy
  -> revoke the scoped lifecycle
  -> expire or invalidate remaining decryption capability
  -> verify blocked access through caches, replicas and restore paths
```

**Ownership.** The existing key service owns lifecycle state and authorized derivation. Application owners own correct classification, encryption and the handling of decrypted data. The storage owner preserves ciphertext identity and retention. An independent verifier observes whether the required access boundary holds. None of these owners can infer the others' success from a returned key or HTTP status.

**Identity contract.** Define the subject namespace, category, service principal, key generation and payload format. Specify how authorization binds the requesting service to its allowed purpose. Use reviewed cryptographic primitives and an established implementation rather than deriving an algorithm from this article. Rotation must distinguish re-encryption, wrapping-key changes and lifecycle revocation. A rotation that preserves old decryptability is not erasure.

**Lifecycle contract.** Define the effective revocation time, maximum stale-access window, cache behavior, replica behavior and the disposition of in-flight requests. A missing, revoked or unauthorized key must remain distinct from a transient lookup failure. Never replace an unavailable key with a default, resurrect a removed category automatically, or fall back to plaintext. If clients are allowed to retain decryption material indefinitely, state that immediate revocation cannot be guaranteed by the key service.

**Cache and consistency boundary.** The source tolerates several seconds of stale updates and uses low-consistency reads with a higher-consistency retry when a key is absent. Those choices fit its stated workload assumptions; they do not establish a strict revocation bound. Treat client caches, server caches, replicas and new-user visibility separately. The article's statement about no internal retries concerns service-level retry policy; its explicit database read fallback is still a retry at another boundary.

**Recovery boundary.** Record how revocations survive backups, exports, disaster recovery and a return to an old service version. Preserve the revocation owner or an accepted reconciliation frontier before restored data can serve requests. Track derived keys, wrapped copies and plaintext separately from root-key records. Where an authorized or compromised consumer has already copied plaintext or keys outside the boundary, report that limitation rather than claiming central deletion undoes it.

**Resource and failure budget.** Bound lookups, cache bytes, key age, fanout, retry time and regional failover load. A central key service adds a dependency to every protected data flow. Separate service/cache redundancy from database redundancy and test the shared owner. The source's staged canary, regional and global rollout and disaster exercises are useful operational evidence, not proof that any proposed topology is sufficient.

**Verification experiment.** Use synthetic subjects and ciphertext in isolated storage. Verify positive access first, then revoke one category for one subject. Attempt reads through warm and cold caches, stale replicas, concurrent requests, another service identity and a restored snapshot. Include two categories and two services to detect overbroad revocation and cross-service confusion. Require the declared revocation bound, preserved authorized access and explicit unavailable states. Restore an old backup and confirm it cannot recreate the removed capability before serving. No production key or personal data is needed.

### Bind envelope keys, cache identity and audit coverage to the same scope

Slack's [Enterprise Key Management account](https://slack.engineering/engineering-dive-into-slack-enterprise-key-management/)
was read with six declared static representations, including a repeated
architecture image. It separates application ciphertext from database-at-rest
encryption and places customer-controlled KMS access in an isolated service.
Messages bind organization, workspace, channel and hour; files use organization
and file. The prose's initial scope list says Team where the diagram and later
message description say Channel; preserve that naming mismatch before defining
a canonical schema.

Slack caches scoped data keys in memory for five minutes and rechecks access
to a mounted organization-scoped search index on that interval. Those paths
extend capability beyond a changed KMS policy. CloudTrail observes KMS calls;
the source adds CloudWatch observations for cache hits and request reasons.
Neither KMS-call counts nor the screenshot of hidden messages proves every
consumer lost access at the required time. The source also negatively caches
non-EKM workspaces, making stale enrollment status another transition to test.

**Proposed transfer:** bind organization, purpose, payload identity, key
generation and canonical context through acquisition, caching, encryption,
decryption, search and audit. Test a policy change through warm keys, mounted
indexes, in-flight requests, enrollment changes, partitions and restored state.
Declare the maximum permitted stale access and behavior when renewal fails.
An encrypted index scoped to an organization does not establish channel-level
search authorization; verify result filtering separately. A move between
workspaces/channels must update payload metadata, context and ciphertext
consistently, with an exact recovery rule if interrupted.

The directly cited [GenerateDataKey API chapter](https://docs.aws.amazon.com/kms/latest/APIReference/API_GenerateDataKey.html)
was read with all four request/response literals. It returns a random plaintext
data key and its wrapped copy; the ordinary caller must erase plaintext key
material after use. Encryption context is non-secret authenticated metadata
and requires an exact case-sensitive match during decryption. It can appear in
logs, so confidential attributes do not belong there. Attested-recipient mode
has different response fields; its empty plaintext field is not a failed ordinary
response. These distinctions are API claims, not a locally audited cipher.

The cited [key-policy chapter](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
states that a key policy is regional and must enable IAM-based allow permissions
before those IAM statements can grant access; explicit denies remain distinct.
Define region, principal, key identity, policy/grant state and propagation
before asserting a revocation bound. The API describes eventual consistency.
Rotation, rewrapping encrypted data keys and re-encrypting payloads are separate
operations: the Slack description alone does not prove the physical operation
used on every historical object. No account, KMS API, policy, grant, key,
attestation, recovery or encryption example was exercised here.

### Object expiration is a separate lifecycle boundary (source enrichment)

**Evidence.** Cloudflare's [R2 lifecycle announcement](https://blog.cloudflare.com/introducing-object-lifecycle-management-for-cloudflare-r2),
its complete dashboard figure, and the directly cited [lifecycle manual](https://developers.cloudflare.com/r2/buckets/object-lifecycles/)
and [token manual](https://developers.cloudflare.com/r2/api/s3/tokens/)
were read in continuation78. These are captured documentation, not an executed
delete, permission audit, cost measurement or present local configuration.

Separate completed-object expiration, incomplete-multipart abort, storage-class
transition and cryptographic revocation. A rule installed at the control plane
does not prove that bytes disappeared or access ceased at that instant.
The manual says removal is typically within24hours of expiration and existing
objects can take time to reflect new rules, sometimes longer depending on count.
Billing ends when an object is deleted; a future expiration field alone does
not establish the deletion or billing boundary. Transition to Infrequent Access
incurs a ClassA operation. The documented precedence of deletion over a storage
transition in the same24hour window is not a universal lifecycle ordering rule.

Bind each rule to the exact account, bucket, jurisdiction, prefix, status,
clock/age basis and action. Bound the rule count (the captured manual allows1000),
objects under scope, in-flight multipart state, propagation delay and retained
copies. Observe the matching objects and failures at the required deadline.
If the contract requires immediate revocation or exact deletion, the documented
asynchronous expiration mechanism alone fails that requirement. Removing a rule
does not recover an object it already deleted; retain a separately authorized
and verified recovery copy where the contract requires recovery.

The announcement's sample nests Bucket inside LifecycleConfiguration and omits
rule Status. The current cited manual places Bucket beside LifecycleConfiguration
and explicitly enables rules. Preserve both representations; validate the actual
SDK/API contract before implementation. No example, dashboard delete, API call,
Wrangler command, credential generation or installation was executed.

The token manual distinguishes account-scoped tokens from user tokens that depend
on continued user membership; jurisdiction-specific endpoints and bucket scope
are separate from permission. Its Object permissions apply to the S3-compatible
API, while lifecycle management requires the documented bucket-level Storage
Write permission. Do not infer administrative lifecycle authority from object
read/write capability, or transfer a token's authority across API families.
Proposed isolated tests must check prefix boundaries, multipart leftovers,
delayed rule propagation, revocation, unrelated objects and restore behavior.
This does not demonstrate that cryptographic erasure or physical deletion is
complete across another system's replicas, caches or backups.

### Key export and authenticated sessions have different recovery boundaries (source enrichment)

**Source and scope.** GitHub's [Soft U2F article](https://github.blog/engineering/platform-security/soft-u2f)
was read in continuation80. Its integral demonstration GIF, cited protocol
documents, historical authentication announcements and bounded release metadata
remain unread. No installer, repository, authenticator, Keychain operation,
device, account or credential was used. This is analysis of a2017article,
not a current product or security recommendation.

The source distinguishes a software authenticator's keys in macOS Keychain
from a hardware authenticator's key-storage boundary. It also notes that
malware can access browser cookies and existing authenticated sessions.
The transferable distinction is between preventing key export and restoring
the authority of all capabilities obtained during compromise.

The article's claim that hardware-key compromise lasts only while malware runs
does not establish when a stolen session, refresh capability, recovery factor
or another persisted credential expires or is revoked. Hardware key
non-exportability alone cannot prove those other owners recovered.
Conversely, removing malware does not demonstrate that an exported software
key was destroyed elsewhere. Keep these unknowns explicit rather than deriving
a single compromise-duration number from the storage medium.

For a proposed recovery check, inventory the exact relying-party credentials,
active sessions, recovery paths and cached authorizations alongside the key
owner. Define which capabilities must cease, the revocation/rotation owner,
the consumer witness and the authorized re-enrollment path. Test reuse of a
previous session separately from a new authentication challenge.
Any surviving required-to-be-revoked capability fails the declared recovery
contract, even if the device is clean or a key has been replaced.
No recovery, revocation or operational improvement was executed here.

## 6. Transfer Map

| Source mechanism | Transferable rule | Possible target |
|---|---|---|
| Per-user keychains | A common lifecycle owner can control scattered ciphertext | Subject-specific analytics data |
| Independent category keys | Revoke one purpose without deleting unrelated access | Category-specific archives or consent boundaries |
| Service-specific derived keys | Partition decryption capability by consumer identity | Several services sharing an encrypted dataset |
| Separate caches, shared database | Name the actual common failure and stale-access owners | Regional lookup services |
| Central lifecycle with immutable datasets | Verify key/control coverage instead of assuming a storage scan | Large historical archives, where the prerequisites hold |

This pattern does not remove information already public on a blockchain. For RLD, any use would concern separately held private data, not erasure of public account history. No local implementation or production privacy result is claimed.

## 7. Failure Modes and Mitigations

| Failure | Direct signal | Mitigation |
|---|---|---|
| Plaintext escapes the key boundary | Logs or exports remain readable after revocation | Classify all persistence paths and correct them before relying on key removal |
| Derived key survives deletion | A warm client still decrypts beyond the accepted window | Enforce bounded caching or state the unachievable revocation guarantee |
| Backup resurrects a key | Old restored state authorizes a revoked subject | Reconcile durable lifecycle state before exposing restored storage |
| Identity/category confusion | One subject or service decrypts another's payload | Bind namespace and purpose through authorization, derivation and payload identity |
| Failover serves stale capability | A partitioned region ignores revocation | Define consistency/failover rules against the access contract |
| Key-service outage cascades | Protected reads fail or queues grow across many services | Bound load and retries; verify regional and shared-storage recovery |
| Overbroad deletion | Unrelated categories lose access | Test scoped lifecycle transitions and preserve their ownership |

## 8. Anti-Patterns

- Claiming complete deletion solely because the root-key row is absent.
- Using encryption as a substitute for access control, data minimization or classification.
- Storing plaintext in debugging or temporary paths outside the key policy.
- Treating long-lived cached decryption keys as instantly revocable capabilities.
- Copying historical database tuning or disabling repair without a local correctness and recovery oracle.
- Introducing a central key service where a simpler existing lifecycle owner satisfies the requirements.

## 9. Bold-Idea Prompts

```text
What can still decrypt after the key owner says access is revoked? Trace copies,
caches and restored state until the claim reaches the actual consumer boundary.
```

```text
Which lifecycle decisions must be centralized, and which payload operations can
remain with autonomous services without weakening revocation or recovery?
```

## 10. Example Applications

1. **Immutable private analytics, proposed.** Test category-scoped keys against synthetic archived data. Keep original event identity and ciphertext intact while verifying the declared access lifecycle through caches and restore.
2. **Multi-service encrypted store, proposed.** Give two test services distinct derivation identities. Verify permitted sharing and forbidden cross-service access, including after credential rotation and revocation.
3. **Backup recovery qualification, proposed.** Restore an old key snapshot in isolation. Require revocation reconciliation before any decryption request can be accepted; report any irrecoverable key or plaintext copies explicitly.

## 11. Summary

Scoped keys can centralize a distributed encrypted dataset's access lifecycle, but only when identity, plaintext coverage, cached capability and recovery remain inside an explicit contract. Verify the actual revocation boundary; encryption and a deleted key record alone do not prove every copy became inaccessible.
