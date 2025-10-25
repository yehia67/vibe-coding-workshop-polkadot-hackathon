# NFT Marketplace - Database Structure

## Architecture Overview

```
Smart Contract (Solidity) → The Graph Subgraph → GraphQL API → PostgreSQL + IPFS
```

**Data Flow:**
1. **On-chain**: NFT ownership, listings, sales (Solidity contracts)
2. **The Graph**: Indexes blockchain events into queryable GraphQL
3. **IPFS**: Stores NFT metadata, images, and media files
4. **PostgreSQL**: Off-chain data (user profiles, cache, analytics)

---

## Core Entities

### 1. Users
- Wallet-based authentication
- Profile data (username, bio, avatar)
- Social links, verification status
- Trading statistics

### 2. NFTs
- Token ID, contract address, chain ID
- Owner and creator references
- IPFS metadata and media hashes
- Attributes/traits with rarity scores

### 3. Collections
- Smart contract details
- Creator, category, royalties
- Floor price, total volume
- Verification status

### 4. Listings
- Fixed price or auction
- Price, currency, duration
- Blockchain transaction sync
- Status tracking

### 5. Offers
- Item or collection offers
- Price, expiration, status
- Bidding history

### 6. Transactions
- Complete sale history
- Blockchain event sync
- Fees (platform + royalty)
- Transfer tracking

### 7. Metadata (IPFS)
- Content registry
- File details (size, type, dimensions)
- Pin status tracking
- Gateway URLs

### 8. Activities
- Activity feed (mint, list, sale, transfer)
- User and NFT timelines
- Price history

---

## Database Schema (PostgreSQL)

### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  wallet_address VARCHAR(42) UNIQUE NOT NULL,
  username VARCHAR(50) UNIQUE,
  bio TEXT,
  avatar_ipfs_hash VARCHAR(100),
  is_verified BOOLEAN DEFAULT FALSE,
  total_sales DECIMAL(20,8) DEFAULT 0,
  items_owned INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_users_wallet ON users(wallet_address);
