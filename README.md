# FilRead - Decentralized Blogging Platform

[![GitHub license](https://img.shields.io/github/license/Ayomisco/FilRead)](https://github.com/Ayomisco/FilRead/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/Ayomisco/FilRead)](https://github.com/Ayomisco/FilRead/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/Ayomisco/FilRead)](https://github.com/Ayomisco/FilRead/pulls)

FilRead is a blogging platform on the Filecoin Calibration testnet, built by a team for the Filecoin Orbit bootcamp. Posts live in a Solidity contract, images are stored through Lighthouse, and you sign in with a wallet.

[Live site](https://fil-read.vercel.app/) · [Demo video](https://www.loom.com/share/d91bc5fe04cb4ff3b71ec192c1b893d3) · [Pitch deck](https://drive.google.com/file/d/1kS7gJLCyrXvVVhDdF1q8OdCWmAN1AzV7/view?usp=sharing) · [Figma](https://www.figma.com/design/Wh6O2YmKeTcizzYnfFnLg6?fuid=1491199782904345262&prev-plan-id=1491199785264063794&prev-plan-type=team&prev-selected-view=recentsAndSharing)

## What the contract does

- Registers users and stores their profile
- Creates, updates and deletes posts
- Records comments, likes and read sessions, and awards points for each

Contract on Calibration: `0x24aEAE7fEF8714E9cF2946d4d1b6b698D3D73123`

## Tech stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS, Quill, ethers v6, Supabase
- **Contract**: Solidity, Hardhat, Filecoin EVM (Calibration)
- **Storage**: Lighthouse / IPFS

## Known limitations

This is hackathon code and has not been audited. What we would change:

- Profile emails are written on-chain, where they are public and permanent. They belong off-chain.
- Full post content is stored in contract storage. Storing only the IPFS CID would be far cheaper.
- Likes aren't limited to one per user and read sessions are self-reported, so points can be farmed.
- Deleting a post hides it, but its content stays readable on-chain.

## 📚 Project Structure

```
FilRead/
├── frontend/         # Next.js frontend application
│   ├── app/         # Next.js app directory
│   ├── components/  # Reusable UI components
│   ├── hooks/      # Custom React hooks
│   ├── lib/        # Utility functions
│   ├── public/     # Static assets
│   └── utils/      # Helper functions
│
└── Smart Contracts/ # Smart contract development
    ├── contracts/   # Solidity contracts
    ├── deploy/      # Deployment scripts
    └── tasks/       # Hardhat tasks
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 LTS or higher)
- npm (v9 or higher) or yarn
- MetaMask or similar Web3 wallet
- Lighthouse API Keys
- Smart contract deployment tools

### Installation

1. Clone the repository:

```bash
git clone https://github.com/drimescodes/FilRead.git
```

2. Install dependencies:

```bash
cd frontend
npm install
```

3. Set up environment variables:
   Create a `.env.local` file in the frontend directory with the following variables:

```
# Smartcontract
PRIVATE_KEY=your testnet prive key

# Frontend
NEXT_PUBLIC_LIGHTHOUSE_API_KEY=e
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

4. Start the development server:

```bash
npm run dev
```

## 🤝 Contributing

We welcome contributions from the community! Please follow these guidelines:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](Smart%20Contracts/LICENSE) file for details.

## 👥 Team

FilRead is developed and maintained by the CADS Team:

- Core Developers: [Simeth](https://github.com/simeth-sol) [ayomisco](https://github.com/Ayomisco), [drimescodes](https://github.com/drimescodes/)
- Design: @collins
