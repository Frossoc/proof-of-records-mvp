# Proof of Records

### A Biosphere infrastructure module built on IOTA

## MVP Demo

Turn spreadsheets into canonical JSON proofs with deterministic SHA-256 hashes and verifiable on-chain anchoring.

This MVP demonstrates the full flow:


Excel → Upload → Generate Proof → Verify → On-chain Anchor → Explorer Verification
The proof object is created via an IOTA Move smart contract and produces a verifiable on-chain object ID and transaction digest.

---

## What This MVP Shows

- Deterministic SHA-256 hashing of structured spreadsheet data  
- Canonical JSON proof bundle generation  
- Local hash verification  
- On-chain anchoring (IOTA testnet)  
- Explorer-based transaction verification  

---

## Flow Overview

### 01 — Excel Input (Source Data)
Structured marine plastic cleanup records in spreadsheet format.

![01 — Excel Input](./screenshots/01-excel.png)

---

### 02 — Application Home
Entry point of the Proof of Records interface.

![02 — Home](./screenshots/02-home.png)

---

### 03 — Upload Interface (Empty State)
User prepares to upload Excel/CSV file.

![03 — Upload Empty](./screenshots/03-upload-empty.png)

---

### 04 — File Selection
Selecting the spreadsheet to generate a proof.

![04 — File Picker](./screenshots/04-file-picker.png)

---

### 05 — Raw Preview & Column Mapping
Spreadsheet preview with required field mapping.

![05 — Upload Preview & Mapping](./screenshots/05-upload-preview-mapping.png)

---

### 06 — Proof Summary Generated
Deterministic hash, proof units, issuer, timestamp.

![06 — Proof Summary](./screenshots/06-proof-summary.png)

---

### 07 — Verify Interface
User verifies local hash consistency and prepares on-chain comparison.

![07 — Verify Form](./screenshots/07-verify-form.png)

---

### 08 — Local & On-Chain Verification Results
- Local hash match  
- On-chain match  
- Explorer link generated  

![08 — Verification Results](./screenshots/08-verify-results.png)

---

### 09 — IOTA Explorer Transaction
On-chain transaction confirmation in IOTA Explorer (testnet).

![09 — IOTA Explorer](./screenshots/09-iota-explorer-tx.png)

---

## Technical Highlights

- Canonical JSON serialization  
- Deterministic hashing  
- On-chain reference anchoring  
- Explorer verification via transaction digest  
- Separation between proof generation and proof validation  
- IOTA Move smart contract-based proof object creation  

---

## Status

Functional MVP — deterministic proof generation and on-chain anchoring fully operational (IOTA testnet).

Further improvements planned:
- Improved UI contrast
- Enhanced object linking
- Production network support
- Public proof bundle hosting

---

## Repository Purpose

This repository contains only demonstration materials (screenshots) for the MVP.

Core logic and private implementation remain in a separate repository.

---