```

### Collections Table
```sql
CREATE TABLE collections (
  id UUID PRIMARY KEY,
  contract_address VARCHAR(42) UNIQUE NOT NULL,
  chain_id INTEGER NOT NULL,
  creator_id UUID REFERENCES users(id),
  name VARCHAR(100) NOT NULL,
  symbol VARCHAR(20) NOT NULL,
  image_ipfs_hash VARCHAR(100),
  category_id UUID REFERENCES categories(id),
  floor_price DECIMAL(20,8),
  total_volume DECIMAL(20,8) DEFAULT 0,
  royalty_percentage DECIMAL(5,2) DEFAULT 0,
  is_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_collections_contract ON collections(contract_address, chain_id);
```

### NFTs Table
```sql
CREATE TABLE nfts (
  id UUID PRIMARY KEY,
  token_id VARCHAR(100) NOT NULL,
  collection_id UUID REFERENCES collections(id),
  contract_address VARCHAR(42) NOT NULL,
  chain_id INTEGER NOT NULL,
  owner_id UUID REFERENCES users(id),
  creator_id UUID REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  metadata_ipfs_hash VARCHAR(100) NOT NULL,
  image_ipfs_hash VARCHAR(100) NOT NULL,
  animation_ipfs_hash VARCHAR(100),
  is_minted BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(contract_address, token_id, chain_id)
);
CREATE INDEX idx_nfts_collection ON nfts(collection_id);
CREATE INDEX idx_nfts_owner ON nfts(owner_id);
```

### NFT Attributes Table
```sql
CREATE TABLE nft_attributes (
  id UUID PRIMARY KEY,
  nft_id UUID REFERENCES nfts(id) ON DELETE CASCADE,
  trait_type VARCHAR(100) NOT NULL,
  trait_value VARCHAR(255) NOT NULL,
  rarity_score DECIMAL(10,4),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_attributes_nft ON nft_attributes(nft_id);
CREATE INDEX idx_attributes_trait ON nft_attributes(trait_type, trait_value);
```

### Listings Table
```sql
CREATE TABLE listings (
  id UUID PRIMARY KEY,
  nft_id UUID REFERENCES nfts(id) ON DELETE CASCADE,
  seller_id UUID REFERENCES users(id) ON DELETE CASCADE,
  listing_type VARCHAR(20) NOT NULL, -- 'fixed_price', 'auction'
  price DECIMAL(20,8) NOT NULL,
  currency VARCHAR(10) DEFAULT 'ETH',
  start_time TIMESTAMP NOT NULL,
  end_time TIMESTAMP,
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'sold', 'cancelled'
  transaction_hash VARCHAR(66),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_listings_nft ON listings(nft_id);
CREATE INDEX idx_listings_status ON listings(status);
```

### Offers Table
```sql
CREATE TABLE offers (
  id UUID PRIMARY KEY,
  nft_id UUID REFERENCES nfts(id) ON DELETE CASCADE,
  offerer_id UUID REFERENCES users(id) ON DELETE CASCADE,
  price DECIMAL(20,8) NOT NULL,
  currency VARCHAR(10) DEFAULT 'WETH',
  expiration_time TIMESTAMP NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_offers_nft ON offers(nft_id);
```

### Transactions Table
```sql
CREATE TABLE transactions (
  id UUID PRIMARY KEY,
  transaction_hash VARCHAR(66) UNIQUE NOT NULL,
  block_number BIGINT NOT NULL,
  block_timestamp TIMESTAMP NOT NULL,
  nft_id UUID REFERENCES nfts(id),
  from_user_id UUID REFERENCES users(id),
  to_user_id UUID REFERENCES users(id),
  transaction_type VARCHAR(20) NOT NULL, -- 'mint', 'sale', 'transfer'
  price DECIMAL(20,8),
  currency VARCHAR(10),
  platform_fee DECIMAL(20,8),
  royalty_fee DECIMAL(20,8),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_transactions_hash ON transactions(transaction_hash);
CREATE INDEX idx_transactions_nft ON transactions(nft_id);
```

### Metadata (IPFS) Table
```sql
CREATE TABLE metadata (
  id UUID PRIMARY KEY,
  ipfs_hash VARCHAR(100) UNIQUE NOT NULL,
  content_type VARCHAR(50) NOT NULL, -- 'nft_metadata', 'image', 'video'
  file_size BIGINT,
  mime_type VARCHAR(100),
  metadata_json JSONB,
  pin_status VARCHAR(20) DEFAULT 'pinned',
  gateway_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_metadata_hash ON metadata(ipfs_hash);
```

### Activities Table
```sql
CREATE TABLE activities (
  id UUID PRIMARY KEY,
  activity_type VARCHAR(30) NOT NULL, -- 'mint', 'list', 'sale', 'transfer'
  nft_id UUID REFERENCES nfts(id) ON DELETE CASCADE,
  from_user_id UUID REFERENCES users(id),
  to_user_id UUID REFERENCES users(id),
  price DECIMAL(20,8),
  currency VARCHAR(10),
  transaction_hash VARCHAR(66),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_activities_nft ON activities(nft_id);
CREATE INDEX idx_activities_created ON activities(created_at DESC);
```

### Favorites Table
```sql
CREATE TABLE favorites (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  nft_id UUID REFERENCES nfts(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, nft_id)
);
CREATE INDEX idx_favorites_user ON favorites(user_id);
```

### Categories Table
```sql
CREATE TABLE categories (
  id UUID PRIMARY KEY,
  name VARCHAR(50) UNIQUE NOT NULL,
  slug VARCHAR(50) UNIQUE NOT NULL,
  icon_url VARCHAR(255),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## The Graph Subgraph Schema

```graphql
type NFT @entity {
  id: ID! # contract_address-token_id
  tokenId: BigInt!
  contract: Collection!
  owner: User!
  creator: User!
  tokenURI: String!
  metadataIPFS: String!
  transfers: [Transfer!]! @derivedFrom(field: "nft")
  sales: [Sale!]! @derivedFrom(field: "nft")
  createdAt: BigInt!
}

type Collection @entity {
  id: ID! # contract_address
  name: String!
  symbol: String!
  totalSupply: BigInt!
  nfts: [NFT!]! @derivedFrom(field: "contract")
}

type User @entity {
  id: ID! # wallet_address
  ownedNFTs: [NFT!]! @derivedFrom(field: "owner")
  totalSales: BigDecimal!
  totalPurchases: BigDecimal!
}

type Listing @entity {
  id: ID!
  nft: NFT!
  seller: User!
  price: BigInt!
  status: String!
  createdAt: BigInt!
}

type Sale @entity {
  id: ID!
  nft: NFT!
  seller: User!
  buyer: User!
  price: BigInt!
  platformFee: BigInt!
  royaltyFee: BigInt!
  timestamp: BigInt!
}

type Transfer @entity {
  id: ID!
  nft: NFT!
  from: User!
  to: User!
  timestamp: BigInt!
  transactionHash: String!
}
```

---

## IPFS Metadata Structure

### NFT Metadata JSON (ERC-721)
```json
{
  "name": "NFT Name #1234",
  "description": "NFT description",
  "image": "ipfs://QmXxx.../image.png",
  "animation_url": "ipfs://QmYyy.../animation.mp4",
  "external_url": "https://marketplace.com/nft/1234",
  "attributes": [
    {
      "trait_type": "Background",
      "value": "Blue"
    },
    {
      "trait_type": "Rarity",
      "value": "Legendary",
      "display_type": "string"
    },
    {
      "trait_type": "Power",
      "value": 95,
      "max_value": 100,
      "display_type": "number"
    }
  ],
  "properties": {
    "category": "art",
    "creators": [
      {
        "address": "0x...",
        "share": 100
      }
    ]
  }
}
```

### Collection Metadata JSON
```json
{
  "name": "Collection Name",
  "description": "Collection description",
  "image": "ipfs://QmXxx.../collection-image.png",
  "banner_image": "ipfs://QmYyy.../banner.png",
  "external_link": "https://example.com",
  "seller_fee_basis_points": 250,
  "fee_recipient": "0x..."
}
```

---

## GraphQL API Schema (Application Layer)

```graphql
type Query {
  # NFT Queries
  nft(id: ID!): NFT
  nfts(
    first: Int
    skip: Int
    orderBy: NFTOrderBy
    where: NFTFilter
  ): [NFT!]!
  
  # Collection Queries
  collection(id: ID!): Collection
  collections(
    first: Int
    skip: Int
    orderBy: CollectionOrderBy
  ): [Collection!]!
  
  # User Queries
  user(address: String!): User
  userNFTs(address: String!, first: Int): [NFT!]!
  
  # Marketplace Queries
  listings(status: ListingStatus, first: Int): [Listing!]!
  offers(nftId: ID!): [Offer!]!
  activities(nftId: ID, first: Int): [Activity!]!
  
  # Search
  searchNFTs(query: String!, first: Int): [NFT!]!
}

type Mutation {
  # User Mutations
  updateProfile(input: UpdateProfileInput!): User!
  
  # Favorites
  addFavorite(nftId: ID!): Boolean!
  removeFavorite(nftId: ID!): Boolean!
  
  # IPFS
  uploadToIPFS(file: Upload!): IPFSUploadResult!
  pinMetadata(ipfsHash: String!): Boolean!
}

type Subscription {
  # Real-time updates
  nftListed: Listing!
  nftSold: Sale!
  newOffer(nftId: ID!): Offer!
  activityFeed: Activity!
}
```

---

## Data Synchronization Strategy

### 1. Blockchain → The Graph
- Smart contract events emitted
- The Graph subgraph indexes events
- GraphQL queries available within seconds

### 2. The Graph → PostgreSQL
- Periodic sync for caching
- Real-time webhooks for critical events
- Background jobs for analytics

### 3. IPFS Integration
- Upload metadata/media to IPFS
- Store CID in database
- Pin important content
- Use gateway for retrieval

### 4. Cache Strategy
- Redis for hot data (trending NFTs, floor prices)
- PostgreSQL for persistent cache
- GraphQL DataLoader for batching

---

## Key Relationships

```
User (1) ──── (N) NFTs (owned)
User (1) ──── (N) NFTs (created)
User (1) ──── (N) Listings (seller)
User (1) ──── (N) Offers (offerer)
User (1) ──── (N) Transactions (from/to)
User (1) ──── (N) Favorites

Collection (1) ──── (N) NFTs
Collection (1) ──── (1) User (creator)
Collection (1) ──── (1) Category

NFT (1) ──── (N) Attributes
NFT (1) ──── (N) Listings
NFT (1) ──── (N) Offers
NFT (1) ──── (N) Transactions
NFT (1) ──── (N) Activities
NFT (1) ──── (1) Metadata (IPFS)

Listing (1) ──── (1) NFT
Listing (1) ──── (1) User (seller)

Transaction (1) ──── (1) NFT
Transaction (1) ──── (1) User (from)
Transaction (1) ──── (1) User (to)
```

---

## Performance Considerations

### Indexes
- All foreign keys indexed
- Composite indexes for common queries
- Full-text search on NFT names/descriptions
- GIN indexes on JSONB columns

### Partitioning
- Transactions table partitioned by date
- Activities table partitioned by month
- Archive old data after 1 year

### Caching
- Collection floor prices (5 min TTL)
- Trending NFTs (15 min TTL)
- User profiles (1 hour TTL)
- Metadata (permanent, IPFS immutable)

---

## Security & Validation

### Data Integrity
- Foreign key constraints
- Check constraints on enums
- Unique constraints on blockchain identifiers
- NOT NULL on critical fields

### Blockchain Verification
- Verify ownership on-chain before mutations
- Validate signatures for user actions
- Cross-check with The Graph data
- Monitor for reorgs

### IPFS Validation
- Verify CID format
- Check file size limits
- Validate metadata schema
- Pin critical content

---

## Migration Strategy

1. **Phase 1**: Core tables (users, collections, nfts)
2. **Phase 2**: Marketplace (listings, offers, transactions)
3. **Phase 3**: Social features (favorites, activities, notifications)
4. **Phase 4**: Analytics and optimization

---

## Backup & Recovery

- Daily PostgreSQL backups
- IPFS content pinned to multiple nodes
- The Graph subgraph redeployable from blockchain
- Point-in-time recovery for database

---

## Monitoring

- Query performance tracking
- IPFS pin status monitoring
- The Graph sync lag alerts
- Database connection pool metrics
- Cache hit/miss ratios

---

**See `db.dbml` for complete DBML schema visualization**
