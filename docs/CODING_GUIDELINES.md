# NFT Marketplace - Comprehensive Coding Guidelines

## Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Frontend Guidelines](#frontend-guidelines)
5. [Smart Contract Guidelines](#smart-contract-guidelines)
6. [Testing Standards](#testing-standards)
7. [CI/CD Pipeline](#cicd-pipeline)

---

## Project Overview

Full-stack decentralized NFT marketplace enabling minting, buying, selling, and trading NFTs.

**Core Technologies:**
- Frontend: React 18+, TypeScript, Vite, TailwindCSS
- Smart Contracts: Solidity 0.8.x, Hardhat
- Web3: ethers.js v6, wagmi, RainbowKit
- State: Zustand
- Testing: Vitest, Jest, Hardhat
- Quality: ESLint (Airbnb), Prettier, Solhint

---

## Technology Stack

### Frontend
- React 18+, TypeScript 5+, Vite
- TailwindCSS, ethers.js v6, wagmi, RainbowKit
- Zustand, React Router v6, React Query, Zod

### Smart Contracts
- Solidity 0.8.20+, Hardhat, OpenZeppelin
- Hardhat Deploy, Gas Reporter, Slither

### Tools
- ESLint, Prettier, Solhint, Husky, lint-staged, Commitlint

---

## Project Structure

```
nft-marketplace/
├── frontend/
│   ├── src/
│   │   ├── components/     # UI components
│   │   │   ├── common/    # Generic (Button, Input)
│   │   │   ├── layout/    # Layout (Header, Footer)
│   │   │   └── nft/       # NFT-specific
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom hooks
│   │   ├── stores/        # Zustand stores
│   │   ├── services/      # API/blockchain services
│   │   ├── utils/         # Utilities
│   │   ├── types/         # TypeScript types
│   │   ├── constants/     # Constants
│   │   └── styles/        # Global styles
│   └── tests/
├── contracts/
│   ├── src/               # Contract sources
│   ├── test/              # Contract tests
│   ├── scripts/           # Deployment scripts
│   └── deploy/            # Hardhat deploy
├── docs/
└── .github/               # CI/CD workflows
```

---

## Frontend Guidelines

### Naming Conventions

**Files:**
- Components: `NFTCard.tsx`, `MarketplaceGrid.tsx` (PascalCase)
- Hooks: `useNFTData.ts`, `useWallet.ts` (camelCase + use prefix)
- Utils: `formatPrice.ts`, `validateAddress.ts` (camelCase)
- Types: `NFT.types.ts`, `User.types.ts` (PascalCase)
- Constants: `API_ENDPOINTS.ts`, `CONTRACT_ADDRESSES.ts` (UPPER_SNAKE_CASE)

**Code:**
```typescript
// Variables: camelCase
const nftPrice = 1.5;
const userAddress = '0x...';

// Constants: UPPER_SNAKE_CASE
const MAX_SUPPLY = 10000;

// Functions: camelCase, verb-first
const fetchNFTMetadata = async (tokenId: number) => {};

// Booleans: is/has/should prefix
const isLoading = false;
const hasPermission = true;

// Event handlers: handle prefix
const handleMintClick = () => {};

// Components: PascalCase
const NFTCard: React.FC<NFTCardProps> = () => {};

// Types/Interfaces: PascalCase
interface NFTMetadata { name: string; }
type WalletStatus = 'connected' | 'disconnected';
```

### Component Structure

```typescript
import React, { useState, useEffect, useCallback } from 'react';
import { useQuery } from '@tanstack/react-query';
import { Button } from '@/components/common';
import { useNFTStore } from '@/stores/nftStore';
import { NFT } from '@/types/NFT.types';

// 1. Props interface
interface NFTCardProps {
  nft: NFT;
  onBuy?: (tokenId: number) => void;
  className?: string;
}

// 2. Component
export const NFTCard: React.FC<NFTCardProps> = ({ nft, onBuy, className = '' }) => {
  // 3. Hooks (state, context, custom)
  const [isHovered, setIsHovered] = useState(false);
  const { addToCart } = useNFTStore();
  
  const { data, isLoading } = useQuery({
    queryKey: ['nft', nft.tokenId],
    queryFn: () => fetchNFT(nft.tokenId),
  });

  // 4. Effects
  useEffect(() => {}, []);

  // 5. Handlers
  const handleBuyClick = useCallback(() => {
    onBuy?.(nft.tokenId);
  }, [nft.tokenId, onBuy]);

  // 6. Early returns
  if (isLoading) return <div>Loading...</div>;
  if (!data) return null;

  // 7. Render
  return (
    <div className={className}>
      <img src={data.image} alt={data.name} />
      <Button onClick={handleBuyClick}>Buy</Button>
    </div>
  );
};
```

### TypeScript Best Practices

```typescript
// Interfaces for objects
interface NFT {
  tokenId: number;
  owner: string;
  price: bigint;
}

// Types for unions
type WalletStatus = 'connected' | 'disconnected' | 'connecting';

// Enums for fixed sets
enum NFTCategory {
  Art = 'ART',
  Music = 'MUSIC',
}

// Type guards over assertions
const isValidPrice = (value: unknown): value is number => {
  return typeof value === 'number' && value > 0;
};

// Zod for runtime validation
import { z } from 'zod';

const NFTSchema = z.object({
  tokenId: z.number(),
  owner: z.string(),
});
```

### State Management (Zustand)

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface NFTStore {
  nfts: NFT[];
  cart: NFT[];
  addToCart: (nft: NFT) => void;
  clearCart: () => void;
}

export const useNFTStore = create<NFTStore>()(
  devtools(
    persist(
      (set) => ({
        nfts: [],
        cart: [],
        addToCart: (nft) => set((state) => ({ cart: [...state.cart, nft] })),
        clearCart: () => set({ cart: [] }),
      }),
      { name: 'nft-store' }
    )
  )
);
```

### Web3 Integration

```typescript
import { useAccount, useContractWrite, useWaitForTransaction } from 'wagmi';
import { parseEther } from 'viem';

export const useBuyNFT = () => {
  const { address } = useAccount();
  
  const { write, data: txData } = useContractWrite({
    address: CONTRACT_ADDRESSES.marketplace,
    abi: NFT_MARKETPLACE_ABI,
    functionName: 'buyNFT',
  });

  const { isLoading, isSuccess } = useWaitForTransaction({
    hash: txData?.hash,
  });

  const buyNFT = (tokenId: number, price: string) => {
    if (!address) throw new Error('Wallet not connected');
    write({ args: [BigInt(tokenId)], value: parseEther(price) });
  };

  return { buyNFT, isLoading, isSuccess };
};
```

### Performance

```typescript
// Memo for expensive components
export const NFTCard = React.memo<NFTCardProps>(({ nft }) => {
  // ...
});

// useMemo for calculations
const sortedNFTs = useMemo(() => 
  nfts.sort((a, b) => Number(b.price - a.price)),
  [nfts]
);

// useCallback for handlers
const handleBuy = useCallback((id: number) => {
  buyNFT(id);
}, [buyNFT]);

// Lazy loading
const NFTDetails = lazy(() => import('@/components/nft/NFTDetails'));
```

---

## Smart Contract Guidelines

### Contract Structure

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

/**
 * @title NFTMarketplace
 * @notice Marketplace for NFT trading
 */
contract NFTMarketplace is ERC721, Ownable, ReentrancyGuard {
    // 1. Type declarations
    using PriceCalculator for uint256;

    // 2. Constants (UPPER_SNAKE_CASE)
    uint256 public constant MAX_SUPPLY = 10_000;
    uint256 public constant PLATFORM_FEE = 250; // 2.5%

    // 3. Immutable
    address public immutable feeRecipient;

    // 4. State variables (camelCase)
    uint256 public totalMinted;
    mapping(uint256 => Listing) private _listings;

    // 5. Structs/Enums
    struct Listing {
        uint256 tokenId;
        address seller;
        uint256 price;
        bool isActive;
    }

    // 6. Events (PascalCase, past tense)
    event NFTListed(uint256 indexed tokenId, address indexed seller, uint256 price);
    event NFTSold(uint256 indexed tokenId, address indexed buyer, uint256 price);

    // 7. Errors (PascalCase)
    error InvalidPrice();
    error NotTokenOwner();
    error InsufficientPayment();

    // 8. Modifiers (camelCase)
    modifier onlyTokenOwner(uint256 tokenId) {
        if (ownerOf(tokenId) != msg.sender) revert NotTokenOwner();
        _;
    }

    // 9. Constructor
    constructor(address _feeRecipient) ERC721("NFT", "NFT") {
        feeRecipient = _feeRecipient;
    }

    // 10. External functions
    function buyNFT(uint256 tokenId) external payable nonReentrant {
        Listing memory listing = _listings[tokenId];
        if (!listing.isActive) revert ListingNotActive();
        if (msg.value < listing.price) revert InsufficientPayment();
        
        _listings[tokenId].isActive = false;
        _transfer(listing.seller, msg.sender, tokenId);
        
        emit NFTSold(tokenId, msg.sender, listing.price);
    }

    // 11. Public/Internal/Private functions
}
```

### Security Best Practices

```solidity
// ✅ Checks-Effects-Interactions
function withdraw(uint256 amount) external {
    require(balances[msg.sender] >= amount);  // Check
    balances[msg.sender] -= amount;           // Effect
    payable(msg.sender).transfer(amount);     // Interaction
}

// ✅ ReentrancyGuard
function buyNFT() external payable nonReentrant { }

// ✅ Custom errors (gas efficient)
error InsufficientBalance(uint256 available, uint256 required);

// ✅ Access control
import "@openzeppelin/contracts/access/AccessControl.sol";

bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");

function mint() external onlyRole(MINTER_ROLE) { }
```

### Gas Optimization

```solidity
// ✅ Use uint256 (unless packing)
uint256 public count;

// ✅ Pack storage
struct User {
    address wallet;   // 20 bytes
    uint96 balance;   // 12 bytes (same slot)
}

// ✅ Immutable for constructor values
address public immutable owner;

// ✅ Constants for fixed values
uint256 public constant MAX = 10_000;

// ✅ Cache array length
uint256 length = items.length;
for (uint256 i; i < length; ) {
    unchecked { ++i; }
}

// ✅ Calldata for read-only params
function process(uint256[] calldata data) external { }

// ✅ Custom errors over require
if (msg.sender != owner) revert Unauthorized();
```

---

## Testing Standards

### Frontend Testing (Vitest)

```typescript
import { describe, it, expect, beforeEach } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { NFTCard } from './NFTCard';

describe('NFTCard', () => {
  const mockNFT = {
    tokenId: 1,
    owner: '0x123',
    price: BigInt(1000),
  };

  it('renders NFT details', () => {
    render(<NFTCard nft={mockNFT} />);
    expect(screen.getByText('NFT #1')).toBeInTheDocument();
  });

  it('calls onBuy when button clicked', () => {
    const onBuy = vi.fn();
    render(<NFTCard nft={mockNFT} onBuy={onBuy} />);
    fireEvent.click(screen.getByText('Buy'));
    expect(onBuy).toHaveBeenCalledWith(1);
  });
});
```

### Smart Contract Testing (Hardhat)

```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("NFTMarketplace", function () {
  let marketplace, owner, buyer;

  beforeEach(async function () {
    [owner, buyer] = await ethers.getSigners();
    const Marketplace = await ethers.getContractFactory("NFTMarketplace");
    marketplace = await Marketplace.deploy(owner.address);
  });

  it("should list NFT", async function () {
    await marketplace.listNFT(1, ethers.parseEther("1"));
    const listing = await marketplace.getListing(1);
    expect(listing.price).to.equal(ethers.parseEther("1"));
  });

  it("should buy NFT", async function () {
    await marketplace.listNFT(1, ethers.parseEther("1"));
    await marketplace.connect(buyer).buyNFT(1, { value: ethers.parseEther("1") });
    expect(await marketplace.ownerOf(1)).to.equal(buyer.address);
  });
});
```

---

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
name: CI/CD

on: [push, pull_request]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test
      - run: npm run build

  contracts:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx hardhat compile
      - run: npx hardhat test
      - run: npx hardhat coverage
```

### Pre-commit Hooks (Husky)

```json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.sol": ["solhint", "prettier --write"]
  }
}
```

---

## Common Pitfalls

### Frontend
- ❌ Not handling async errors
- ❌ Missing dependencies in useEffect
- ❌ Not memoizing expensive calculations
- ❌ Improper BigInt handling
- ❌ Not validating user input

### Smart Contracts
- ❌ Reentrancy vulnerabilities
- ❌ Integer overflow (pre-0.8)
- ❌ Not using checks-effects-interactions
- ❌ Unbounded loops
- ❌ Missing access control

---

## Additional Resources

- [React Best Practices](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Solidity Docs](https://docs.soliditylang.org)
- [OpenZeppelin](https://docs.openzeppelin.com)
- [Hardhat](https://hardhat.org/docs)
