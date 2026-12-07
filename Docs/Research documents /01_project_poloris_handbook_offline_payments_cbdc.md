Project Polaris 


Section 1: Key Findings

1. Core Concepts

* Offline Payment: Transfer of digital value between devices without requiring a connection to a central ledger.
* Double-Spending: Spending the same digital value more than once.
* Operational Modes: Fully offline, intermittently offline and staged offline.
* Trust Anchors: Hardware-based, software-based or hybrid mechanisms that establish security.
* Central Ledger: The authoritative system that maintains transaction and balance records.

2. Important Technical Insights

* Offline transactions cannot always rely on real-time central verification.
* Different environments require different offline payment architectures.
* Secure Elements (SE) and Trusted Execution Environments (TEE) can protect sensitive operations.
* Cryptographic mechanisms help authenticate transactions and protect digital value.
* Offline systems must handle synchronization, device failure, fraud and double-spending.
* Privacy must be balanced with regulatory requirements such as Anti money laundering and Combating the financing of Terrorism.

3. Relevance to Continuum

1. Investigate device-to-device communication for offline transactions.
2. Design an offline transaction validation mechanism.
3. Research double-spending prevention techniques.
4. Explore hardware-backed cryptographic key storage.
5. Design local transaction storage and synchronization.
6. Investigate secure recovery mechanisms for lost or damaged devices.

4. Open Research Questions

* How can two devices authenticate an offline transaction?
* How can we prevent double-spending without real-time central verification?
* How should offline transactions synchronize after reconnection?
* How can digital value be securely stored on a device?
* What happens if a device containing offline funds is destroyed?

Key Takeaway: Continuum must be designed around secure offline transaction validation, double-spending prevention, device security and reliable synchronization.



Section 2: Key Technical Concepts

1. Offline Value Transfer

* Digital value is transferred directly between devices without contacting a central ledger.
* Uses local communication technologies such as NFC( Near field Communication : a short-range wireless technology that lets two electronic devices exchange data when brought within a few centimeters (typically 4 cm or less) of each other )
* Enables payments during internet outages.
* Requires local transaction validation and double-spending prevention.

2. Three Modes of Offline Operation

Mode	                                                    Description
Fully Offline	                       Transactions happen without requiring central synchronization.

Intermittently Offline	      Devices transact offline and periodically synchronize with the central system.

Staged Offline	              Payment instructions are exchanged offline, but funds become settled after online verification.

Continuum Decision: Intermittently Offline.

3. Security Architectures

* Hardware-based: Uses Secure Elements (SE) to protect cryptographic keys and sensitive operations.
* Software-based: Uses cryptography, authentication and software security mechanisms.
* Hybrid: Combines hardware protection with software controls.

Continuum Decision: Initially explore software-based security, with future investigation of hardware-backed key storage.

4. Risk-Based Design

Security controls must be incorporated during initial architecture design.

Important mechanisms:

* Maximum offline transaction limits.
* Maximum offline wallet balance.
* Transaction frequency limits.
* Offline validity periods.
* Device revocation.
* Lost-device recovery.

5. Important Security Concepts

* Authentication: Verifies whether a transaction is authorised.
* Integrity: Ensures transaction information has not been modified.
* Double-Spending: Prevents the same digital value from being spent multiple times.
* Synchronization: Transfers locally stored transaction records to the central system after reconnection.

Relevance to Continuum

1. Smartphone-to-payment-terminal communication using NFC.
2. Offline transaction validation.
3. Public-key cryptography and digital signatures.
4. Secure local transaction storage.
5. Double-spending prevention.
6. Periodic synchronization and reconciliation.
7. Offline transaction limits.

Key Takeaway: Continuum needs a secure local transaction protocol that supports payments without internet connectivity while controlling double-spending risks and enabling synchronization after reconnection.


___

Continuum – Offline Payment Architecture, Security & Design Considerations

1. Introduction to Offline Digital Payments

Traditional digital payment systems generally depend on continuous communication with a central payment server or settlement ledger.

