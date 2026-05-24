# Obex – Encrypted Cloud Storage

A cloud storage platform with end-to-end hybrid RSA/AES encryption. Files are encrypted client-side before upload — the server never sees plaintext data or private keys.

## Features

- **Hybrid encryption**: AES-256-GCM for files + RSA-4096-OAEP for key wrapping
- **Zero-knowledge architecture**: private keys never leave the client
- **Multi-factor authentication**: password (bcrypt) + Face ID + fingerprint (WebAuthn/FIDO2)
- **Liveness detection**: anti-spoofing via Eye Aspect Ratio (EAR)
- **Data integrity**: RSA-PSS signatures + GCM authentication tags
- **Quota management**: atomic MongoDB transactions prevent race conditions
- **Admin panel**: user management, quota control, audit logs
- **Rate limiting**: brute-force protection (5 attempts / 5 min)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Tailwind CSS, Vite |
| Backend | Node.js, Express 5, TypeScript |
| Database | MongoDB |
| Cryptography | node-forge, Node.js crypto, WebAuthn |
| Auth | JWT (HS256), bcrypt, WebAuthn/FIDO2 |

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB instance

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/obex-cloud.git
cd obex-cloud
npm install
```

### Configuration

Create a `.env` file:

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB_NAME=Crypto
SESSION_SECRET=your-strong-secret
PORT=3000
NODE_ENV=development
```

### Run

```bash
npm run dev
```

## How Encryption Works

1. Client generates RSA-4096 key pair at registration
2. Private key is stored locally, encrypted with AES-256-CBC derived from user password (PBKDF2, 310k iterations)
3. On upload: file → AES-256-GCM → encrypted AES key → RSA-OAEP → server
4. On download: server returns ciphertext → RSA decrypts AES key → AES-GCM decrypts file

## Authors

- Kohil Islam
- Hamouda Mohamed Radhi  
- Mekhaldi Mohamed Khalil
- Mesbout Lyna
- Amar-Khodja Manyl

*USTHB – Faculté d'Informatique, 2025/2026*
