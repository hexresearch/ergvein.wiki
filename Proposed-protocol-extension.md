# Motivation
We extend the protocol to enable indexers to store and provide access to the BTC's mempool.
# Changes
We add following messages.

Message types:
| Message ID | Name             |
|------------|------------------|
| 15         | NewFilterNtf     |
| 16         | FullFilterReq    |
| 17         | FullFilterResp   |
| 18         | MemFiltersReq    |
| 19         | MemFilterResp    |
| 20         | MempoolReq       |
| 21         | MempoolResp      |

The three stage Notification-Request-Response scheme for full filters was chosen since a full mempool filter might get about 1Mb in size and it is not the best idea to include it in every notification.

## NewFilterNtf

When the indexer computes a new set of filters, it notifies all clients with `NewFilterNtf` message. 

This message carries no payload.

##  FullFilterReq

When the client wants to download the new full filter it sends `FullFilterReq`. It is not required that `FullFilterReq` is sent after `NewFilterNtf`. The client might keep track of the mempool itself and ignore `NewFilterNtf`. The server must answer with `FullFilterResp` message. 

This message carries no payload.

## FullFilterResp

This message is sent by the server in response to `FullFilterReq` message. The whole payload is a single filter.

#### Payload

| Field       | Type       | Size | Description                   |
|-------------|------------|------|-------------------------------|
| Filter      | ubyte[]    | ?    | GZIP encoded bytes of Filters |

## MemFiltersReq

If the client spots, via the full filter, that there is a client's transaction in the mempool, it sends a request to get all filters for mempool branches. The server must respond with `MemFilterResp`. 

This message carries no payload. 

## MemFilterResp

Sent in response to `MemFilterReq`. The payload contains a list (a map) of filters with corresponding prefixes. Filters are compressed with GZIP.

#### Payload

| Field           | Type             | Size   | Description                   |
|-----------------|------------------|--------|-------------------------------|
| FiltersLen      | uint32           | VarInt | Amount of filter-prefix pairs |
| FilterPrefPairs | FilterPrefPair[] | ?      | Array of pairs                | 

### FilterPrefPair

| Field    | Type    | Size   | Description                  |
|----------|---------|--------|------------------------------|
| TxPrefix | ubyte[] | 2      | TxPrefix for the filter      |
| Length   | uint32  | VarInt | Size in bytes of filter      |
| Filter   | ubyte[] | Length | GZIP encoded bytes of Filter |

## MempoolReq

If the client wants to get parts (or all) of the mempool, it has to send `MempoolReq` with specific `TxPrefixes`. The indexer must respond with `MempoolResp` message. 

Zero prefixes shall by convention mean "Send all chunks in response"

#### Payload 

| Field    | Type       | Size                    | Description        |
|----------|------------|-------------------------|--------------------|
| Amount   | uint32     | VarInt                  | Amount of prefixes |
| Prefixes | TxPrefix[] | Amount*sizeof(TxPrefix) | TxPrefixes         |

`sizeof(TxPrefix) = 2 bytes`

## MempoolResp

This message contains transactions from mempool chunks requested via `MempoolReq`.

We don't have to send transactions separated into chunks, but it seems more consistent that way **(discussion needed)**

To save traffic, each chunk is compressed with GZIP

#### Payload

| Field  | Type           | Size   | Description        |
|--------|----------------|--------|--------------------|
| Amount | uint32         | VarInt | Amount of chunks   |
| Chunks | MempoolChunk[] | ?      | Mempool chunks     |

#### MempoolChunk

| Field  | Type     | Size   | Description                         |
|--------|----------|--------|-------------------------------------|
| Prefix | TxPrefix | 2      | The TxPrefix of the chunk           |
| Amount | uint32   | VarInt | Amount of transactions in the chunk |
| Length | uint32   | VarInt | The length of the chunk             |
| Data   | ubyte[]  | Length | GZIP encoded bytes of chunk data    |

The data in MempoolChunk is constructed as follows:
* All transactions in a chunk are encoded as per Bitcoin protocol
* Resulting bytes are concatenated
* Resulting bytearray is compressed/encoded with GZIP

# Alternative extension

Remove `MempoolResp` from the protocol and send each `MempoolChunk` (Message ID = 21) as a separate message to avoid sending large messages in one go.