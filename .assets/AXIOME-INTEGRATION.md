# Axiome Chain: DEXScan integration brief

Everything below was verified live against mainnet on 2026-08-06, not copied from documentation.

---

## 1. Chain

| | |
|---|---|
| Chain ID | `axiome-1` |
| Daemon | `axmd` v2.2.1 |
| Cosmos SDK | v0.50.3 |
| CometBFT | v0.38.5 |
| CosmWasm | wasmd v0.50.0 |
| Address prefix | `axm` |
| Native coin | `uaxm`, 6 decimals, ticker **AXM** |
| Source | <https://github.com/axiome-pro/axm-node> (Apache-2.0) |
| IBC | not enabled, the chain is self contained |
| Genesis | 2024-03-21, so the network has been running for 868 days |

AXM is already listed on CoinMarketCap (**id 31112**) and on CoinGecko (`axiome`). What is missing is the on-chain side: none of the chain's DEX pairs are visible on CMC today.

## 2. Endpoints

| Type | URL | Notes |
|---|---|---|
| RPC | `https://api-chain.axiomechain.org` | `tx_index` enabled |
| REST | `https://axm-lcd.trickle.pro` | HTTPS, CORS `*`, this is the endpoint registered for Axiome in the official Keplr chain registry, monitored every 2 minutes |
| Explorer | `https://axiomechain.pro` | tx: `/transactions/{hash}`, address: `/address/{address}` |

Gas: `fixed_min_gas_price` 1 uaxm, low 1, average 1.65, high 7.4.

### One gotcha worth knowing before you start

`tx_search` on this chain **returns HTTP 500 for unbounded queries**. Every query must carry a height bound, and the query string itself must be double quoted:

```
GET /tx_search?query="wasm._contract_address='<pool>' AND tx.height>=13433977"&per_page=80&order_by="desc"
```

Without `AND tx.height>=N` the node errors out. This costs a day to discover, so we are flagging it up front.

## 3. DEX

One AMM, a fork of wasmswap (JunoSwap lineage), constant product, no router and no factory contract.

| | |
|---|---|
| Code ID | **2** |
| Pool contracts | **48** deployed, **46** currently hold liquidity |
| Pair shapes | 40 native/CW20, 5 CW20/CW20, 1 native/native (AXM/RET) |
| Fee model | per pool, not global |
| Pool creation | permissioned, `AnyOfAddresses` limited to two addresses, so the pool set is curated rather than open to spam |

### 3.1 Discovering pools

```
GET https://axm-lcd.trickle.pro/cosmwasm/wasm/v1/code/2/contracts?pagination.limit=200
```

Returns the full list of pool addresses. A complete snapshot with pairs, reserves and fees is attached as `pools.json`.

### 3.2 Reading a pool

Smart query `{"info":{}}`:

```json
{
  "token1_reserve": "19150369610870",
  "token1_denom": { "native": "uaxm" },
  "token2_reserve": "445980055488429",
  "token2_denom": { "cw20": "axm1sj7zrll8n6rh07hgzqtjemeeane53a68fzqzsmnyntw95w4h7z6s24683a" },
  "lp_token_supply": "4198311174766",
  "lp_token_address": "axm1kg02jufkxt6znuv2r96nkpdc7nxdlfeznaz7gfyj6449x6tle2ks8r2ku9"
}
```

Both sides are typed, so do not assume `token1` is the native one. Across the 48 pools we see 40 native/CW20, 5 CW20/CW20 and one native/native pair (AXM/RET, where `uret` is a second native denom rather than a contract). Always read `token1_denom` and `token2_denom`.

### 3.3 Fees

Smart query `{"fee":{}}`:

```json
{
  "lp_fee_percent": "2",
  "protocol_fee_percent": "0.4",
  "protocol_fee_recipient": "axm12qtpmhg448uwxw52ltda9x52wx4mvc30yzw6w0"
}
```

**Values are percents, not fractions**: `"2"` means 2%, not 200%. Nine distinct tiers are in use across the 48 pools: 0.1, 0.5, 0.7, 1, 1.5, 2, 2.5, 3 and 8 percent on the LP side, each with a protocol fee of one fifth of it. Fees must be read per pool.

### 3.4 Spot price

```
{"token1_for_token2_price": {"token1_amount": "1000000"}}   ->  {"token2_amount": "22729405"}
{"token2_for_token1_price": {"token2_amount": "1000000"}}
```

There is no reverse quote query, so exact-output pricing has to be derived from the reserves.

## 4. Swap events, the part that matters for indexing

Swaps emit a `wasm` event keyed by `_contract_address` equal to the pool. **There is no `action=swap` attribute**, which is the usual first assumption and it will find nothing here. There are exactly two shapes:

**token1 in, token2 out**

```
_contract_address = <pool>
native_sold       = 43068985        # amount of token1 paid in
token_bought      = 978934657       # amount of token2 received
```

**token2 in, token1 out**

```
_contract_address = <pool>
input_token_amount  = 500000000000  # amount of token2 paid in
native_transferred  = 20919043269   # amount of token1 received
```

**The attribute names are positional, not literal.** A CW20/CW20 pool and the
native/native AXM/RET pool emit exactly the same `native_sold` / `token_bought` keys.
`native_*` always refers to the token1 side and `token_*` to the token2 side,
whatever their actual denom types are. Resolve the real assets from
`token1_denom` / `token2_denom` in `{"info":{}}`, never from the attribute name.

Liquidity operations use different keys on the same pool contract and must be
excluded from volume:

```
token1_amount, token2_amount, liquidity_received
```

The matching CW20 `transfer` / `transfer_from` events sit in the same transaction and can be used to attribute the counterparty. Multi hop trades appear as several pool events inside one transaction, each one self contained.

Both amounts are raw integers in the smallest unit; use each token's `{"token_info":{}}` for `decimals` and `symbol`.

## 5. Current scale

Measured 2026-08-06:

| Metric | Value |
|---|---|
| Pool contracts | 48, of which 46 hold liquidity |
| Total liquidity | about $255,000 |
| 24h volume | about $7,300 |
| 24h trades | **3,855** |
| Deepest pairs | HUNT/AXM $74k, RIP/AXM $65k, AXP/AXM $30k, BYA/AXM $19k, CLX/AXM $13k |

The trade count is the number worth looking at: this is a small but genuinely busy chain, with a lot of small automated trades rather than a handful of large ones.

## 6. Existing coverage elsewhere

- **CoinGecko**: AXM as `axiome`, RIP as `rip` with the `axiome-chain` platform and contract address
- **GeckoTerminal**: network `axiome` is live, the DEX is registered as **Axiome Trade**, 39 pools indexed
- **DefiLlama**: the chain and the protocol `Axiome Swap` are tracked, TVL around $256k
- **Keplr**: Axiome ships in the official chain registry, so wallet users have the chain natively
- **Skip Go**: chain and a swap venue adapter submitted

In other words the CoinGecko half of the ecosystem already resolves this chain end to end. CMC currently has the coin but none of the on-chain markets.

## 7. What we can provide

We maintain the HTTPS REST endpoint above and can supply, on request: an archive node, a websocket/RPC with higher rate limits, a pre-indexed pool and token registry, or a push feed of swap events. Contact details are in the ticket.
