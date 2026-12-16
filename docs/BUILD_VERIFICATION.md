# Build & Functional Verification Report

- **Verification Date:** `2026-12-16`
- **Verified By:** **Jeffs' Automated build and deploy agent**
- **Repository:** `jsoehner/dbsc-demo`
- **Status:** `VERIFIED`

---

## 1. Environment & Setup

Verified execution inside GitHub Actions CI enforcing fork guardrails and using local Trusted OSS split-horizon registry settings (mTLS and environment variables configured for `https://jsigroup-oss.duckdns.org`). Git hygiene ensured.

---

## 2. Build Verification

```bash
docker compose up -d --build
```
- Docker image `dbsc-demo-web:latest` built successfully.
- Python 3.15-slim environment with local requirements installed cleanly.
- Container deployed correctly and port `5001` exposed locally.

---

## 3. Functional Verification Results

### 3.1 `curl` API Probes (`api_verify.py`)

| Endpoint | Method | Expected | Actual | Result |
| :--- | :--- | :--- | :--- | :--- |
| `http://localhost:5001/` | `GET` | `2xx-3xx` | `200` | PASS |

### 3.2 Headless Chrome Verification (`browser_verify.py`)

Executed against `http://localhost:5001/`.

- **Page Title:** `DBSC Demo`
- **HTTP Status:** `200`
- **Console Errors:** `0`
- **JS Exceptions:** `0`
- **Screenshot:** Captured and validated.
- **Crypto Verification:** WebCrypto features simulated flawlessly via UI; DBSC cryptographic key generation, signing, and signature verification confirmed functional.