When the central infrastructure becomes unavailable, transactions may fail even when users have working internet connections.

Continuum aims to address this limitation by enabling secure peer-to-peer digital value transfers without requiring every transaction to contact the central ledger.

Four Core Drivers of Offline Payments

1. Resilience: Maintain payment functionality during network outages, server failures and natural disasters.
2. Financial Inclusion: Support payments in regions with limited or unreliable internet connectivity.
3. Privacy: Provide appropriate transaction privacy while maintaining regulatory compliance.
4. Performance: Enable fast local transactions without depending on cloud-based communication for every payment.

⸻

2. Network Disconnection vs. Ledger Disconnection

2.1 Network Disconnection

Network disconnection occurs when a device cannot access the internet.

Example:

* Rahul is travelling in a remote village.
* His smartphone has no mobile network or Wi-Fi.
* He cannot communicate with the central payment server.

Here, the device itself has lost internet connectivity.

2.2 Ledger Disconnection

Ledger disconnection occurs when a device has active internet connectivity but cannot communicate with the central payment infrastructure.

Example:

* Rahul is in Bengaluru.
* His smartphone has an active 5G connection.
* However, the central payment server or intermediary API gateway is unavailable.
* His payment request fails despite working internet.

Possible causes:

* Central server crashes.
* DDoS attacks.
* Banking gateway outages.
* Telecommunications backbone failures.
* API gateway failures.
* Routing problems.

How Continuum Addresses This

Continuum should not depend exclusively on smartphone internet connectivity to determine whether payments can proceed.

It should also monitor backend availability.

If the central payment infrastructure becomes unavailable, Continuum should switch eligible transactions to its local peer-to-peer payment mechanism.

Circuit Breaker Pattern

A circuit breaker temporarily stops requests to a repeatedly failing backend.

Basic flow:

Check Internet Connectivity
          |
          v
    Internet Available?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
 Check      Offline
 Backend     Mode
 Health
      |
   +--+--+
   |     |
  UP    DOWN
   |     |
   v     v
Online  Offline
Mode    Mode

Circuit breaker states:

* Closed: Requests are allowed normally.
* Open: Requests are temporarily stopped because failures have crossed a threshold.
* Half-Open: A limited number of test requests are allowed to check whether the backend has recovered.

Application to Continuum: Trigger offline mode not only when internet connectivity is unavailable but also when backend health checks fail or repeated HTTP 5xx errors occur.

Priority: Essential.

⸻

3. Offline Payment Operational Modes

There are three major offline payment architectures.

3.1 Staged Offline

Definition

Staged Offline allows users to initiate transactions without internet connectivity, but received funds cannot be reused until the central ledger verifies and settles the transaction.

Working

Example:

Rahul pays ₹500 to a shopkeeper.

1. Rahul initiates the transaction.
2. The transaction instruction is stored locally.
3. The shopkeeper receives the pending payment message.
4. The shopkeeper cannot reuse the received amount.
5. Once internet connectivity returns, the transaction is uploaded.
6. The central ledger verifies Rahul’s available balance and transaction authenticity.
7. If valid, the transaction is settled.
8. The shopkeeper can now spend the received funds.

Why Can’t Received Money Be Reused?

The central ledger is unavailable during the transaction.

Therefore, the receiving device cannot independently establish that the sender has sufficient authorized funds or hasn’t already spent the same value.

Staged Offline takes a conservative approach by keeping the received payment unavailable until central verification.

Advantages

* Lower offline settlement risk.
* Central ledger validates available funds before settlement.
* Simpler risk management.

Disadvantages

* Received funds remain unavailable until synchronization.
* No immediate multi-hop value circulation.
* Poor usability during prolonged outages.

Main limitation: Single-Hop Bottleneck.

⸻

3.2 Intermittently Offline

Definition

Intermittently Offline allows recipients to immediately reuse received digital value for subsequent offline transactions, subject to predefined restrictions and periodic synchronization.

Working

Example:

Rahul has ₹1,000 in authorized offline spending capacity.

