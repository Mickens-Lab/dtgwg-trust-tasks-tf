---
slug: vrc/relationships/witness-share
version: "0.1"
title: VRC Relationships — Witness Share
summary: After a witnessed relationship exchange, each party delivers its Verifiable Witness Credential to the other as a challenge-bound presentation together with the Trust Task outcome evidence, and the counterparty verifies the witnessing before treating the relationship as witnessed.
status: draft
targetFrameworkVersion: "0.4"
category: credentials
keywords:
  - vrc
  - relationship
  - witness
  - vwc
  - presentation
  - outcome-evidence
authors:
  - Alberto L (https://github.com/albertoleon7794)
parties:
  - role: sharing party
    requirement: REQUIRED
    member: issuer
  - role: receiving party
    requirement: REQUIRED
    member: recipient
proofRequirement:
  request: REQUIRED
  response: OPTIONAL
  rationale: >-
    On the request, because the sharing party acts as the subject of its own
    presentation — the exposure class this registry floors at REQUIRED — and
    the inner presentation's holder binding does not attribute the outer
    document on a relayed path. On the response, OPTIONAL: the receipt is
    consumed inside the exchange by the connected peer under the transport's
    authentication, and the durable third-party evidence of the witnessing is
    the shared bundle itself, not the receipt.
sideEffects:
  level: mutating
  rationale: "On a passing verdict the receiving party stores the counterparty's Verifiable Witness Credential and its outcome evidence, and marks the relationship witnessed. Not compensatable by this exchange."
exposure:
  discloses: none
  actsAsSubject: true
  rationale: >-
    The request presents the sharing party's own credential material, but it
    reaches only the counterparty of the very exchange the credential
    attests — a party that agreed to the witnessed ceremony and already knows
    every identifier the credential names. The response returns a digest
    receipt only.
errorCodes:
  - code: vrc/relationships/witness-share:challengeMismatch
    meaning: The presentation is not bound to this relationship exchange — its challenge does not equal the exchange's threadId, or its domain is not `vrc:witness-share`. A replay from another exchange, or a stale binding.
    retryable: false
  - code: vrc/relationships/witness-share:verificationFailed
    meaning: The bundle failed the Outcome Interpretability pairing — the presentation's proof or holder binding, the credential's own proof, its taskContext/taskDigestMultibase binding to the outcome evidence, or the evidence documents' proofs or party bindings against this exchange.
    retryable: false
related:
  - vrc/relationships/propose
  - vrc/relationships/issue
  - witness/session
  - witness/session/submit
---

## Abstract

A witnessed relationship exchange leaves each party holding a **Verifiable
Witness Credential** — issued to it by its own witness session
([`witness/session/submit`](../../../../witness/session/submit/0.1/spec.md)) —
and the retained outcome evidence that makes the credential interpretable.
What neither party holds is the *other side's* witness record: without a
further step, each party can prove its own participation was witnessed but
cannot verify the counterparty's.

This specification carries that step. Each party ships the counterparty a
**presentation bundle**: its VWC wrapped in a Verifiable Presentation signed
by the holder and bound to this exchange, together with the outcome-evidence
pair its `taskContext` points at. A conforming exchange performs it **twice,
once in each direction** — the witnessing, like the relationship, is mutual,
and neither share is a response to the other.

The receiving party does not take the bundle on faith. It runs the full
Outcome Interpretability pairing — the same verification a third-party
verifier would run — and only a passing verdict stores the credential and
marks the relationship witnessed. The status is **earned by verification,
not granted on receipt**; a wallet surfacing a "witnessed" indicator from
this task is asserting its own verification, not the peer's claim.

This replaces witness-side cross-distribution — the witness delivering each
party's credential to the other — with **holder-controlled disclosure**: the
witness only ever speaks to its own sessions' parties, and each holder
decides to share its record with its counterparty.

## One thread, challenge-bound

Both shares run on the relationship exchange's thread (`threadId` = the
[`propose`](../../propose/0.1/spec.md) document's `id`), after both
deliveries of [`issue`](../../issue/0.1/spec.md). The inner presentation is
bound to the same identifier: its `challenge` **MUST** equal the exchange's
`threadId` and its `domain` **MUST** be `vrc:witness-share`. Freshness inside
the channel comes from the channel and the thread binding; a presentation
replayed from another exchange fails the challenge check with
`vrc/relationships/witness-share:challengeMismatch`.

As with `issue`, the two directions share one thread and a `#response`
carries no `inResponseTo`, so the receipt's `vwcDigestMultibase` — computed
by the receiving party over the credential **as stored** — is what tells a
party which of the two shares a receipt answers.

## Conformance

A conforming **sharing party** (`issuer`):

1. Emits a document whose `type` is `https://trusttasks.org/spec/vrc/relationships/witness-share/0.1`, on the relationship exchange's thread, after that exchange's `issue` deliveries have completed.
2. Carries in `presentation` a signed Verifiable Presentation wrapping exactly its own VWC for this exchange, held by its relationship DID and bound to `{challenge: the exchange's threadId, domain: "vrc:witness-share"}`.
3. Carries in `outcomeEvidence` the initiating document and terminal response the VWC's `taskContext` points at, each with its proof, exactly as retained from its witness session.
4. On receiving the receipt, **SHOULD** compare its `vwcDigestMultibase` against the credential it shared, and **MUST NOT** treat a receipt whose digest matches no share of its own as acknowledging one.

A conforming **receiving party** (`recipient`):

1. Applies the [SPEC.md §7.2](../../../../../SPEC.md#72-consumer-requirements) pipeline.
2. Verifies the presentation's proof, holder binding and challenge/domain binding to this exchange, **before** any use of the credential inside it. A binding failure is `vrc/relationships/witness-share:challengeMismatch`.
3. Runs the Outcome Interpretability pairing over the bundle: the credential's own proof; its `taskContext` locating the initiating document and its `taskDigestMultibase` matching that document's digest; the evidence documents' proofs; and the session's party bindings against this exchange's parties. Any failure is `vrc/relationships/witness-share:verificationFailed`, and nothing is stored.
4. On a passing verdict — and only then — stores the credential with its evidence, treats the counterparty's side of the relationship as witnessed, and returns the `#response` receipt carrying `vwcDigestMultibase` **computed over the credential as stored**.

## Authorization

*Declared under [SPEC.md §7.3](../../../../../SPEC.md#73-specification-requirements) item 15.*

The authorization evidence is **membership of the witnessed exchange the
bundle attests**. A share is authorized only on the thread of a relationship
exchange the receiving party accepted with `witnessed: true`, from the other
party of that exchange, presenting a credential whose session names those
same parties — bindings the receiving party checks as Conformance item 3. A
bundle arriving outside such an exchange, or presenting a credential about
other parties, carries no authority however well it verifies, and is refused
with `vrc/relationships/witness-share:verificationFailed`.

## Security & Privacy

**Verification is the acceptance.** The one check this task exists to force
is the pairing before storage. A receiver that stores first and verifies
later — or surfaces a witnessed indicator on receipt — converts the
counterparty's unverified claim into its own assertion. The silent failure
mode is real: an unpaired VWC still verifies as a credential and simply
fails to prove what it exists to prove.

**The receipt asserts verification by the peer, not a third party's
verdict.** A `#response` here means the receiving party's own pairing
passed. It is consumed inside the exchange; a third party relying on the
witnessing re-runs the pairing against the bundle itself, which carries
everything that verification needs.

**Holder-controlled disclosure is the point.** The witness never learns
whether, when, or with whom a party shared its record. A deployment that
routes VWCs through the witness instead re-creates the correlation point
this design removes.

**No selective disclosure inside the bundle.** The presentation wraps the
whole VWC and the evidence pair is shipped intact: the pairing consumes
exact digests, and a redacted bundle cannot pass it. Parties knew this at
consent time — the ceremony's evidence is disclosed to the counterparty in
full, or the exchange is simply left unwitnessed.
