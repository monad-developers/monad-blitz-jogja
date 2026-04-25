# 🍋 LeMon Finance

Protokol lending/borrowing di Monad Testnet. Deposit MON, pinjam USDC, semua instan.

**Hackathon:** Monad Blitz Jogja 2026

---

## Tech Stack

- **Frontend:** TanStack Start (React) + TanStack Router, Query, Form, Table
- **UI:** ShadcnUI + Tailwind CSS
- **Database:** Drizzle ORM + Neon (PostgreSQL)
- **Web3:** Wagmi v2 + Viem v2
- **Smart Contract:** Solidity + Foundry
- **Chain:** Monad Testnet (Chain ID: 10143)

---

## Fitur MVP

- **Supply** — Deposit Mock MON sebagai collateral
- **Borrow** — Pinjam Mock USDC (LTV 70%)
- **Health Factor** — Indikator keamanan posisi secara real-time
- **Faucet** — Claim token testnet langsung dari app
- **Speed Banner** — Perbandingan kecepatan Monad vs chain lain

---

## Cara Jalanin

```bash
# Install dependencies
cd web
npm install

# Jalanin dev server
npm run dev
```

### Environment Variables

Buat file `.env.local` di dalam folder `web/`:

```env
DATABASE_URL=postgresql://...   # Neon connection string
NEXT_PUBLIC_LEMON_CORE=0x...    # Contract address LeMonCore
NEXT_PUBLIC_MOCK_MON=0x...      # Contract address MockMON
NEXT_PUBLIC_MOCK_USDC=0x...     # Contract address MockUSDC
```

---

## Smart Contracts

| Contract | Fungsi |
|---|---|
| `LeMonCore.sol` | Main lending logic (supply, borrow, repay, withdraw) |
| `MockMON.sol` | Token collateral + faucet |
| `MockUSDC.sol` | Token yang dipinjam |

### Logic Utama

- **Harga MON:** $50 (hardcoded untuk demo)
- **LTV:** 70%
- **Health Factor:** `(Collateral × Harga × LTV) / Debt`
- Health Factor < 1 = posisi bisa dilikuidasi

### Deploy Contract

```bash
# Foundry
forge script script/Deploy.s.sol --rpc-url https://testnet-rpc.monad.xyz --broadcast
```

---

## Monad Testnet

| | |
|---|---|
| Network | Monad Testnet |
| RPC | `https://testnet-rpc.monad.xyz` |
| Chain ID | `10143` |
| Symbol | `MON` |
| Explorer | `https://testnet.monadexplorer.com` |

---

## Struktur Folder

```
web/
├── app/
│   ├── routes/          # Halaman (index, supply, borrow, faucet)
│   ├── components/      # UI components
│   ├── hooks/           # Custom hooks Web3
│   ├── lib/             # Wagmi config, contract ABI, utils
│   └── server/db/       # Drizzle schema + koneksi Neon
contracts/
├── src/                 # Solidity files
├── script/              # Deploy scripts
└── test/                # Contract tests
```

---

## Timeline Eksekusi

| Jam | Target |
|---|---|
| 14.00–15.00 | Deploy smart contract ke Monad Testnet |
| 15.00–16.30 | Build UI dashboard, modal supply & borrow |
| 16.30–17.30 | Koneksi UI ke contract (Wagmi) |
| 17.30–18.00 | Testing + siapkan demo |

---

## Pitch (2 Menit)

1. **Problem** — Lending Web3 lambat dan UI-nya ribet
2. **Solution** — LeMon pakai Monad biar transaksi terasa instan
3. **Proof** — Demo deposit + borrow terkonfirmasi < 1 detik
4. **Vision** — Bawa DeFi ke user retail tanpa hambatan teknis
