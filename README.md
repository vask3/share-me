# 🏺 GroupPot USDC

**A shared treasury for friends, powered by USDC on Base Sepolia.**
Everyone chips in, nobody can spend alone, and a small on-chain game keeps things fun.

![Network](https://img.shields.io/badge/network-Base%20Sepolia-0052FF)
![Chain ID](https://img.shields.io/badge/chain%20ID-84532-1f8a7a)
![Solidity](https://img.shields.io/badge/solidity-%5E0.8.20-363636)
![License](https://img.shields.io/badge/license-MIT-f0b43c)
![Status](https://img.shields.io/badge/status-testnet%20only-b4412f)

> ⚠️ **Testnet project.** This code has not been audited and has known design limitations (see [Security considerations](#-security-considerations)). Do not use it with real funds.

---

## 📖 Table of contents

1. [What is GroupPot?](#-what-is-grouppot)
2. [How it works](#-how-it-works)
3. [Features](#-features)
4. [Deployed addresses](#-deployed-addresses)
5. [Quick start](#-quick-start)
6. [Step-by-step usage guide](#-step-by-step-usage-guide)
7. [The King of the Treasury game](#-the-king-of-the-treasury-game)
8. [Voting rules in detail](#-voting-rules-in-detail)
9. [Smart contract reference](#-smart-contract-reference)
10. [Frontend overview](#-frontend-overview)
11. [Security considerations](#-security-considerations)
12. [Known limitations](#-known-limitations)
13. [FAQ and troubleshooting](#-faq-and-troubleshooting)
14. [Roadmap](#-roadmap)
15. [License](#-license)

---

## 🎯 What is GroupPot?

GroupPot is a small decentralized app (dApp) for managing **shared money inside a group of people**: a trip fund, a team lunch budget, a flat-mate kitty, a gaming clan treasury.

Instead of trusting one person to hold the cash, the money sits in a **smart contract**. Funds can only leave the contract in two ways:

- the group **votes** to pay an expense (more than 50% of members must approve), or
- a player wins the built-in **King of the Treasury** mini-game.

The project has two parts:

| Part | File | What it does |
| --- | --- | --- |
| Smart contract | `GroupPotUSDC.sol` | Holds the USDC, tracks members, runs voting and the game |
| Web page | `grouppot.html` | A single-file interface that talks to the contract through MetaMask |

---

## ⚙️ How it works

Every deposit is split automatically into two pots:

```text
                    ┌──────────────────────────────┐
   Member deposit ─▶│  90%  →  Safe Vault          │──▶ spent only by group vote
   (USDC)           │  10%  →  Game Pot            │──▶ won by the "King" in the mini-game
                    └──────────────────────────────┘
```

```mermaid
flowchart LR
    A[Connect wallet] --> B[Join the group]
    B --> C[Deposit USDC]
    C --> D{Split 90 / 10}
    D --> E[Safe Vault]
    D --> F[Game Pot]
    E --> G[Propose expense]
    G --> H[Members vote]
    H -->|more than 50 percent approve| I[USDC paid out automatically]
    F --> J[Bid to become King]
    J -->|nobody outbids for 1 hour| K[King claims the Game Pot]
```

---

## ✨ Features

- **Group membership.** Join yourself, or have an existing member add you.
- **USDC deposits.** Real ERC-20 flow: `approve` first, then `deposit`. The web page handles both steps.
- **Automatic 90/10 split.** 90% goes to the Safe Vault, 10% goes to the Game Pot.
- **Expense proposals.** Any member can propose paying a given amount to a given address.
- **Majority voting.** An expense is paid out automatically the moment it collects more than 50% of member approvals.
- **King of the Treasury.** A bidding game with a 1-hour timer and a winner-takes-the-pot prize.
- **Live dashboard.** Balances, member count, current king, a live countdown, and the list of all expenses.
- **Plain-language interface.** Every section of the page explains what it does.

---

## 📍 Deployed addresses

| Item | Value |
| --- | --- |
| Network | Base Sepolia |
| Chain ID | `84532` (hex `0x14a34`) |
| GroupPot contract | `0x80f45DD1C2ADfeCe05d4Ce516A6a4A2bFa043952` |
| USDC (Base Sepolia) | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` |
| USDC decimals | `6` |

Explorer: <https://sepolia.basescan.org>

> 🔔 **Never send USDC directly to the GroupPot address from your wallet.** The contract only counts money that arrives through `deposit()`. A plain transfer will not be recorded and the funds will most likely be stuck. Always deposit through the web page.

---

## 🚀 Quick start

### Requirements

- A desktop browser with the **MetaMask** extension installed
- A little **Base Sepolia ETH** for transaction fees (free from a faucet)
- Some **test USDC** (free from Circle's faucet)

### 1. Get test funds

1. **Base Sepolia ETH.** Search for "Base Sepolia faucet" (for example the Coinbase Developer Platform or Alchemy faucets).
2. **Test USDC.** Go to <https://faucet.circle.com>, choose **Base Sepolia**, paste your wallet address.

### 2. Add the USDC token to MetaMask (optional but handy)

In MetaMask choose **Import tokens**, select Base Sepolia, and paste the USDC address from the table above.

### 3. Open the app

Open `grouppot.html` directly in your browser. No build step, no server, no install.

> If you host it online (GitHub Pages, Vercel, Netlify), wallets are less likely to show a "suspicious site" warning than when the file is opened from your disk.

### 4. Connect

Click **Connect MetaMask**. The page will ask MetaMask to switch to Base Sepolia if you are on another network.

---

## 🧭 Step-by-step usage guide

### Join the group

Click **Join the group**. You are now a member and can deposit and vote.
Existing members can also add you: they paste your address into **Add member**.

### Deposit USDC

1. Type an amount, for example `10`.
2. Click **Approve and deposit**.
3. MetaMask asks for **two confirmations**:
   - **Step 1 of 2:** permission for the contract to move exactly that amount of your USDC.
   - **Step 2 of 2:** the deposit itself.

With a `10` USDC deposit, `9` goes to the Safe Vault and `1` goes to the Game Pot.

### Propose an expense

Fill in a title, the recipient's address, and the amount in USDC, then click **Propose expense**.
The amount cannot be larger than the current Safe Vault balance.

### Vote and pay out

1. Click **Load expenses** to see every proposal and its number (`#0`, `#1`, ...).
2. Type the expense number and click **Approve expense**.
3. When approvals exceed half of the members, the contract **pays the recipient immediately** in the same transaction as the deciding vote.

### Play the game

See the next section.

---

## 👑 The King of the Treasury game

A small side game played with the Game Pot.

**Rules**

1. Any member can **claim the throne** by bidding more USDC than the current bid.
2. The bid is transferred into the contract and added to the Game Pot.
3. A **1-hour timer** starts (and restarts with every new bid).
4. If nobody outbids the king before the timer ends, the king can click **Claim prize** and receives the **entire Game Pot**.
5. After a prize is claimed the game resets: no king, bid back to `0`.

**Example**

| Event | Game Pot |
| --- | --- |
| Members deposit 100 USDC in total | 10 |
| Alice bids 2 | 12 |
| Bob bids 3 | 15 |
| One hour passes with no new bid | 15 |
| Bob claims the prize | Bob receives 15, pot resets to 0 |

Alice does not get her 2 USDC back. All bids go into the pot.

---

## 🗳️ Voting rules in detail

- Each member has **one vote per expense**, and cannot vote twice on the same expense.
- Proposing an expense does **not** count as a vote. The proposer must approve it like everyone else.
- An expense is paid when `approvals × 2 > number of members`.

| Members | Approvals needed |
| --- | --- |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |
| 10 | 6 |

- The member count is read **at the moment of each vote**, so adding members later raises the number of approvals required.
- The Safe Vault balance is checked both when the expense is proposed and when it is paid. If other expenses drained the vault in between, the final approval fails with `Insufficient safe balance`.
- Paid expenses are marked `executed` and cannot be paid twice.

---

## 📜 Smart contract reference

**File:** `GroupPotUSDC.sol` · **License:** MIT · **Solidity:** `^0.8.20`

### Constructor

```solidity
constructor(address _usdcToken, address[] memory _initialMembers)
```

Sets the USDC token (immutable), records the deployer as `creator`, and registers the deployer plus any initial members.

### State

| Variable | Type | Meaning |
| --- | --- | --- |
| `usdc` | `IERC20` (immutable) | The USDC token used by the pot |
| `creator` | `address` (immutable) | The deployer |
| `members` | `address[]` | List of all members |
| `isMember` | `mapping(address => bool)` | Membership lookup |
| `contributed` | `mapping(address => uint256)` | Total deposited per member (raw USDC units) |
| `gameWins` | `mapping(address => uint256)` | Number of prizes won per member |
| `safeVaultBalance` | `uint256` | Accounting balance of the Safe Vault |
| `gamePotBalance` | `uint256` | Accounting balance of the Game Pot |
| `expenses` | `Expense[]` | All proposals |
| `hasApproved` | `mapping(uint256 => mapping(address => bool))` | Who voted on which expense |
| `currentKing` / `kingBid` / `kingDeadline` | `address` / `uint256` / `uint256` | Game state |

### Functions

| Function | Who can call | Description |
| --- | --- | --- |
| `joinGroup()` | Anyone | Adds the caller as a member |
| `addMember(address)` | Members | Adds another address as a member |
| `deposit(uint256 amount)` | Members | Pulls USDC from the caller, splits 90/10 |
| `proposeExpense(string, address, uint256)` | Members | Creates an expense proposal |
| `approveExpense(uint256 id)` | Members | Votes for an expense, pays it out at majority |
| `claimThrone(uint256 bid)` | Members | Bids to become the king, restarts the 1-hour timer |
| `claimKingPrize()` | The current king | Withdraws the Game Pot after the timer ends |
| `getMembers()` | Anyone (view) | Returns all member addresses |
| `getExpensesCount()` | Anyone (view) | Returns the number of proposals |

### Events

`MemberJoined`, `Deposited`, `ExpenseProposed`, `ExpensePaid`, `NewKing`, `KingPrizeClaimed`

### Amounts and rounding

USDC uses **6 decimals**, so `1 USDC = 1_000_000` raw units. The game share is computed as `amount / 10` with integer division, so tiny deposits round down (a deposit of `9` raw units gives `0` to the Game Pot and `9` to the Safe Vault).

---

## 🖥️ Frontend overview

`grouppot.html` is a single self-contained file.

| Topic | Details |
| --- | --- |
| Web3 library | [ethers.js](https://docs.ethers.org/v6/) `6.13.4`, loaded from the jsDelivr CDN |
| Wallet | MetaMask (`window.ethereum`) |
| Fonts | Bricolage Grotesque and Figtree from Google Fonts, with system fallbacks |
| Network handling | Automatically requests a switch to Base Sepolia (`0x14a34`) |
| Allowance handling | Checks the current USDC allowance and only asks for `approve` when it is too low, for the exact amount needed |
| Safety | Titles from the blockchain are HTML-escaped before display |
| Language | Interface text is in Bulgarian |

To run it offline or make it more durable, download the ethers bundle and the fonts and reference them locally instead of the CDNs.

---

## 🔐 Security considerations

**What the contract does well**

- ✅ No owner or admin with special powers. The `creator` address is stored but has no privileges.
- ✅ No function lets one person withdraw the Safe Vault alone.
- ✅ State is updated before external token transfers in the payout and prize functions.
- ✅ Solidity 0.8 protects arithmetic from overflow and underflow.
- ✅ The web page requests an allowance for the exact amount, not unlimited.

**What it does not do**

- ❌ **No audit.** Nobody independent has reviewed this code.
- ❌ **Not verified on BaseScan** unless you verify it yourself, so wallets may flag it as unknown.

---

## ⚠️ Known limitations

These are design choices of the current version, and the reason it is **testnet only**.

1. **Open membership.** `joinGroup()` has no restrictions. Anyone who knows the contract address can become a member.
2. **Sybil attack on voting.** Votes are counted per address, not per person. Someone who creates several accounts can reach a majority alone, propose an expense to themselves, and drain the Safe Vault.
3. **Any member can add members.** `addMember` is not limited to the creator, which makes limitation 2 easier.
4. **Moving quorum.** The member count is read at vote time, not proposal time, so adding members changes how many approvals an open proposal needs.
5. **No exit and no refunds.** A member cannot withdraw their deposit, and members cannot be removed. Inactive accounts keep raising the approval threshold.
6. **Game can be cheaply won.** A member can bid a tiny amount, wait an hour, and collect the whole Game Pot, including the 10% from everyone's deposits. Outbid kings are not refunded.
7. **Timer does not lock bidding.** `claimThrone` does not check the deadline, so after the hour passes another member can still outbid the king before the king claims the prize.
8. **Zero-amount expenses** are allowed.
9. **Immutable.** There is no upgrade mechanism. A fix requires deploying a new contract at a new address.

---

## ❓ FAQ and troubleshooting

**The wallet shows "This site shows signs of phishing".**
Wallets flag new, unknown pages and unverified contracts, and the pattern (connect, switch network, token approval) looks like wallet-drainer sites. Use a separate test account with test funds, verify the contract on BaseScan, and host the page on a normal domain.

**"Not a group member".**
Click **Join the group** first. Deposits, proposals, votes and the game all require membership.

**The deposit fails or MetaMask shows a gas error.**
You probably lack Base Sepolia ETH, or you do not have enough test USDC. Check both.

**"Bid higher than current king".**
Your bid must be strictly greater than the current bid shown in the King section.

**"Timer still running" when claiming the prize.**
The 1-hour countdown has not finished yet.

**"You are not the king".**
Only the current king can claim, and someone may have outbid you.

**"Not enough USDC in safe vault".**
The proposed amount is larger than the Safe Vault. Remember only 90% of deposits go there.

**The numbers did not update.**
Click **Refresh data**.

**Will this work forever?**
No. Base Sepolia is a test network and can be reset or shut down, which would erase the contract and its funds. The test USDC has no value.

**Can I use it with real money?**
Not in the current form. See [Known limitations](#-known-limitations). A production version needs a hardened contract and an independent audit, and would be deployed on a main network with the real USDC address.

---

## 🛣️ Roadmap

- [ ] Restrict `joinGroup` to invited addresses or approval by existing members
- [ ] Limit `addMember` to the creator or to a vote
- [ ] Snapshot the member count when an expense is proposed
- [ ] Allow members to leave and withdraw their unspent share
- [ ] Refund outbid kings, or enforce a minimum bid increment
- [ ] Block new bids after the deadline until the prize is claimed
- [ ] Reject zero-amount expenses and add proposal expiry
- [ ] Verify the contract on BaseScan
- [ ] Independent security audit
- [ ] Language switcher (Bulgarian / English) in the web page

---

## 📄 License

Released under the **MIT License**.

```text
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files, to deal in the software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the
software, subject to the inclusion of the original copyright notice and this
permission notice in all copies or substantial portions of the software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

Add your name and year in a separate `LICENSE` file when you publish the repository.