Transaction 1:

Rahul → Shopkeeper: ₹500

Transaction 2:

Shopkeeper → Vegetable Seller: ₹200

Transaction 3:

Vegetable Seller → Milk Seller: ₹100

All transactions happen without contacting the central ledger.

Each receiving device locally verifies the incoming transaction and updates its authorized offline spending state.

Why Is It Important?

It avoids the Staged Offline limitation where received funds remain frozen until synchronization.

It also avoids the unrestricted operation of Fully Offline systems.

Predefined Offline Restrictions

Intermittently Offline systems use predefined risk limits.

Illustrative Continuum parameters:

Restriction	Example Limit
Consecutive offline transactions	5
Maximum offline duration	7 days
Maximum single transaction	₹500
Maximum offline spending	₹2,000

These are proposed values for discussion, not finalized or universally accepted standards.

Why Are These Restrictions Necessary?

Consider a double-spending attack.

Rahul has ₹500.

He attempts to spend the same ₹500 with two different merchants while offline.

Both merchants might initially receive apparently valid payment records.

The central ledger cannot immediately detect the conflict.

Restrictions help limit the potential financial exposure.

Main advantage: Balances transaction usability and offline security.

⸻

3.3 Fully Offline

Definition

Fully Offline allows devices to perform consecutive peer-to-peer transactions without requiring mandatory periodic communication with the central ledger.

Working

Example:

Rahul → Shopkeeper → Vegetable Seller → Milk Seller → Another Merchant.

Transactions can continue even during prolonged network outages.

Advantages

* Maximum operational independence.
* Supports extended offline transactions.
* Strong resilience during prolonged communication failures.
* Supports multi-hop value circulation.

Disadvantages

* Greater double-spending exposure.
* Greater dependence on secure hardware.
* Difficult fraud detection without periodic synchronization.
* Lost-device recovery becomes challenging.

Important Security Consideration

Fully Offline does not mean unlimited or unrestricted spending.

It still requires appropriate security mechanisms, transaction limits and device protection.

⸻

3.4 Comparison of Three Modes

Feature	Staged Offline	Intermittently Offline	Fully Offline
Initial offline payment	Yes	Yes	Yes
Received value reusable	No	Yes	Yes
Multi-hop transactions	No	Limited	Supported
Central synchronization	Before reuse	Periodic	Not mandatory
Offline restrictions	Yes	Yes	Yes
Complexity	Lower	Medium	Higher
Offline fraud exposure	Lower	Controlled	Higher

Recommended Mode for Continuum

Intermittently Offline should be the core operational mode of Continuum.

It provides:

* Immediate reuse of received offline value.
* Multi-hop transaction support.
* Bounded offline spending.
* Periodic central reconciliation.
* Better usability than Staged Offline.
* Better risk control than unrestricted Fully Offline.

⸻

4. Consecutive Offline Transactions (Multi-Hop Value Circulation)

4.1 Definition

Multi-Hop Value Circulation is the ability of digital value to pass sequentially across multiple offline devices without requiring an intermediate connection to the central ledger.

Example:

Device A
   |
   | ₹500
   v
Device B
   |
   | ₹200
   v
Device C
   |
   | ₹100
   v
Device D

Each receiving device can reuse eligible received value for another offline transaction.

4.2 Why Is It Needed?

Consider a village experiencing a two-day internet outage.

Rahul pays a shopkeeper ₹500.

The shopkeeper needs to pay a vegetable supplier.

If the shopkeeper cannot reuse the received money, local commerce becomes difficult.

Multi-hop transactions allow money to circulate within the local economy.

4.3 How Does It Work?

1. Sender initiates a transaction.
2. Sender’s device generates a cryptographically authenticated transaction.
3. Transaction information is transferred using a local communication channel.
4. Receiver verifies the transaction’s authenticity.
5. Receiver checks transaction identifiers and applicable offline spending rules.
6. Receiver updates its local spendable state.
7. Received value becomes eligible for another offline transaction.

Important Technical Note

Cryptographic signature verification alone does not prevent double spending.

