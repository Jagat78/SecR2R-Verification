# SecR2R Protocol Report

## 1. Executive Summary
SecR2R is a server-assisted robot-to-robot authentication and key-establishment protocol for IoRT environments. It combines device identity, PUF-derived material, hash-based validation, and ECC-style ephemeral key exchange to achieve authenticated session key agreement between robots `R_a` and `R_b` via an authentication server `AS`.

A ProVerif model was built in [SecR2R_ProVerif_Model.pv](SecR2R_ProVerif_Model.pv) and executed with ProVerif 2.05. The encoded correspondence/security goals were verified as true in the analyzed abstraction.

## 2. Protocol Objectives
- Authenticate communicating robots before session setup.
- Establish a fresh session key between `R_a` and `R_b`.
- Prevent replay and message tampering via timestamps and transcript hashes.
- Keep long-term server secret isolated at `AS`.
- Support constrained devices through lightweight hash-centric operations plus ECC-style exchanges.

## 3. Entities and Trust Model
- `R_a`: Initiating robot.
- `R_b`: Responding robot.
- `AS`: Trusted authentication server with long-term secret `s`.

### Trust assumptions
- `AS` is trusted and uncompromised.
- Setup/registration channels are secure.
- Public channel is adversary-controlled (Dolev–Yao model in formal analysis).
- Cryptographic primitives are idealized (symbolic perfect cryptography assumptions).

## 4. Protocol Phases (High-Level)
### 4.1 Setup
`AS` selects domain parameters and long-term secret/public key material.

### 4.2 Registration
Each robot derives PUF/fuzzy-extractor material and registers helper values with `AS`. Server computes robot-bound records and returns personalized data for later authentication.

### 4.3 Online Communication (5 Steps)
1. `R_a -> AS`: sends ephemeral commitment and protected target info for `R_b`.
2. `AS -> R_b`: validates `R_a`, prepares challenge/context for `R_b`.
3. `R_b -> AS`: validates server context, sends responder contribution.
4. `AS -> R_a`: validates `R_b`, returns final material for key confirmation.
5. `R_a`: verifies final transcript and accepts session key.

## 5. Modeling Assumptions (Publication Statement)
The formal analysis is conducted under the standard symbolic (Dolev–Yao) model and should be interpreted with the following assumptions:

- The adversary has full control of the public channel (interception, modification, injection, replay), but cannot break ideal cryptographic primitives.
- Hash, pairing, and Diffie-Hellman-style constructors are modeled as perfect symbolic operators with no algebraic weaknesses beyond explicitly declared equations.
- Long-term server secret material remains uncompromised; setup and registration provisioning are trusted and secure.
- PUF/fuzzy-extractor operations are abstracted into stable symbolic values and consistency checks; physical noise, bias, and hardware fault behavior are not modeled.
- Time freshness (`ΔT`) is represented by logical progression of protocol steps, not by real-time arithmetic constraints.
- The proof targets authentication/agreement properties in the modeled abstraction and does not claim resistance to side-channel, implementation, or physical capture attacks.

## 6. Formal Verification Scope
The model in [SecR2R_ProVerif_Model.pv](SecR2R_ProVerif_Model.pv) captures:
- Three roles: `RobotA`, `RobotB`, `AS`.
- Freshness via `new` nonces/ephemeral values.
- Diffie-Hellman-style commutative equation abstraction.
- Transcript integrity checks using hash terms.
- Event-based authentication and key-agreement properties.

### Queries encoded
- `inj-event(sessionKeyA(k)) ==> inj-event(sessionKeyB(k))`
- `inj-event(sessionKeyB(k)) ==> inj-event(sessionKeyA(k))`
- `inj-event(acceptB(ba,bb,sk)) ==> inj-event(acceptASfromA(ba,bb))`
- `inj-event(acceptA(ba,bb,sk)) ==> inj-event(acceptASfromB(ba,bb,sk))`
- `inj-event(acceptA(ba,bb,sk)) ==> inj-event(acceptB(ba,bb,sk))`

## 7. Verification Results
For the implemented symbolic abstraction, ProVerif reports all five queries as **true**.

Interpretation:
- Injective agreement holds between parties on key/session-related events.
- If `R_a` accepts, corresponding server and responder events exist.
- If one side emits key-establishment event, the peer side does too (in this model).

## 8. Security Properties Supported by the Model
- Mutual authentication (event-correspondence based).
- Session agreement (injective, preventing simple replay/multiplicity mismatches).
- Key consistency between participants in successful sessions.
- Resistance to transcript tampering under idealized cryptographic assumptions.

## 9. Limitations and Modeling Gaps
- The ProVerif file is an abstraction, not a bit-accurate ECC/PUF implementation.
- Some low-level operations from the paper are represented symbolically to ensure decidable analysis and tool compatibility.
- Timestamp bounds (`ΔT`) are represented logically, not as real-time arithmetic constraints.
- Strong secrecy queries for all long-term/auxiliary registration values are not fully enumerated in the current file.
- Side-channel, physical capture, and implementation bugs are out of scope.

## 10. Recommendations for Paper Integration
- Present this as **formal verification of a symbolic model** of SecR2R.
- State clearly which paper-level operations were abstracted in [SecR2R_ProVerif_Model.pv](SecR2R_ProVerif_Model.pv).
- Add a short “Threat Model & Assumptions” subsection next to formal results.
- Optionally extend with explicit secrecy queries (e.g., for selected long-term terms and session key secrecy against attacker knowledge).

## 11. Reproducibility
- Model file: [SecR2R_ProVerif_Model.pv](SecR2R_ProVerif_Model.pv)
- Tool version: ProVerif 2.05
- Command pattern:
  - `proverif SecR2R_ProVerif_Model.pv`

---
Prepared for the SecR2R protocol draft (formal-analysis companion report).
