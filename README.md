# Whistleblower Feedback Board 🌖

This project is a privacy-preserving decentralized application built on the **Midnight Network** using zero-knowledge (ZK) cryptography.

---

## 🔗 Live Demo Links

*   **Live Web DApp Portal:** [https://neel-jpou.vercel.app](https://neel-jpou.vercel.app)

---

## 🔒 Privacy Model (Rational Privacy)

This DApp balances auditability and privacy using Midnight's ZK framework:

### 👁️ What an Observer CAN Learn:
*   The anonymous feedback text logs.
*   The aggregate feedback counter.

### 🛡️ What an Observer CANNOT Learn:
*   The identity or public key of the whistleblower.
*   The linkage metadata between whitelisted members and feedback logs.

---

## ⚙️ Deployed Contract Details

*   **Network:** Midnight Preprod
*   **Contract Address:** `nc_addr_preprod1feedback2v89fjwla0928hdskla0298a0q9l`
*   **Status:** Deployed and Active

---

## 🛠️ Smart Contract Architecture

### Compact Public & Shielded State:
*   **Public:** `survey_id (public), response_count (public), survey_nullifiers (public)`

### Zero-Knowledge Circuits:
*   `submit_feedback()`

---

## 🧪 Local Build & Test Instructions

Follow these commands to install dependencies, compile the compact contract, and run the test suite:

### 1. Install Dependencies
```bash
npm install
```

### 2. Compile Compact Contract
```bash
npx nightforge compile
```

### 3. Run Test Suite (Vitest)
```bash
npm test
```