Continuum also needs:

* Unique transaction IDs.
* Secure local spending state.
* Transaction replay protection.
* Device-level spending restrictions.
* Hop limits.
* Time limits.
* Double-spending detection during synchronization.

⸻

5. What Happens When Internet Connectivity Is Restored?

The synchronization process differs across the three operational modes.

5.1 Staged Offline Synchronization

When connectivity returns:

1. Pending transaction messages are uploaded.
2. The central ledger verifies transaction authenticity.
3. The ledger checks whether the sender had sufficient available funds.
4. Valid transactions are settled.
5. The recipient’s received value becomes spendable.

Key Point: Central verification happens before the recipient can reuse the received funds.

5.2 Intermittently Offline Synchronization

When connectivity returns:

1. Devices upload their signed offline transaction logs.
2. The central ledger verifies cryptographic signatures.
3. Transaction IDs are checked for duplicates.
4. Transaction sequences are validated.
5. Double-spending attempts and suspicious activity are identified.
6. Local transaction records are reconciled with central ledger records.
7. Offline spending allowances are refreshed.
8. Transaction counters and expiration timers are reset according to policy.

What Is Reconciliation?

Reconciliation means comparing local transaction records with the authoritative central ledger to identify inconsistencies.

Example:

Rahul
  |
  | ₹500
  v
Shopkeeper
  |
  | ₹200
  v
Vegetable Seller
  |
  | ₹100
  v
Milk Seller

The central ledger verifies the transaction chain and resulting balances.

It must account for each transfer exactly once.

Key Point: Local settlement happens first; central reconciliation happens later.

5.3 Fully Offline Synchronization

Fully Offline does not require mandatory periodic synchronization for ordinary peer-to-peer transactions.

Devices may connect when users want to:

* Convert offline value into online bank or CBDC balances.
* Update transaction records.
* Access central financial services.
* Perform supported recovery operations.

The absence of mandatory synchronization increases operational independence but also increases security exposure.

⸻

6. Security Considerations

6.1 Double-Spending and Consecutive Hop Risk

Threat

Double spending occurs when the same digital value is spent more than once.

Example:

Rahul has ₹500.

             Rahul
            ₹500
           /     \
          /       \
       ₹500       ₹500
        /           \
     Shop A         Shop B

Both shops may receive apparently valid transactions even though Rahul has only ₹500.

Consecutive Hop Risk

A compromised device may inject counterfeit value into the offline payment network.

Example:

Compromised Device
        |
        v
      Shop A
        |
        v
      Shop B
        |
        v
      Shop C

The counterfeit value can propagate through multiple innocent merchants before synchronization detects the problem.

Countermeasures

* Maximum offline transaction value.
* Maximum cumulative offline spending.
* Maximum hop count.
* Maximum offline duration.
* Cryptographic signatures.
* Unique transaction IDs.
* Secure device storage.
* Periodic synchronization.
* Server-side anomaly detection.

Application to Continuum: Bound offline transaction activity to reduce the potential exposure from compromised devices.

⸻

6.2 Transaction Authentication and Local Finality

Staged Offline Threat

Staged Offline is instruction-based.

A malicious payer can create a payment instruction without actually having sufficient funds.

Example:

* Rahul has ₹0.
* Rahul sends a ₹500 payment instruction.
* Shopkeeper accepts the pending payment.
* Later, the central ledger rejects it.

The shopkeeper discovers that the payment cannot be settled.

Countermeasure: Value-Based Offline Transactions

Intermittently Offline systems should transfer previously authorized offline spending value rather than relying solely on payment instructions.

At the time of transfer:

* Sender’s authorized offline spending capacity is reduced.
* Receiver obtains authenticated transaction value.
* Local transaction records are updated.

This provides local transaction finality within the system’s offline trust model.

Important Distinction

A cryptographic signature proves authorization and authenticity.

It does not independently prove sufficient funds or prevent conflicting offline spends.

Continuum needs secure spending-state management in addition to cryptographic signatures.

⸻

