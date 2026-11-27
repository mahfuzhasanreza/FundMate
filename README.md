# FundMate

**FundMate** is a peer-to-peer lending and crowdfunding platform. Borrowers post loan requests, lenders compete with offers, and both sides manage the resulting agreement (repayment schedule, receipts, shared documents and live chat) in one place. Anyone can also start a crowdfunding campaign and collect donations through an online payment gateway.

This repository is the **umbrella monorepo** for the project. Each part lives in its own repository and is linked here as a git submodule.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black)

---

## Repositories

| Project | Description | Stack | Live | Repository |
| --- | --- | --- | --- | --- |
| 🌐 **Client** | Public web app for borrowers, lenders, campaign creators and donors | React · Vite · Tailwind · Firebase Auth · Socket.IO | [yourfundmate.vercel.app](https://yourfundmate.vercel.app) | [**fundmate-client →**](https://github.com/mahfuzhasanreza/fundmate-client) |
| 🛠️ **Admin** | Dashboard for monitoring loans, agreements, campaigns and donations | React · Vite · Tailwind | [fundmate-console.vercel.app](https://fundmate-console.vercel.app) | [**fundmate-admin →**](https://github.com/mahfuzhasanreza/fundmate-admin) |
| ⚙️ **Server** | REST and real-time API shared by both front ends | Node.js · Express · MongoDB · Socket.IO | [fundmate-server-six.vercel.app](https://fundmate-server-six.vercel.app) | [**fundmate-server →**](https://github.com/mahfuzhasanreza/fundmate-server) |

### 🚀 Live Demo

| App | URL |
| --- | --- |
| Client | https://yourfundmate.vercel.app |
| Admin panel | https://fundmate-console.vercel.app |
| API | https://fundmate-server-six.vercel.app |

> Both the client and the admin panel offer a **guest login**, so you can try them without creating an account.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Users
        BL(("Borrowers &<br/>Lenders"))
        DN(("Campaign creators<br/>& Donors"))
        AD(("Admins"))
    end

    subgraph Frontends
        C["fundmate-client<br/>React SPA<br/>(Vercel)"]
        A["fundmate-admin<br/>React SPA<br/>(Vercel)"]
    end

    subgraph Backend
        S["fundmate-server<br/>Express REST API<br/>+ Socket.IO"]
    end

    FB["Firebase<br/>Authentication"]
    DB[("MongoDB Atlas")]
    SSL["SSLCommerz<br/>Payment Gateway"]

    BL --> C
    DN --> C
    AD --> A
    C -- sign in --> FB
    C -- REST / WebSocket --> S
    A -- REST --> S
    S --> DB
    S -- payment session --> SSL
```

---

## Core Workflows

### Peer-to-peer loan

```mermaid
flowchart LR
    A["Loan request<br/>posted"] --> B["Lenders<br/>send offers"]
    B --> C["Borrower<br/>accepts one"]
    C --> D["Agreement +<br/>repayment plan"]
    D --> E["Monthly receipts<br/>reviewed by lender"]
    E --> F["Loan<br/>repaid"]
```

### Crowdfunding

```mermaid
flowchart LR
    A["Campaign<br/>created"] --> B["Donor pays via<br/>SSLCommerz"]
    B --> C["Donation<br/>recorded"]
    C --> D["Campaign progress<br/>updated"]
```

---

## Key Features

- **Loan marketplace** – loan requests with attachments, competing lender offers and one-click acceptance
- **Loan agreements** – generated amortised repayment schedule, receipt uploads, paid/rejected tracking and PDF export
- **Real-time chat** – borrower–lender messaging per agreement over Socket.IO
- **Shared documents** – a document vault per agreement where deleting a file needs both parties to agree
- **Crowdfunding** – campaigns with goals, stories, images and urgency levels, plus donations through SSLCommerz
- **Authentication** – Firebase email/password, Google and GitHub sign-in, plus a guest demo account
- **Admin panel** – platform oversight with a read-only guest mode

---

## Getting Started

Clone the monorepo together with all three projects:

```bash
git clone --recurse-submodules https://github.com/mahfuzhasanreza/FundMate.git
cd FundMate
```

If you already cloned it without submodules:

```bash
git submodule update --init --recursive
```

Then run each project in its own terminal:

```bash
# 1. API server  → http://localhost:5000
cd fundmate-server && npm install && npm run dev

# 2. Client app  → http://localhost:3000
cd fundmate-client && npm install && npm run dev

# 3. Admin panel → http://localhost:5173
cd fundmate-admin && npm install && npm run dev
```

Each project needs its own `.env` file. See the README in each repository for the required variables.

### Updating submodules

Pull the latest commit of every project:

```bash
git submodule update --remote --merge
git add fundmate-client fundmate-admin fundmate-server
git commit -m "Update submodules"
```

---

## Repository Layout

```
FundMate/
├── fundmate-client/   → submodule: github.com/mahfuzhasanreza/fundmate-client
├── fundmate-admin/    → submodule: github.com/mahfuzhasanreza/fundmate-admin
├── fundmate-server/   → submodule: github.com/mahfuzhasanreza/fundmate-server
├── .gitmodules
└── README.md
```

---

## Author

**Mahfuz Hasan Reza** – [@mahfuzhasanreza](https://github.com/mahfuzhasanreza)
