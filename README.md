CONTINUUM

Resilient Offline Digital Payment Infrastructure

Digital Payments. Without Connectivity Barriers.

1. Overview

Continuum is an offline digital payment infrastructure designed to enable digital transactions in areas with limited, unreliable or unavailable internet connectivity.

Unlike conventional digital payment systems that depend on continuous internet access, Continuum introduces a decentralized communication layer that allows nearby devices to relay encrypted payment requests to a central ledger through Bluetooth.

The system combines peer-to-peer communication, hybrid encryption, offline transaction management and centralized validation to provide a reliable payment experience during network interruptions.

2. Problem Statement

Digital payment systems generally depend on continuous connectivity to communicate with centralized banking infrastructure.

However, users in remote areas, rural regions, underground locations and areas experiencing network outages may be unable to complete digital payments.

Major challenges include:

* Dependency on continuous internet connectivity.
* Payment failures during network interruptions.
* Lack of reliable communication between offline devices and centralized servers.
* Security risks associated with offline transaction storage.
* Duplicate transaction submissions and replay attacks.
* Double-spending risks during offline transactions.

3. Proposed Solution

Continuum introduces a Bluetooth-assisted distributed communication architecture.

When a sender does not have internet connectivity, their device generates an encrypted payment packet and broadcasts it to nearby devices using Bluetooth.

Nearby devices act as relay nodes. Devices without internet can temporarily store the packet, while internet-connected devices forward it to the Continuum Central Ledger.

The Central Ledger validates the transaction, prevents duplicate processing and maintains transaction records.

The transaction response is subsequently delivered to the original sender through the available communication network.

4. System Architecture

The proposed architecture consists of four major components:

A. Sender Device

* Generates payment requests.
* Creates unique transaction identifiers.
* Encrypts payment information.
* Digitally signs transaction packets.
* Broadcasts packets to nearby devices through Bluetooth.

B. Bluetooth Relay Network

* Discovers nearby devices.
* Receives encrypted payment packets.
* Forwards packets to multiple nearby devices.
* Temporarily stores packets when internet connectivity is unavailable.
* Does not have access to sensitive payment information.

C. Internet Gateway

* Identifies available internet connectivity.
* Forwards encrypted payment packets to the Central Ledger.
* Receives transaction responses.
* Relays acknowledgements to the original sender.

D. Central Ledger

* Decrypts incoming transaction packets.
* Verifies digital signatures.
* Validates transaction information.
* Checks transaction expiry.
* Prevents duplicate transaction processing.
* Maintains transaction records and statuses.

5. Transaction Workflow

1. The sender creates a payment request without requiring internet connectivity.
2. The payment information is encrypted using hybrid encryption.
3. The sender digitally signs the transaction packet.
4. The encrypted packet is transmitted to multiple nearby devices through Bluetooth.
5. Internet-connected devices forward the packet to the Central Ledger.
6. The Central Ledger decrypts and validates the transaction.
7. Duplicate transaction submissions are identified.
8. Valid transactions proceed through the payment validation and settlement process.
9. The Central Ledger generates a transaction response.
10. The response reaches the original sender through Bluetooth relay devices.

6. Security Architecture

Security and privacy are fundamental components of Continuum.

6.1 Hybrid Encryption

Continuum uses a hybrid encryption approach to protect sensitive payment information.

Proposed cryptographic components:

* AES-256-GCM for symmetric encryption.
* ECC-based ECDH for secure key establishment.
* Digital signatures for transaction authentication.

The payment packet remains encrypted while travelling through relay devices.

Relay devices can identify that an encrypted payment packet exists but cannot access the sender identity, receiver identity or transaction amount.

6.2 Duplicate Transaction Prevention

Multiple internet-connected devices may forward the same transaction packet to the Central Ledger.

Continuum addresses this using unique transaction identifiers and MongoDB unique indexes.

Each transaction receives a unique identifier. The Central Ledger ensures that the same transaction cannot be independently processed multiple times.

6.3 Replay Attack Prevention

Continuum uses:

* Transaction expiry using TTL validation.
* Persistent transaction-state tracking.
* Unique transaction identifiers.
* Duplicate request detection.

Previously processed transactions cannot be executed again, even if a relay device retransmits an old packet.

7. Offline Transaction Management

Offline transactions are maintained locally until they can reach the Central Ledger.

The system follows a controlled offline transaction model.

Proposed controls include:

* Bounded offline spending limits.
* Maximum consecutive offline transactions.
* Transaction expiry.
* Local transaction storage.
* Synchronization and reconciliation.

Important: Offline acceptance does not represent final settlement. Transactions remain pending until successfully validated by the Central Ledger.

The offline double-spending prevention mechanism is still under design.

8. Technology Stack

Component	Technology
Mobile Application	React Native
Backend	Node.js, Express.js
Database	MongoDB
Database ODM	Mongoose
Local Storage	SQLite
Communication	Bluetooth
Encryption	AES-256-GCM
Key Establishment	ECC / ECDH
Authentication	Digital Signatures
API Communication	HTTPS

9. Major Objectives

1. Develop a digital payment infrastructure that works during internet connectivity interruptions.
2. Implement Bluetooth-based communication between nearby devices.
3. Develop a secure transaction packet forwarding mechanism.
4. Prevent duplicate transaction processing and replay attacks.
5. Maintain transaction consistency through centralized validation and reconciliation.
6. Explore bounded offline spending mechanisms to minimize double-spending risks.

10. Current Development Status

Module	Status
Offline payment architecture	Proposed
Bluetooth relay communication	Proposed
Hybrid encryption	Selected design
Digital signatures	Selected design
Duplicate transaction prevention	MongoDB unique index selected
Replay protection	TTL + transaction-state validation selected
Central Ledger	Planned
Offline double-spending prevention	Under design
Transaction reconciliation	Planned

11. Future Scope

* Multi-hop Bluetooth relay networking.
* Improved gateway discovery and selection.
* Secure offline spending authorization.
* Advanced double-spending prevention.
* Distributed transaction verification.
* Integration with existing digital payment infrastructure.
* Scalability across larger peer-to-peer networks.

12. Vision

Continuum aims to make digital payments resilient to connectivity interruptions.

By combining decentralized communication with centralized transaction validation, the project explores a future where users do not necessarily need direct internet access to initiate a digital payment.

CONTINUUM — Keeping Payments Moving, Even When Connectivity Doesn’t.