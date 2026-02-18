---
name: indexing
description: How to read and query onchain data on Monad — events, logs, indexing at 10K TPS. Why Monad's throughput makes naive approaches catastrophic, and what to use instead. Covers The Graph, Goldsky, Dune, QuickNode Streams, and the Blockscout API + MCP server.
---

# Onchain Data & Indexing on Monad

## What You Probably Got Wrong

**You try to query historical state via RPC calls.** You can't cheaply read past state. `eth_call` reads current state. Reading state at a historical block requires an archive node (expensive, slow). For historical data, you need an indexer. This is the same as Ethereum — Monad doesn't change this.

**You think `eth_getLogs` is fine because Monad is fast.** Monad being fast makes this WORSE, not better. At 10,000 TPS with 500ms blocks, a single minute produces ~120 blocks containing up to 600,000 transactions. Scanning even a few hours of blocks with `eth_getLogs` will return massive result sets and timeout or get rate-limited. You need an indexer more than ever.

**You designed your indexer for Ethereum throughput.** Your indexing pipeline that handles 15 TPS on Ethereum will choke on Monad's 10K TPS. Every component — ingestion, parsing, storage, querying — needs to handle 600x more data per second. Batch everything. Parallelize everything. Or use a managed service that already does.

**You treat events as optional.** Events are THE primary way to read historical onchain activity. If your contract doesn't emit events, nobody can build a frontend, dashboard, or analytics on top of it. Design contracts event-first. This is doubly true on Monad — with 500ms blocks, real-time event streams become a first-class data source.

**You don't know about the Blockscout MCP server.** The Monad explorer (Blockscout-based) exposes an MCP server at `https://mcp.blockscout.com/mcp` that AI agents can use directly for structured onchain queries. If you're building an AI agent that needs chain data, this is the fastest path to production.

---

## Events Are Your API

Solidity events are cheap to emit (~375 gas base + 375 per indexed topic + 8 gas per byte of data) and free to read offchain. They're stored in transaction receipts, not in contract storage, so they don't cost storage gas. This is identical to Ethereum — Monad's EVM compatibility means events work exactly the same way.

### Design Contracts Event-First

Every state change should emit an event. On Monad, where you can afford many more on-chain writes than Ethereum, this means you can emit richer events without worrying about gas budgets.

```solidity
// Good — every action emits a queryable event
contract Marketplace {
    event Listed(
        uint256 indexed listingId,
        address indexed seller,
        address indexed tokenContract,
        uint256 tokenId,
        uint256 price
    );
    event Sold(uint256 indexed listingId, address indexed buyer, uint256 price);
    event Cancelled(uint256 indexed listingId);

    // On Monad, you can afford to emit MORE granular events
    event PriceUpdated(
        uint256 indexed listingId,
        uint256 oldPrice,
        uint256 newPrice,
        uint256 timestamp
    );

    function list(address token, uint256 tokenId, uint256 price) external {
        uint256 id = nextListingId++;
        listings[id] = Listing(msg.sender, token, tokenId, price, true);
        emit Listed(id, msg.sender, token, tokenId, price);
    }
}
```

**Index the fields you'll filter by.** You get 3 indexed topics per event. Use them for addresses and IDs that you'll query — `seller`, `buyer`, `tokenContract`, `listingId`. Don't index large values or values you won't filter on.

### Reading Events Directly (Small Scale ONLY)

For recent events or low-volume contracts, you can read events directly via RPC:

```typescript
import { createPublicClient, http, parseAbiItem } from 'viem';
import { monad } from './chains'; // Your Monad chain config

const client = createPublicClient({
  chain: monad,
  transport: http('https://rpc.monad.xyz'),
});

// Get recent events — on Monad, 1000 blocks = ~8 minutes (not ~3.5 hours like Ethereum)
const logs = await client.getLogs({
  address: '0xYourContract',
  event: parseAbiItem(
    'event Sold(uint256 indexed listingId, address indexed buyer, uint256 price)'
  ),
  fromBlock: currentBlock - 1000n,
  toBlock: 'latest',
});
```

**This works for:** Last few hundred blocks, low-volume contracts, real-time monitoring of your own contract.

**This breaks for:** Anything older than ~30 minutes, high-volume contracts (most things on Monad will be high-volume), analytics, historical queries. At 10K TPS, even a "quiet" contract can generate thousands of events per hour.

---

## The Graph on Monad

The Graph is a decentralized indexing protocol. You define how to process events, deploy a subgraph, and get a GraphQL API that serves historical data instantly.

### When to Use The Graph