6.3 Device Security and Hardware Tampering

Threat

An attacker compromises the smartphone or modifies the local application and storage.

Possible attacks:

* Modifying offline balances.
* Resetting transaction counters.
* Reusing previously spent value.
* Generating counterfeit transactions.
* Manipulating local transaction records.

Fully Offline systems are particularly vulnerable because they do not require periodic central reconciliation.

Historical Lesson

Older smartcard-based electronic cash systems depended heavily on tamper-resistant physical chips.

Compromising the hardware security boundary could potentially allow manipulation of stored value.

Countermeasures for Continuum

1. Hardware-backed cryptographic key storage.
2. Secure device authentication.
3. Tamper-resistant counters where available.
4. Cryptographically verifiable transaction logs.
5. Encrypted local storage.
6. Periodic synchronization.
7. Server-side fraud detection.

Recommendation: Avoid unrestricted Fully Offline operation for a general consumer ecosystem unless strong hardware assurance is available.

⸻

6.4 Lost or Destroyed Device Liability

Threat

Suppose Rahul has ₹5,000 in offline digital value.

Before synchronizing, his phone is:

* Lost.
* Stolen.
* Physically damaged.
* Permanently corrupted.

The unsynchronized offline value may become unrecoverable.

This resembles losing physical cash.

Countermeasure: Recovery and Escrow Policies

Continuum should define recovery rules.

Possible process:

1. User reports a lost device.
2. User completes identity verification.
3. System retrieves the last synchronized transaction records.
4. System checks the last known authorized balance.
5. It identifies known offline transactions.
6. Eligible value may be restored based on available evidence and recovery policy.

Important Challenge

If unsynchronized offline spending occurred, the central ledger may not know about it.

Restoring the entire last known balance could allow the same value to be spent twice.

Therefore, recovery must include:

* Transaction reconciliation.
* Device revocation.
* Identity verification.
* Risk assessment.
* Clearly defined liability policies.

Recovery of all unsynchronized value cannot be guaranteed.

⸻

7. Limitations and Research Gaps

7.1 Liquidity vs. Risk Dilemma

This is the fundamental trade-off in offline payment architecture.

Staged Offline

Advantages:

* Conservative settlement model.
* Central verification before received funds become spendable.

Limitations:

* Received value remains frozen.
* Multi-hop circulation is unavailable.
* Prolonged outages reduce usability.

Fully Offline

Advantages:

* Maximum operational independence.
* Supports extended multi-hop transactions.
* No mandatory periodic central authorization.

Limitations:

* Greater double-spending exposure.
* Greater hardware security requirements.
* More difficult fraud detection.

Intermittently Offline

Provides a middle ground.

It supports:

* Immediate reuse of received value.
* Bounded offline transactions.
* Periodic synchronization.
* Controlled fraud exposure.

Continuum Recommendation: Adopt Intermittently Offline as the core operational model.

⸻

7.2 Historical Adoption Failures

Historical offline e-cash systems such as Mondex and Geldkarte faced adoption challenges.

Major Problems

1. Specialized Hardware

Users had to carry dedicated cards or readers.

2. Lack of Interoperability

Different payment systems did not always work across merchant terminals.

3. Loading and Unloading Friction

Users needed to manually load or unload separate electronic purses.

4. Lost-Device Risk

Users feared losing their stored digital value if a physical card was damaged or lost.

Lessons for Continuum

* Use existing smartphones.
* Avoid proprietary hardware requirements.
* Support interoperable transaction protocols.
* Provide a unified balance experience.
* Implement automatic background synchronization.
* Design clear recovery policies.

⸻

7.3 Privacy vs. Accountability Conflict

Problem

Physical cash provides a degree of transaction privacy.

Offline digital transactions also aim to preserve some privacy.

However, financial systems must address:

* Money laundering.
* Terrorist financing.
* Stolen funds.
* Counterfeit transactions.
* Financial fraud.

Completely anonymous offline transactions make tracing suspicious transaction chains difficult.

On the other hand, collecting excessive information creates privacy concerns.

Recommended Approach

* Proportionate transaction limits.
* Data minimization.
* Appropriate identity verification.
* Required transaction records.
* Risk-based monitoring.
* Regulatory AML/CFT compliance.

The goal is to balance user privacy and financial accountability.

⸻

8. Senior Engineer Observations and Proposed Improvements

These are potential architectural improvements for Continuum beyond the basic three-mode model.

8.1 Dynamic/Adaptive Offline Modes

Concept

Instead of treating Staged, Intermittently Offline and Fully Offline as completely static choices, Continuum can explore dynamically adjusting offline policies according to system conditions.

Proposed Architecture

Normal Operation:

* Intermittently Offline mode.
* Maximum offline duration: 7 days.
* Maximum offline hops: 5.

Emergency Operation:

* A declared regional disaster or communication blackout occurs.
* The central authority issues a signed emergency policy.
* Devices verify the policy’s authenticity.
* Eligible devices apply the updated restrictions.

Example:

Parameter	Normal Policy	Emergency Policy
Offline duration	7 days	14 days
Maximum hops	5	8

These values are illustrative.

Security Requirements

* Digitally signed policy updates.
* Policy expiration.
* Version control.
* Rollback protection.
* Preloaded emergency policies for disconnected devices.
* Risk assessment before relaxing limits.

Important: Devices cannot receive a new policy while disconnected. Emergency policies must be distributed beforehand or through an available local communication mechanism.

⸻

8.2 Liquidity Fragmentation (Two Wallets Problem)

Definition

Liquidity fragmentation occurs when online and offline balances are maintained separately, creating confusion and limiting usability.

Example:

ONLINE WALLET
₹5,000
OFFLINE WALLET
₹1,000

Rahul wants to pay ₹1,500 while offline.

Although he has ₹5,000 online, only ₹1,000 is authorized for offline spending.

This creates a poor user experience.

Proposed Solution: Unified Balance Experience

Continuum should provide a unified balance interface.

Users should not need to manually manage two separate wallets.

Automatic Background Top-Ups

When the device is online:

1. Continuum checks the available authorized balance.
2. It requests additional offline spending capacity when appropriate.
3. The backend authorizes a predefined amount.
4. The device securely stores the necessary offline credentials and spending state.
5. The authorized offline amount is accounted for in the central ledger.

Possible triggers:

* Device charging.
* Wi-Fi connectivity.
* Low offline spending capacity.
* User-defined preferences.

Important Accounting Rule

Offline spending capacity must be reserved or otherwise accounted for in the central ledger.

Example:

Rahul has ₹5,000.

Continuum authorizes ₹1,000 for offline spending.

The same ₹1,000 must not remain available for unrestricted online spending.

This prevents duplication of spending capacity.

⸻

9. Important Architectural Recommendations for Continuum

9.1 Ledger-Outage Resilience

Application:
Detect backend health-check failures and HTTP 5xx errors in addition to network disconnection.

Technology:

* Connectivity monitoring.
* Backend health checks.
* Circuit breaker pattern.
* Local transaction processing.

Priority: Essential.

9.2 Intermittently Offline as Core Mode

Application:
Allow recipients to immediately reuse received offline value within predefined limits.

Technology:

* Local transaction verification.
* Offline spending counters.
* Hop limits.
* Time-to-live restrictions.
* Periodic synchronization.

Priority: Essential.

9.3 Zero-Friction User Experience

Application:
Run natively on existing smartphones with a unified balance view.

Technology:

* Unified wallet interface.
* Encrypted local storage.
* Automatic synchronization.
* Background offline-capacity management.

Priority: Essential.

9.4 Local Handshake Optimization

Application:
Reduce local transaction communication latency.

Target:
Approximately 300–500 milliseconds for the local handshake, subject to device and protocol conditions.

Technology:

* NFC.
* BLE.
* Compact binary payloads.
* Efficient cryptographic verification.

Priority: Optional for MVP, essential for production use cases requiring high throughput.