- Any dApp that needs historical data (activity feeds, transaction history)
- Leaderboards, rankings, analytics dashboards
- NFT collection browsers (who owns what, transfer history)
- DeFi dashboards (position history, PnL tracking)
- Any query that spans more than a few minutes of Monad blocks

### Monad-Specific Considerations

Monad's throughput means subgraphs ingest far more data per second than on Ethereum or L2s. Keep your mapping handlers lean:

- Avoid complex computations in handlers — they run for every matching event
- Use `BigDecimal` sparingly (it's slow in AssemblyScript)
- Denormalize aggressively — joins in GraphQL are expensive at scale
- Set appropriate `startBlock` in your manifest to avoid indexing from genesis unnecessarily

### Example: NFT Collection Subgraph

**schema.graphql:**
```graphql
type Token @entity {
  id: ID!
  tokenId: BigInt!
  owner: Bytes!
  mintedAt: BigInt!
  transfers: [Transfer!]! @derivedFrom(field: "token")
}

type Transfer @entity {
  id: ID!
  token: Token!
  from: Bytes!
  to: Bytes!
  timestamp: BigInt!
  blockNumber: BigInt!
}
```

**mapping.ts:**
```typescript
import { Transfer as TransferEvent } from './generated/MyNFT/MyNFT';
import { Token, Transfer } from './generated/schema';

export function handleTransfer(event: TransferEvent): void {
  let tokenId = event.params.tokenId.toString();

  let token = Token.load(tokenId);
  if (token == null) {
    token = new Token(tokenId);
    token.tokenId = event.params.tokenId;
    token.mintedAt = event.block.timestamp;
  }
  token.owner = event.params.to;
  token.save();

  let transfer = new Transfer(
    event.transaction.hash.toHex() + '-' + event.logIndex.toString()
  );
  transfer.token = tokenId;
  transfer.from = event.params.from;
  transfer.to = event.params.to;
  transfer.timestamp = event.block.timestamp;
  transfer.blockNumber = event.block.number;
  transfer.save();
}
```

**Query:**
```graphql
{
  tokens(where: { owner: "0xAlice..." }, first: 100) {
    tokenId
    mintedAt
    transfers(orderBy: timestamp, orderDirection: desc, first: 5) {
      from
      to
      timestamp
    }
  }
}
```

---

## Goldsky — Managed Indexing for High Throughput

Goldsky is particularly well-suited for Monad because it's designed for high-throughput chains. It offers two products:

### Mirror (Real-Time Data Pipelines)

Stream decoded onchain data directly into your database (Postgres, ClickHouse, Elasticsearch) with sub-second latency.

```yaml
# goldsky.yaml — Mirror pipeline config
sources:
  - type: contract
    chain: monad
    address: "0xYourContract"
    abi: "./abi.json"
    startBlock: 1000000

sinks:
  - type: postgres
    connection: $DATABASE_URL
    table: marketplace_events
```

**Why Goldsky for Monad:** Mirror handles the firehose of 10K TPS natively. Your database stays in sync without you managing RPC connections, block reorganization, or ingestion throughput.

### Subgraphs (Hosted)

Goldsky also hosts subgraphs with better performance characteristics than self-hosting, and supports Monad as a target chain.

```bash
goldsky subgraph deploy my-subgraph/1.0.0 --from-abi \
  --chain monad \
  --address 0xYourContract \
  --abi ./abi.json
```

---

## Blockscout API — Monad Explorer

The Monad explorer at `https://monad.explorer.caldera.xyz` is Blockscout-based and exposes a comprehensive REST API.

### Key REST Endpoints

```bash
BASE="https://monad.explorer.caldera.xyz/api/v2"

# Get block by number
curl "$BASE/blocks/12345"

# Get transaction by hash
curl "$BASE/transactions/0xabc..."

# Get address token balances
curl "$BASE/addresses/0xAlice.../token-balances"

# Get address transactions (paginated)
curl "$BASE/addresses/0xAlice.../transactions?page=1"

# Get token transfers for a contract
curl "$BASE/tokens/0xToken.../transfers?page=1"

# Get contract ABI (if verified)
curl "$BASE/smart-contracts/0xContract..."

# Search across blocks, transactions, addresses, tokens
curl "$BASE/search?q=0xAlice..."
```

### Etherscan-Compatible API

Blockscout also exposes an Etherscan-compatible API for tools that expect it:

```bash
COMPAT="https://monad.explorer.caldera.xyz/api"

# Get events by topic
curl "$COMPAT?module=logs&action=getLogs&address=0xContract&topic0=0xEventSig&fromBlock=0&toBlock=latest"

# Get transaction list for address
curl "$COMPAT?module=account&action=txlist&address=0xAlice&startblock=0&endblock=latest"

# Get ERC-20 token transfers
curl "$COMPAT?module=account&action=tokentx&address=0xAlice"
```

**Rate limits:** Blockscout APIs are rate-limited. For production dApps, use The Graph or Goldsky. Use Blockscout for verification, debugging, and light queries.

---

## Blockscout MCP Server — For AI Agents

If you're building an AI agent that needs onchain data, the Blockscout MCP server at `https://mcp.blockscout.com/mcp` provides structured access to chain data through the Model Context Protocol.

### What It Gives You

- Look up transactions, blocks, addresses, tokens
- Query contract ABIs and verified source code
- Get token balances and transfer history
- Search across all indexed data
- Works with any MCP-compatible AI framework (Claude, OpenAI agents, etc.)

### MCP Client Configuration

```json
{
  "mcpServers": {
    "blockscout": {
      "url": "https://mcp.blockscout.com/mcp",
      "transport": "sse"
    }
  }
}
```

### Example Agent Query

An AI agent connected to the Blockscout MCP can answer questions like:
- "What are the top token holders for contract 0x...?"
- "Show me the last 10 transactions for this address on Monad"
- "Is this contract verified? What does the source code look like?"
- "What events did this transaction emit?"

The MCP server handles chain selection automatically — specify Monad's chain ID (143) in your queries.

---

## QuickNode Streams — Real-Time Event Monitoring

QuickNode Streams let you set up real-time webhooks for onchain events on Monad. Instead of polling, events are pushed to your endpoint.

### Setup

```javascript
// QuickNode Stream configuration
{
  "name": "marketplace-sales",
  "network": "monad-mainnet",
  "dataset": "receipts",
  "filter_function": `
    function main(data) {
      const targetAddress = "0xYourMarketplace".toLowerCase();
      const soldTopic = "0x..."; // keccak256 of Sold event signature

      const matches = data.streamData.filter(receipt =>
        receipt.logs.some(log =>
          log.address.toLowerCase() === targetAddress &&
          log.topics[0] === soldTopic
        )
      );
      return matches.length > 0 ? matches : null;
    }
  `,
  "destination": "https://your-api.com/webhook/sales"
}
```

### Why Streams on Monad

With 500ms blocks, polling-based approaches require extremely frequent requests to stay current. Streams invert this — Monad pushes data to you as it happens. For real-time applications (trading bots, alert systems, live dashboards), this is the correct architecture.

---

## Dune Analytics

Write SQL queries over decoded Monad data. Best for analytics dashboards, not for app backends.

```sql
-- Top 10 buyers on your Monad marketplace (last 24 hours)
-- Note: Monad produces ~172,800 blocks per day (1 block / 500ms)
SELECT
    buyer,
    COUNT(*) as purchases,
    SUM(price / 1e18) as total_mon_spent
FROM monad.marketplace_evt_Sold
WHERE evt_block_time > NOW() - INTERVAL '1' DAY
GROUP BY buyer
ORDER BY total_mon_spent DESC
LIMIT 10
```

**Monad-specific note:** Because Monad produces so many more blocks and transactions per unit time, Dune queries over Monad data will scan far more rows than equivalent Ethereum queries. Use time filters aggressively and index your dashboard queries by `evt_block_time`.

---

## Reading Current State (Not Historical)

For current balances, allowances, and contract state, direct RPC reads against `https://rpc.monad.xyz` are fine. No indexer needed.

### Single Reads

```typescript
import { createPublicClient, http } from 'viem';
import { monad } from './chains';

const client = createPublicClient({
  chain: monad,
  transport: http('https://rpc.monad.xyz'),
});

const balance = await client.readContract({
  address: tokenAddress,
  abi: erc20Abi,
  functionName: 'balanceOf',
  args: [userAddress],
});
```

### Batch Reads with Multicall

Multicall3 is deployed at the same address on Monad as on every other EVM chain:

```typescript
// Multicall3: 0xcA11bde05977b3631167028862bE2a173976CA11
const results = await client.multicall({
  contracts: [
    { address: tokenA, abi: erc20Abi, functionName: 'balanceOf', args: [user] },
    { address: tokenB, abi: erc20Abi, functionName: 'balanceOf', args: [user] },
    { address: tokenC, abi: erc20Abi, functionName: 'balanceOf', args: [user] },
    { address: vault, abi: vaultAbi, functionName: 'totalAssets' },
  ],
});
// One RPC call instead of four
```

**Monad advantage:** Multicall on Monad executes faster due to parallel state access in MonadDB. Batch aggressively — you can include more calls per multicall without hitting gas limits (Monad's block gas limit is 200M vs Ethereum's 30M).

### Real-Time Updates via WebSocket

For live updates, subscribe to new events via WebSocket. On Monad, events arrive every 500ms:

```typescript
import { createPublicClient, webSocket } from 'viem';
import { monad } from './chains';

const client = createPublicClient({
  chain: monad,
  transport: webSocket('wss://rpc.monad.xyz'), // WebSocket endpoint
});

const unwatch = client.watchContractEvent({
  address: marketplaceAddress,
  abi: marketplaceAbi,
  eventName: 'Sold',
  onLogs: (logs) => {
    for (const log of logs) {
      console.log(`Sale: listing ${log.args.listingId} for ${log.args.price}`);
    }
  },
});
```

**500ms blocks mean your WebSocket handler fires frequently.** Debounce UI updates if needed — humans can't perceive changes faster than ~100ms anyway.

---

## High-Throughput Indexing Best Practices

Monad's 10K TPS creates unique indexing challenges. Follow these patterns:

### 1. Batch RPC Calls

Never make individual RPC calls in a loop. Batch everything:

```typescript
// Bad — one call per block
for (const blockNum of blockNumbers) {
  const block = await client.getBlock({ blockNumber: blockNum });
}

// Good — batch request
const blocks = await Promise.all(
  blockNumbers.map(n => client.getBlock({ blockNumber: n }))
);

// Best — use JSON-RPC batching (viem supports this natively with batch transport)
import { http } from 'viem';

const transport = http('https://rpc.monad.xyz', {
  batch: {
    batchSize: 100,  // Up to 100 calls per batch
    wait: 10,        // Wait 10ms to collect calls before sending
  },
});
```

### 2. Use Topic-Based Filtering

When using `eth_getLogs`, always filter by topic (event signature) to reduce result sets:

```typescript
// Bad — gets ALL logs from the contract
const allLogs = await client.getLogs({
  address: contractAddress,
  fromBlock: startBlock,
  toBlock: endBlock,
});

// Good — only gets Sold events
const soldLogs = await client.getLogs({
  address: contractAddress,
  event: parseAbiItem('event Sold(uint256 indexed listingId, address indexed buyer, uint256 price)'),
  fromBlock: startBlock,
  toBlock: endBlock,
});
```

### 3. Chunk Block Ranges

Even with topic filtering, large block ranges will timeout on Monad. Chunk your queries:

```typescript
const CHUNK_SIZE = 500n; // ~4 minutes of Monad blocks
let fromBlock = startBlock;

while (fromBlock <= endBlock) {
  const toBlock = fromBlock + CHUNK_SIZE > endBlock
    ? endBlock
    : fromBlock + CHUNK_SIZE;

  const logs = await client.getLogs({
    address: contractAddress,
    event: soldEvent,
    fromBlock,
    toBlock,
  });

  await processLogs(logs);
  fromBlock = toBlock + 1n;
}
```

### 4. Use WebSockets for Real-Time, REST for Backfill

Separate your real-time ingestion (WebSocket subscriptions) from historical backfill (REST `eth_getLogs` with chunked ranges). This prevents backfill from blocking real-time updates.

---

## Common Patterns

| What you need | How to get it |
|---------------|---------------|
| Activity feed for a dApp | Emit events -> index with The Graph or Goldsky -> query via GraphQL |
| Token balances for a user | Multicall or Blockscout API |
| NFT collection browser | The Graph subgraph or Blockscout token API |
| Price history | Dune Analytics or DEX subgraphs |
| Real-time new events | WebSocket subscription via viem (fires every 500ms on Monad) |
| Historical transaction list | The Graph or Blockscout address transactions API |
| Dashboard / analytics | Dune Analytics (SQL + charts) |
| AI agent data access | Blockscout MCP server (`https://mcp.blockscout.com/mcp`) |
| Real-time webhooks | QuickNode Streams |
| High-volume data pipeline | Goldsky Mirror -> your database |

---

## Monad Indexing Cheat Sheet

| Parameter | Ethereum | Monad |
|-----------|----------|-------|
| Block time | ~12 seconds | 500ms |
| Blocks per minute | ~5 | ~120 |
| Blocks per day | ~7,200 | ~172,800 |
| TPS | ~15 | ~10,000 |
| Txs per day | ~1.3M | ~864M (theoretical max) |
| Block gas limit | 30M | 200M |
| `eth_getLogs` safe range | ~10K blocks (~1.4 days) | ~500 blocks (~4 minutes) |
| Polling interval (UI) | 12-30 seconds | 500ms-2 seconds |

Plan your indexing infrastructure accordingly. What works for Ethereum's data volume will not work for Monad's.