9.5 Tiered Privacy and Compliance

Application:
Support different wallet limits and risk controls according to verification status and applicable regulations.

Technology:

* Risk-based transaction limits.
* Appropriate KYC verification.
* Data minimization.
* Audit trails.
* AML/CFT monitoring.

Priority: Optional for MVP, essential for production.

⸻

10. Recommended Continuum Architecture

Based on the discussed concepts, the following architecture is proposed.

              CONTINUUM APP
                    |
                    v
         CONNECTIVITY DETECTION
                    |
                    v
          BACKEND HEALTH CHECK
                    |
              +-----+-----+
              |           |
           Available   Unavailable
              |           |
              v           v
         ONLINE MODE   OFFLINE MODE
              |           |
              |           v
              |     LOCAL TRANSACTION
              |       INITIATION
              |           |
              |           v
              |     CRYPTOGRAPHIC
              |      VERIFICATION
              |           |
              |           v
              |     OFFLINE SPENDING
              |        VALIDATION
              |           |
              |           v
              |     SECURE LOCAL
              |       STORAGE
              |           |
              +-----+-----+
                    |
                    v
             TRANSACTION LOGS
                    |
                    v
           INTERNET RESTORED
                    |
                    v
             SYNCHRONIZATION
                    |
                    v
             RECONCILIATION
                    |
                    v
            DOUBLE-SPENDING
               DETECTION
                    |
                    v
          REFRESH OFFLINE LIMITS

This is a high-level conceptual architecture. A production implementation needs a precise protocol for offline authorization, value transfer, conflict handling and settlement.

⸻

11. Essential Concepts to Remember

Concept	Meaning
Network Disconnection	Device cannot access the internet.
Ledger Disconnection	Device has internet but cannot reach the central payment ledger.
Staged Offline	Received payment cannot be reused until central verification.
Intermittently Offline	Received value can be reused within predefined restrictions.
Fully Offline	Transactions continue without mandatory periodic synchronization.
Multi-Hop	Digital value passes across multiple offline devices.
Double Spending	Same digital value is spent more than once.
Local Finality	Transaction is accepted locally without waiting for central settlement.
Reconciliation	Local transaction records are compared with central ledger records.
Circuit Breaker	Temporarily stops requests to a failing backend.
Hop Limit	Restricts the number of consecutive offline transfers.
Time-to-Live	Defines how long offline authorization remains valid.
Liquidity Fragmentation	Separate online and offline balances create usability problems.
Hardware Tampering	Unauthorized manipulation of device security or stored state.
Device Recovery	Recovering eligible funds after device loss or damage.
Tiered Privacy	Applying proportionate privacy and compliance controls based on risk and wallet limits.

⸻

12. Final Architectural Decisions for Continuum

Component	Recommended Approach
Core operational mode	Intermittently Offline
Backend failure detection	Network + health checks
Failure handling	Circuit breaker
Local communication	NFC / BLE
Transaction authentication	Digital signatures
Local storage	Encrypted persistent storage
Device security	Hardware-backed keys where available
Spending controls	Value, hop and time limits
Transaction identification	Unique transaction IDs
Transaction records	Cryptographically verifiable logs
Synchronization	Automatic background synchronization
Reconciliation	Central ledger validation
User experience	Unified balance
Offline capacity	Pre-authorized spending allowance
Recovery	Identity verification and reconciliation
Emergency handling	Signed adaptive policies

13. Final Conclusion

Continuum aims to create a resilient digital payment infrastructure that continues functioning even when the central payment infrastructure becomes unavailable.

Its central architectural idea is to enable locally verified peer-to-peer value transfers while maintaining appropriate security and periodic synchronization.

The Intermittently Offline model provides a practical balance between transaction usability and financial risk.

By supporting multi-hop value circulation, backend-outage resilience, secure local transaction processing, automatic synchronization and a unified user experience, Continuum aims to make digital payments more resilient during network failures, infrastructure outages and emergencies.

Core Design Principle

“Payments should not stop just because the central ledger is temporarily unavailable.”



