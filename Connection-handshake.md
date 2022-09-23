This document attempts to explore IBC's connection handshake in detail. The goals of this tutorial are:

- Explore the code of hermes and ibc-go that makes connection handshake possible.
- Understand the data passed in the connection handshake messages and how/where it is obtained.

Some other useful resources:

- [Transport, Authentication, and Ordering Layer - Connections](https://tutorials.cosmos.network/academy/3-ibc/2-connections.html) in Cosmos Developer Portal.
- Hermes [ADR 002](https://github.com/informalsystems/ibc-rs/blob/master/docs/architecture/adr-002-ibc-relayer.md).

### Table of Contents

- [Setup](#setup)
- [Assumptions](#assumptions)
- [ICS-03 store paths](#ics-03-store-paths)
- [Connection handshake](#connection-handshake)
  - [`ConnectionOpenInit`](#connectionopeninit)
    - [Building `MsgConnectionOpenInit`](#building-msgconnectionopeninit)
      - [`client_id`](#client_id)
      - [`counterparty`](#counterparty)
      - [`version`](#version)
      - [`delay_period`](#delay_period)
      - [`signer`](#signer)
    - [Submitting `MsgConnectionOpenInit`](#submitting-msgconnectionopeninit)
    - [Executing `MsgConnectionOpenInit`](#executing-msgconnectionopeninit)
  - [`ConnectionOpenTry`](#connectionopentry)
    - [Building `MsgConnectionOpenTry`](#building-msgconnectionopentry)
      - [`client_id`](#client_id-1)
      - [`previous_connection_id`](#previous_connection_id)
      - [`client_state`](#client_state)
      - [`counterparty`](#counterparty-1)
      - [`delay_period`](#delay_period-1)
      - [`counterparty_versions`](#counterparty_versions)
      - [`proof_height`](#proof_height)
      - [`proof_init`](#proof_init)
      - [`proof_client`](#proof_client)
      - [`proof_consensus`](#proof_consensus)
      - [`proof_height`](#proof_height)
      - [`signer`](#signer-1)
    - [Submitting `MsgConnectionOpenTry`](#submitting-msgconnectionopentry)
    - [Executing `MsgConnectionOpenTry`](#executing-msgconnectionopentry)
  - [`ConnectionOpenAck`](#connectionopenack)
    - [Building `MsgConnectionOpenAck`](#building-msgconnectionopenack)
      - [`connection_id`](#connection_id)
      - [`counterparty_connection_id`](#counterparty_connection_id)
      - [`version`](#version-1)
      - [`client_state`](#client_state-1)
      - [`proof_height`](#proof_height-1)
      - [`proof_try`](#proof_try)
      - [`proof_client`](#proof_client-1)
      - [`proof_consensus`](#proof_consensus-1)
      - [`consensus_height`](#consensus_height-1)
      - [`signer`](#signer-2)
    - [Submitting `MsgConnectionOpenAck`](#submitting-msgconnectionopenack)
    - [Executing `MsgConnectionOpenAck`](#executing-msgconnectionopenack)
  - [`ConnectionOpenConfirm`](#connectionopenconfirm)
    - [Building `MsgConnectionOpenConfirm`](#building-msgconnectionopenconfirm)
      - [`connection_id`](#connection_id-1)
      - [`proof_ack`](#proof_ack)
      - [`proof_height`](#proof_height-2)
      - [`signer`](#signer-3)
    - [Submitting `MsgConnectionOpenConfirm`](#submitting-msgconnectionopenconfirm)
    - [Executing `MsgConnectionOpenConfirm`](#executing-msgconnectionopenconfirm)

## Setup

- Two chains (`chain1` and `chain2`) running ib-go's `simd` binary.
- `chain1`'s RPC endpoint runs on `http://localhost:27000` and REST API runs on `http://localhost:27001`.
- `chain2`'s RPC endpoint runs on `http://localhost:27010` and REST API runs on `http://localhost:27011`.
- hermes relayer.

> This document is updated for ibc-go v4.0.0 and hermes 1.0.0.

## Assumptions

This tutorial assumes that both chains have already gone through the creation of a light client for the counterparty chain. In this tutorial the client ID of the light client on both chains is `07-tendermint-0`.

## ICS-03 store paths

Connection-related information is stored in the IBC store:

| key | value |
|-----|-------|
| `[]byte("nextConnectionSequence")` | Next available connection sequence |
| `[]byte("connections/" + {connection-id}`) | Connection end |
| `[]byte("clients/" + {clientID} + "/connections"`) | Set of connection IDs associated with a particular client ID |

## Client creation

Before creating a connection between `chain1` and `chain2` we need to create the light client on each chain tracking the counterparty's consensus state (see [hermes documentation for more details](https://hermes.informal.systems/commands/path-setup/clients.html#create-client)):

```
> hermes --config config.toml create client \
--host-chain chain2 \
--reference-chain chain1
```
```rust
SUCCESS CreateClient(
    CreateClient(
        Attributes {
            client_id: ClientId(
                "07-tendermint-0",
            ),
            client_type: Tendermint,
            consensus_height: Height {
                revision: 0,
                height: 42,
            },
        },
    ),
)
```

```
> hermes --config config.toml create client \
--host-chain chain1 \
--reference-chain chain2
```
```rust
SUCCESS CreateClient(
    CreateClient(
        Attributes {
            client_id: ClientId(
                "07-tendermint-0",
            ),
            client_type: Tendermint,
            consensus_height: Height {
                revision: 0,
                height: 49,
            },
        },
    ),
)
```

## Connection handshake

It's possible to trigger a connection handshake between `chain1` and `chain2` with just executing:

```
> ./hermes --config config.toml create connection \
--a-chain chain1 \
--a-client 07-tendermint-0 \
--b-client 07-tendermint-0
```

But in this guide we will execute each step of the handshake independently.

All the connection handshake logic in hermes happens in the [`handshake` function](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L651).

At a high level the process looks like the following:

[![](https://mermaid.ink/img/pako:eNq9VctugzAQ_BXLlzZSeoDmQThEqtJLD20PfZyQIssswWqwqW0qRVH-vU4MUUIwhUPDCaydnfHuaNhiKmLAIVbwXQCn8MjISpIs4sg8OZGaUZYTrhFNCePe5XkKMgPlqPftua25m89tkxA9q9VCcA5UM8Ffc-BPnGlb-yI0IPEDElXF-8qqBqmCUoBYIbKnZqtUo4nnZvnIY6JhsWbAnf2t0huFqOAKuCoUUtqgUHEAx0iLimrqu5rUuJp0Tu_PdJ4INaOXmxMdhxZLK-L2iB60w3MpRLJk-yH1xFi-3qjjtFzAEud324RfbsLrtgk307mz3uXGRfcJkiXldcyiVuZUabeIk02OXC3rNiA8PvrXKKls0dDrCjMLOstucG8wbjSFf-Zez-XeYDxoh1tPafPWE1Izb1fUhXnrwP-MkWDSNRcf6JeLr8W9fqt7K_a_Q-zUvUZJg3tn4y5RQQy2mvNsdL2QqKlrSQnzlTCZdUmKPkFRCegXFKUYx8DxEGfmPoTF5re93fePsE4hgwiH5jWGhBRrHeGI70wpKbR423CKQy0LGGI7pPIvj8OErBXsfgHfAL7F)](https://mermaid.live/edit#pako:eNq9VctugzAQ_BXLlzZSeoDmQThEqtJLD20PfZyQIssswWqwqW0qRVH-vU4MUUIwhUPDCaydnfHuaNhiKmLAIVbwXQCn8MjISpIs4sg8OZGaUZYTrhFNCePe5XkKMgPlqPftua25m89tkxA9q9VCcA5UM8Ffc-BPnGlb-yI0IPEDElXF-8qqBqmCUoBYIbKnZqtUo4nnZvnIY6JhsWbAnf2t0huFqOAKuCoUUtqgUHEAx0iLimrqu5rUuJp0Tu_PdJ4INaOXmxMdhxZLK-L2iB60w3MpRLJk-yH1xFi-3qjjtFzAEud324RfbsLrtgk307mz3uXGRfcJkiXldcyiVuZUabeIk02OXC3rNiA8PvrXKKls0dDrCjMLOstucG8wbjSFf-Zez-XeYDxoh1tPafPWE1Izb1fUhXnrwP-MkWDSNRcf6JeLr8W9fqt7K_a_Q-zUvUZJg3tn4y5RQQy2mvNsdL2QqKlrSQnzlTCZdUmKPkFRCegXFKUYx8DxEGfmPoTF5re93fePsE4hgwiH5jWGhBRrHeGI70wpKbR423CKQy0LGGI7pPIvj8OErBXsfgHfAL7F)

### `ConnectionOpenInit`

In the first step of the connection handshake the relayer submits `MsgConnectionOpenInit` on `chain1` (see [the message proto definition](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/tx.proto#L28-L39)).

In hermes the `MsgConnectionOpenInit` is constructed and sent in function [`build_conn_init_and_send`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L890). More specifically, the message is constructed in [build_conn_init](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L858).

#### Building `MsgConnectionOpenInit`

The parameters needed to construct `MsgConnectionOpenInit` are:

##### `client_id`

It's the client ID of the light client on `chain1` (`07-tendermint-0` in this tutorial).

##### `counterparty`

It is constructed [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L870):
- `client_id` is the client ID of the light client on `chain2` (`07-tendermint-0` in this tutorial).
- `connection_id` is empty, since `chain2` does not have a connection end with a connection ID yet.
- `prefix` is [assigned](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L865) at the moment [the value read](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L699) from the [config file of hermes](https://github.com/informalsystems/ibc-rs/blob/v0.14.0/config.toml#L146). In the future this value could [be queried from `chain2`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L698). This prefix is the store prefix used by the on-chain IBC module for Cosmos-SDK chains and at the moment is `ibc`.

##### `version`

It is [assigned](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L872) the [default value](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/modules/src/core/ics03_connection/version.rs#L59-L65). In the future this value could also [be queried from `chain2`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L170). This default value matches [ibc-go's `DefaultIBCVersion`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/types/version.go#L16) (`"identifier": "1", "features": ["ORDER_ORDERED", "ORDER_UNORDERED"]`).

##### `delay_period`

It is [assigned](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L883) the value entered in the command line [parameter of the `create connection` command of hermes](https://hermes.informal.systems/commands/path-setup/connections.html?highlight=delay%20period#non-zero-delay-connection), if any; otherwise it takes the default value 0. The delay period is the time that must pass before a consensus state can be used for packet verification.

##### `signer` 

It is the address of the relayer that submits the message.

### Submitting `MsgConnectionOpenInit`

Using hermes to submit this message on `chain1` we execute the following command:

```
> hermes --config config.toml tx conn-init \
--dst-chain chain1 \
--src-chain chain2 \
--dst-client 07-tendermint-0 \
--src-client 07-tendermint-0
```

From the hermes log we can retrieve the hash of the transaction that executed `MsgConnectionOpenInit`:

```
2022-09-16T20:01:26.131446Z DEBUG ThreadId(13) send_tx_commit{id=ConnectionOpenInit}:send_tx_with_account_sequence_retry{id=chain1}: broadcast_tx_sync: Response { code: Ok, data: Data([]), log: Log("[]"), hash: transaction::Hash(7B2B567446610826C7F523632E03FB7DD919C82A41F21C6886DD369B90CBCD1B) }
```

And we can use this hash to get the transaction information using [Tendermint's `/tx` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/tx):

```
http://localhost:27000/tx?hash=0x7B2B567446610826C7F523632E03FB7DD919C82A41F21C6886DD369B90CBCD1B
```

> See [sample JSON result](./connections-deep-dive/chain1-connection-open-init.json).

The transaction was successfully executed and included in the block at height 61. The value in the field `result.tx` is a base64-encoded string of the bytes of the messages that were executed as part of the transaction. This transaction contains only one message (`MsgConnectionOpenInit`) and if we decode these bytes we can retrieve back the message data that the relayer submitted:

```
> simd tx decode CusBCrABCi0vaWJjLmNvcmUuY29ubmVjdGlvbi52MS5Nc2dDb25uZWN0aW9uT3BlbkluaXQSfwoPMDctdGVuZGVybWludC0wEhgKDzA3LXRlbmRlcm1pbnQtMBoFCgNpYmMaIwoBMRINT1JERVJfT1JERVJFRBIPT1JERVJfVU5PUkRFUkVEKi1jb3Ntb3MxOWVuZXB6M3B3eGQ1ZGd1Y3EycXAycjhsNXlubTkwZ3B0ZjUybnYSNmhlcm1lcyAxLjAuMCtlZDRkZDhjIChodHRwczovL2hlcm1lcy5pbmZvcm1hbC5zeXN0ZW1zKRJlClAKRgofL2Nvc21vcy5jcnlwdG8uc2VjcDI1NmsxLlB1YktleRIjCiEC4bLJKTkOe1oQftx4VX/S1yuAvSno3Z7WiJKEGqqQuAwSBAoCCAEYARIRCgsKBXN0YWtlEgI3NxDs1wQaQNKA9LVye1hnc09Vsga8fqjaXpGciuz/SrAKOvF11dCFXFqb5ogZREQOMx83FlfLVxkI/5VLVV8D3Mxyk3FFlSw=
```

> See [sample JSON result](./connections-deep-dive/chain1-connection-open-init-tx.json).

In particular the `MsgConnectionOpenInit` looks like this:

```json
{
  "@type":"/ibc.core.connection.v1.MsgConnectionOpenInit",
  "client_id":"07-tendermint-0",
  "counterparty":{
    "client_id":"07-tendermint-0",
    "connection_id":"",
    "prefix":{
        "key_prefix":"aWJj"
    }
  },
  "version":{
    "identifier":"1",
    "features":[
        "ORDER_ORDERED",
        "ORDER_UNORDERED"
    ]
  },
  "delay_period":"0",
  "signer":"cosmos19enepz3pwxd5dgucq2qp2r8l5ynm90gptf52nv"
}
```

The key prefix is the string `ibc` in base64 format. The `counterparty` here is `chain2`, which does not have a connection ID yet.

### Executing `MsgConnectionOpenInit`

After the message reaches the [message server](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/keeper/msg_server.go#L100) the execution continues in [`ConnectionKeeper`'s `ConnOpenInit` function](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L19), to which the message fields are passed in. The steps in `ConnOpenInit` consist of:

1. `types.GetCompatibleVersions` returns the [latest supported version of IBC used in connection version negotiation](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/types/version.go#L16). These versions will be used in the creation of the connection end if the message does not provide any or the one provided is not supported. `types.IsSupportedVersion` returns `true` if the proposed version has a matching version in the list of compatible versions.
2. A new connection identifier is generated by [retrieving the next connection sequence from the store](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/keeper.go#L56). In this tutorial, the generated connection ID is `connection-0`.
3. A new [`ConnectionEnd`](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/connection.proto#L13-L32) is instantiated with the information from the message and with the state [`STATE_INIT`](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/connection.proto#L61). The connection end is [stored](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/keeper.go#L80) under the key `connections/connection-0`. The connection ID is also [added](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/keeper.go#L193) to the set of connections associated with the client (which is stored under key `clients/07-tendermint-0/connections` in this tutorial).
4. An [event is emitted](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/events.go#L10) signalling that the connection open init has finished successfully. From the event information (which can also be found in the field `result.tx_result.log` of the transaction that included `MsgConnectionOpenInit`) it is possible to figure out what connection ID this new connection end has:

```json
[
  {
    "events":[
      {
        "type":"connection_open_init",
        "attributes":[
          {
            "key":"connection_id",
            "value":"connection-0"
          },
          {
            "key":"client_id",
            "value":"07-tendermint-0"
          },
          {
            "key":"counterparty_client_id",
            "value":"07-tendermint-0"
          },
          {
            "key":"counterparty_connection_id"
          }
        ]
      },
      {
        "type":"message",
        "attributes":[
          {
            "key":"action",
            "value":"/ibc.core.connection.v1.MsgConnectionOpenInit"
          },
          {
            "key":"module",
            "value":"ibc_connection"
          }
        ]
      }
    ]
  }
]
```

After `MsgConnectionOpenInit` successfully executes, there is a connection end stored on `chain1`. We can use ibc-go's REST interface to check the existence of the connection end with connection ID `connection-0` by simply entering `http://localhost:27001/ibc/core/connection/v1/connections/connection-0` and check that the state of the connection is `STATE_INIT`:

```json
{
  "connection": {
    "client_id": "07-tendermint-0",
    "versions": [
      {
        "identifier": "1",
        "features": [
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
      }
    ],
    "state": "STATE_INIT",
    "counterparty": {
      "client_id": "07-tendermint-0",
      "connection_id": "connection-0",
      "prefix": {
        "key_prefix": "aWJj"
      }
    },
    "delay_period": "0"
  },
  "proof": null,
  "proof_height": {
    "revision_number": "0",
    "revision_height": "65"
  }
}
```

### `ConnectionOpenTry`

After `MsgConnectionOpenInit` succeeds on `chain1`, then the relayer submits `MsgConnectionOpenTry` on `chain2` (see [the message proto definition](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/tx.proto#L45-L71)).

In hermes `MsgConnectionOpenTry` is constructed and sent in function [`build_conn_try_and_send`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1059). More specifically, the message is constructed in [build_conn_try](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L948).

To build `MsgConnectionOpenInit` hermes queries `chain1` at a certain height to get proofs for the following things:

- A proof that `chain1` has stored a connection end with connection ID `connection-0` and state `STATE_INIT`.
- A proof that `chain1` has stored for the light client with client ID `07-tendermint-0` the client state for `chain2`.
- A proof that `chain1` has stored for the light client with client ID `07-tendermint-0` the consensus state for `chain2`.

In this tutorial the height at which hermes is going to query `chain1` for these proofs is 73 (we know this because we will see that `hermes` has submitted together with `MsgConnectionOpenTry` a `MsgUpdateClient` that updates the client state of `chain1` on `chain2` to the height 74, this is because the hash after applying all transactions in block 73 is included in block at height 74). The query height is obtained [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L995) by [querying](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos/query/status.rs#L12) [Tendermint's `/status` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/status) and 
reading the values for `result.node_info.network` (which is the revision number, `chain1`) and `result.sync_info.latest_block_height` (which is the revision height, 73).

#### Building `MsgConnectionOpenTry`

The parameters needed to construct `MsgConnectionOpenTry` are:

##### `client_id`

it is the client ID of the light client on `chain2` (`07-tendermint-0` in this tutorial).

##### `previous_connection_id` 

It is the connection ID for the connection end on `chain2` in case there exists a connection already in state `STATE_INIT`. The way [hermes figures this out](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L953) is by [sending a query request](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L987) to [ibc-go's gRPC query endpoint for a single connection](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/grpc_query.go#L21). This query returns the connection end on `chain1`, which includes the `counterparty` information with its respective `connection_id` (for `chain2`). In this tutorial the `previous_connection_id` is empty, since there is no connection on `chain2` in state `STATE_INIT` and therefore there is no connection end on `chain2`.

##### `client_state`

It is the client state for `chain2` that `chain1` has stored. It is retrieved [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L999) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L778) to the `ibc` store of `chain1`. The query uses the query height (73 in this tutorial). We will see a sample of the client state data in the `proof_client` item a bit further down.

##### `counterparty` 

It is constructed [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1031):
- `client_id` is the client ID of the light client on `chain1` (`07-tendermint-0` in this tutorial).
- `connection_id` is the connection ID for the connection end on `chain1`, which is `connection-0` in this tutorial.
- `prefix` is determined [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1026) at the moment in a similar way as it was done for `MsgConnectionOpenInit` (i.e. reading the value `ibc` from the config file of hermes).

##### `delay_period` 

It is determined [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L967).

##### `counterparty_versions` 

It gets assigned [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1012) the versions from the connection end on `chain1`, if they exist; or the [default](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/modules/src/core/ics03_connection/version.rs#L59-L65), otherwise (as done similarly for `MsgConnectionOpenInit`).

##### `proof_height`

It is the [height for the commitment root](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L469) for proving the proofs for init, client and consensus. When creating these proofs, `chain1` is queried at height `proof_height` - 1 (73 in this tutorial). The reason why `proof_height` (74 in this tutorial) is `query_height` + 1 is because for Tendermint chains the hash after applying all transactions in block `n` is included in block at height `n` + 1.

##### `proof_init`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L383) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L987) to the `ibc` store of `chain1`. This proof is used to verify that `chain1` has stored a connection end with state `STATE_INIT` at the query height (73 in this tutorial). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query):

```
path: "store/ibc/key"
data: "connections/connection-0" (in hex: 0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30)
prove: true (so that the response contains the merkle proof)
height: 73
URL: http://localhost:27000/abci_query?path="store/ibc/key"&data=0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30&prove=true&height=73
```

> See [sample JSON response](./connections-deep-dive/chain1-proofinit-height73.json).

The response to this ABCI RPC query contains both the value stored at the queried path (`connections/connection-0`) and the proof needed to verify it. If we take the base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the connection end stored in `chain1`:

```
{
  ClientId:07-tendermint-0
  Versions:[
    identifier:"1" 
    features:"ORDER_ORDERED" 
    features:"ORDER_UNORDERED" 
  ]
  State:STATE_INIT 
  Counterparty:{
    ClientId:07-tendermint-0 
    ConnectionId: 
    Prefix: {
      KeyPrefix:[105 98 99]
    }
  } 
  DelayPeriod:0
}
```

We see that the connection end is in state `STATE_INIT`. The `key_prefix` is the byte representation of the string `ibc`.

##### `proof_client` 

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L421) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L778) to the `ibc` store of `chain1`. This proof is used to verify that that `chain1` has stored at the query height (73 in this tutorial) for the light client with client ID `07-tendermint-0` the client state for `chain2` (the same client state that is submitted as part of `MsgConnectionOpenTry` in the `client_state` field). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query):

```
path: "store/ibc/key"
data: "clients/07-tendermint-0/clientState" (in hex: 0x636c69656e74732f30372d74656e6465726d696e742d302f636c69656e745374617465)
prove: true (so that the response contains the merkle proof)
height: 73
URL: http://localhost:27000/abci_query?path="store/ibc/key"&data=0x636c69656e74732f30372d74656e6465726d696e742d302f636c69656e745374617465&prove=true&height=73
```

> See [sample JSON response](./connections-deep-dive/chain1-proofclient-height73.json).

If we take base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the client state of `chain2` stored in `chain1`:

```
chain_id:"chain2"
trust_level:<numerator:1 denominator:3 >
trusting_period:<seconds:1209600 >
unbonding_period:<seconds:1814400 >
max_clock_drift:<seconds:40 > 
frozen_height:<> 
latest_height:<revision_height:72 > 
proof_specs:<leaf_spec:<hash:SHA256 prehash_value:SHA256 length:VAR_PROTO prefix:"\000" > inner_spec:<child_order:0 child_order:1 child_size:33 min_prefix_length:4 max_prefix_length:12 hash:SHA256 > > 
proof_specs:<leaf_spec:<hash:SHA256 prehash_value:SHA256 length:VAR_PROTO prefix:"\000" > inner_spec:<child_order:0 child_order:1 child_size:32 min_prefix_length:1 max_prefix_length:1 hash:SHA256 > > 
upgrade_path:"upgrade" 
upgrade_path:"upgradedIBCState" 
allow_update_after_expiry:true 
allow_update_after_misbehaviour:true
```

We see that the `latest_height` has a `revision_height` of 72, which means that the client state for `chain2` on `chain1` was last updated for block height 72 of `chain2`.

##### `proof_consensus`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L435) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L882) to the `ibc` store of `chain1`. This proof is used to verify that `chain1` has stored at the query height (73 in this tutorial) for the light client with client ID `07-tendermint-0` the consensus state at the `consensus_height` of `chain2` (72 in this tutorial). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query). The `data` query parameter follows the format `clients/{client-id}/consensusStates/{epoch}-{height}`. `epoch` is the revision number (0 in this tutorial) and `height` is the revision height (72 in this tutorial), both retrieved from the `latest_height` field of the client state stored on `chain1`.

```
path: "store/ibc/key"
data: "clients/07-tendermint-0/consensusStates/0-72" (in hex 0x636c69656e74732f30372d74656e6465726d696e742d302f636f6e73656e7375735374617465732f302d3732)
prove: true
height: 73
URL: http://localhost:27000/abci_query?path="store/ibc/key"&data=0x636c69656e74732f30372d74656e6465726d696e742d302f636f6e73656e7375735374617465732f302d3732&prove=true&height=73
```

> See [sample JSON response](./connections-deep-dive/chain1-proofconsensus-height73.json).

If we take base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the consensus state of `chain2` (at block height 72) stored in `chain1` (at block height 73):

```
timestamp:<seconds:1663358540 nanos:973916000 > 
root:<hash:"\203\336\226\253\033&E\325\376\236\214$LI)\375B-=~\014\327\203}\364\005\\6\322\230(\227" > next_validators_hash:"=\231\271\250\261I\024\366W\353\031_\256yI1\005\355!-\311I\327\317\342G\277E\177/l\322"
```

The `timestamp` corresponds to the block height in which the consensus state was stored. `root` is the app hash for block height 72 of `chain2` and `next_validators_hash` is the hash of the next validator set. The `root` hash is the byte representation of the hex string `83de96ab1b2645d5fe9e8c244c4929fd422d3d7e0cd7837df4055c36d2982897`. If we query `chain2` locally for the block at height 72 by entering `http://localhost:27010/block?height=72` on the browser, we can check that the value in the response for the field `result.block.header.app_hash` (`83DE96AB1B2645D5FE9E8C244C4929FD422D3D7E0CD7837DF4055C36D2982897`) matches the `root` hash from the consensus state (see the [sample JSON response](./connections-deep-dive/chain2-consensusstate-height72.json)).

##### `consensus_height` 

It is the latest height of `chain2` which `chain1` has stored in its `chain2` light client. In this tutorial it is 72 (i.e. the value for `latest_height` in the stored client state).

##### `signer` 

It is the address of the relayer that submits the message.

#### Submitting `MsgConnectionOpenTry`

Using hermes to submit this message we execute the following command:

```
> hermes --config config.toml tx conn-try \
--dst-chain chain2 \
--src-chain chain1 \
--dst-client 07-tendermint-0 \
--src-client 07-tendermint-0 \
--src-connection connection-0
```

From the hermes log we can retrieve the hash of the transaction that executed `MsgConnectionOpenTry`:

```
2022-09-16T20:02:34.601027Z DEBUG ThreadId(13) send_tx_commit{id=ConnectionOpenTry}:send_tx_with_account_sequence_retry{id=chain2}: broadcast_tx_sync: Response { code: Ok, data: Data([]), log: Log("[]"), hash: transaction::Hash(C0DF0F45ED0824E453A3D95896C3DBC1DFEEE5FB7031F3F0F3E7FE714F9C9FB4) }
```

And we can use this hash to get the transaction information using [Tendermint's `/tx` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/tx):

```
http://localhost:27010/tx?hash=0xC0DF0F45ED0824E453A3D95896C3DBC1DFEEE5FB7031F3F0F3E7FE714F9C9FB4
```

> See [sample JSON result](./connections-deep-dive/chain2-connection-open-try.json).

The transaction was successfully executed and included in the block at height 74. The value in the field `result.tx` is a base64-encoded string of the bytes of the messages that were executed as part of the transaction. This transaction contains two messages: `MsgUpdateClient` and `MsgConnectionOpenTry`; and if we decode these bytes we can retrieve back the message data that the relayer submitted:

```
./simd tx decode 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
```

> See [sample JSON result](./connections-deep-dive/chain2-connection-open-try-tx.json).

In particular the `MsgUpdateClient` and `MsgConnectionOpenTry` look like this:

```json
{
  "@type":"/ibc.core.client.v1.MsgUpdateClient",
  "client_id":"07-tendermint-0",
  "header":{
    "@type":"/ibc.lightclients.tendermint.v1.Header",
    "signed_header":{
        "header":{
          "version":{
              "block":"11",
              "app":"0"
          },
          "chain_id":"chain1",
          "height":"74",
          "time":"2022-09-16T20:02:29.383976Z",
          "last_block_id":{
              "hash":"nCYjwHMJLueuQOUq5yzWIuwKnH8fVjUAX6WE6RX6+74=",
              "part_set_header":{
                "total":1,
                "hash":"N5/Tr9O+a6+WkM+z2aSjr98/gX5RJW2s39Diljsx9Ag="
              }
          },
          "last_commit_hash":"7DbEfxKPETKnACVOfmNTpuZo+6T3a7SwQk6XN7N00KQ=",
          "data_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "validators_hash":"lGCNkT5hD2Ieag9s+6qfYt873x14YOJnVK1lLcyKWJw=",
          "next_validators_hash":"lGCNkT5hD2Ieag9s+6qfYt873x14YOJnVK1lLcyKWJw=",
          "consensus_hash":"BICRvH3cKD93v7+R1zxE2ljD34qcvIZ0Bdi389qtoi8=",
          "app_hash":"wmWT4nTPAG8lAjnJbojrJPi28CnxOznQJ3QBtFVqano=",
          "last_results_hash":"5K7xfKjboOhUvt4ue3H6tSHsXL915MVB5+SzLJzkgTU=",
          "evidence_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "proposer_address":"/KFlfQw/mhsgX7gFKSYhHuxsUak="
        },
        "commit":{
          "height":"74",
          "round":0,
          "block_id":{
              "hash":"STpZTtPhXeuybwucUOhk1KDRALeSqJYuFc9QtgzQvDM=",
              "part_set_header":{
                "total":1,
                "hash":"qRq6el0g7368P9WNSWq8wqVde1oKh+/T7+V1mjVJgNc="
              }
          },
          "signatures":[
              {
                "block_id_flag":"BLOCK_ID_FLAG_COMMIT",
                "validator_address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
                "timestamp":"2022-09-16T20:02:34.470344Z",
                "signature":"5daG2sQOfmhd3/DPt1OlpPYwhcQ8TZOmjWSUaUNMHxS+zxbNoRPyZD1esmZQz3rav/YElJiqXI9bmpQ4zz+ZAA=="
              }
          ]
        }
    },
    "validator_set":{
        "validators":[
          {
              "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
              "pub_key":{
                "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
          "pub_key":{
              "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    },
    "trusted_height":{
        "revision_number":"0",
        "revision_height":"42"
    },
    "trusted_validators":{
        "validators":[
          {
              "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
              "pub_key":{
                "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
          "pub_key":{
              "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    }
  },
  "signer":"cosmos1flqvlaum0drg089fhzqq3n042sdlvukj8dae3z"
},
{
  "@type":"/ibc.core.connection.v1.MsgConnectionOpenTry",
  "client_id":"07-tendermint-0",
  "previous_connection_id":"",
  "client_state":{
    "@type":"/ibc.lightclients.tendermint.v1.ClientState",
    "chain_id":"chain2",
    "trust_level":{
        "numerator":"1",
        "denominator":"3"
    },
    "trusting_period":"1209600s",
    "unbonding_period":"1814400s",
    "max_clock_drift":"40s",
    "frozen_height":{
        "revision_number":"0",
        "revision_height":"0"
    },
    "latest_height":{
        "revision_number":"0",
        "revision_height":"72"
    },
    "proof_specs":[
        {
          "leaf_spec":{
              "hash":"SHA256",
              "prehash_key":"NO_HASH",
              "prehash_value":"SHA256",
              "length":"VAR_PROTO",
              "prefix":"AA=="
          },
          "inner_spec":{
              "child_order":[
                0,
                1
              ],
              "child_size":33,
              "min_prefix_length":4,
              "max_prefix_length":12,
              "empty_child":null,
              "hash":"SHA256"
          },
          "max_depth":0,
          "min_depth":0
        },
        {
          "leaf_spec":{
              "hash":"SHA256",
              "prehash_key":"NO_HASH",
              "prehash_value":"SHA256",
              "length":"VAR_PROTO",
              "prefix":"AA=="
          },
          "inner_spec":{
              "child_order":[
                0,
                1
              ],
              "child_size":32,
              "min_prefix_length":1,
              "max_prefix_length":1,
              "empty_child":null,
              "hash":"SHA256"
          },
          "max_depth":0,
          "min_depth":0
        }
    ],
    "upgrade_path":[
        "upgrade",
        "upgradedIBCState"
    ],
    "allow_update_after_expiry":true,
    "allow_update_after_misbehaviour":true
  },
  "counterparty":{
    "client_id":"07-tendermint-0",
    "connection_id":"connection-0",
    "prefix":{
        "key_prefix":"aWJj"
    }
  },
  "delay_period":"0",
  "counterparty_versions":[
    {
        "identifier":"1",
        "features":[
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
    }
  ],
  "proof_height":{
    "revision_number":"0",
    "revision_height":"74"
  },
  "proof_init":"CoQCCoECChhjb25uZWN0aW9ucy9jb25uZWN0aW9uLTASUgoPMDctdGVuZGVybWludC0wEiMKATESDU9SREVSX09SREVSRUQSD09SREVSX1VOT1JERVJFRBgBIhgKDzA3LXRlbmRlcm1pbnQtMBoFCgNpYmMaCwgBGAEgASoDAAJ6IioIARImBAaSASB0OyPQlm06XoM4Wr8puBVvepkzPXmekY/Xh7ad+I6aCCAiLAgBEgUGDJIBIBohIHTZnPYzBdZ1vMG+rMxcoYXG5ZJy4PYFfFnzcQvUPhbCIioIARImChySASBW1awpgRalDNSk0jaKqtE01jPJYqmUExmqzjxI/svy7CAK/gEK+wEKA2liYxIgD1Y9WY2dKgL/BYbqex2i6n1Jg3+Mvb1Ni2nYU07rLZkaCQgBGAEgASoBACIlCAESIQFGsg9bKg+Td5KCS6A+Qnp6eIVOcOR7NdKpisvlOJb5EyInCAESAQEaIKplBAbqDXbjndQ9LqapHj/aockI/CGnymjl5izIEVY5IicIARIBARogO7RE804RZ74CvqYvNI9DRxYJHzzP2u+5P39ZFg/vR5wiJQgBEiEBq6WAeYPg6KeoM9DUrWWtxzpkzq1xYZyU50LHSrFqoNciJwgBEgEBGiDrpf2sbrbYs6dTiDrhEZzqselUupKsA5tGFgeBVEw2Wg==",
  "proof_client":"CpkDCpYDCiNjbGllbnRzLzA3LXRlbmRlcm1pbnQtMC9jbGllbnRTdGF0ZRKoAQorL2liYy5saWdodGNsaWVudHMudGVuZGVybWludC52MS5DbGllbnRTdGF0ZRJ5CgZjaGFpbjISBAgBEAMaBAiA6kkiBAiA324qAggoMgA6AhBIQhkKCQgBGAEgASoBABIMCgIAARAhGAQgDDABQhkKCQgBGAEgASoBABIMCgIAARAgGAEgATABSgd1cGdyYWRlShB1cGdyYWRlZElCQ1N0YXRlUAFYARoMCAEYASABKgQAApIBIiwIARIFAgSSASAaISAXWsqNuue4rXt6rVxJZx0C8YFTFJL7DD3rg/ucpec7biIsCAESBQQGkgEgGiEgjJouKchwkwhf21dcD5vfHPq0wkQgS1huFr+gzGkAresiLAgBEgUIEJIBIBohIMsEsmIwm6124Tf9MlxPKTAG/pMuX7MJvhWTEOairTuMIiwIARIFChySASAaISAsQgZvFLdR+EqfMTaQxCuHYxVSnVT3NxWZ9mkbzM5FBAr+AQr7AQoDaWJjEiAPVj1ZjZ0qAv8Fhup7HaLqfUmDf4y9vU2LadhTTustmRoJCAEYASABKgEAIiUIARIhAUayD1sqD5N3koJLoD5Cenp4hU5w5Hs10qmKy+U4lvkTIicIARIBARogqmUEBuoNduOd1D0upqkeP9qhyQj8IafKaOXmLMgRVjkiJwgBEgEBGiA7tETzThFnvgK+pi80j0NHFgkfPM/a77k/f1kWD+9HnCIlCAESIQGrpYB5g+Dop6gz0NStZa3HOmTOrXFhnJTnQsdKsWqg1yInCAESAQEaIOul/axuttizp1OIOuERnOqx6VS6kqwDm0YWB4FUTDZa",
  "proof_consensus":"CvwCCvkCCixjbGllbnRzLzA3LXRlbmRlcm1pbnQtMC9jb25zZW5zdXNTdGF0ZXMvMC03MhKGAQouL2liYy5saWdodGNsaWVudHMudGVuZGVybWludC52MS5Db25zZW5zdXNTdGF0ZRJUCgwIzKyTmQYQ4I6z0AMSIgogg96WqxsmRdX+nowkTEkp/UItPX4M14N99AVcNtKYKJcaID2ZuaixSRT2V+sZX655STEF7SEtyUnXz+JHv0V/L2zSGgwIARgBIAEqBAACkgEiLAgBEgUEBpIBIBohICbXlsSQSjIKdJFB3K44djqAGYt1AD9Z5HGEkfyzdxflIioIARImBgqSASD/onQ0sCqYpqSRKUg5S8+iB8JwIYYLEYcstsMZRPVqkSAiKggBEiYIEJIBIGlOm4ak+dyEmRVyT8hWHAWiPKguYW7ewIoyDXQNQjypICIsCAESBQockgEgGiEgLEIGbxS3UfhKnzE2kMQrh2MVUp1U9zcVmfZpG8zORQQK/gEK+wEKA2liYxIgD1Y9WY2dKgL/BYbqex2i6n1Jg3+Mvb1Ni2nYU07rLZkaCQgBGAEgASoBACIlCAESIQFGsg9bKg+Td5KCS6A+Qnp6eIVOcOR7NdKpisvlOJb5EyInCAESAQEaIKplBAbqDXbjndQ9LqapHj/aockI/CGnymjl5izIEVY5IicIARIBARogO7RE804RZ74CvqYvNI9DRxYJHzzP2u+5P39ZFg/vR5wiJQgBEiEBq6WAeYPg6KeoM9DUrWWtxzpkzq1xYZyU50LHSrFqoNciJwgBEgEBGiDrpf2sbrbYs6dTiDrhEZzqselUupKsA5tGFgeBVEw2Wg==",
  "consensus_height":{
    "revision_number":"0",
    "revision_height":"72"
  },
  "signer":"cosmos1flqvlaum0drg089fhzqq3n042sdlvukj8dae3z"
}
```

#### Executing `MsgConnectionOpenTry`

After the message reaches the [message server](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/keeper/msg_server.go#L111) the execution continues in [`ConnectionKeeper`'s `ConnOpenTry` function](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/keeper/msg_server.go#L119), to which the message fields are passed in. The steps in `ConnOpenTry` consist of:

1. A new connection identifier is generated by [retrieving the next connection sequence from the store](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L76). In this tutorial, the generated connection ID is `connection-0`.
2. Check to make sure that [the height of `chain2` is greater than the latest height of `chain2` that `chain1` has stored in its `chain2` client state](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L78-L84).
3. Validate that [the parameters for the client state of `chain2` stored on `chain1` are correct](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L86-L89).
4. [Construct the expected consensus state and connection end that `chain2` expects `chain1` to have stored in its state](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L91-L94). The expected consensus state is `chain2`'s consensus state at `consensusHeight` (72 in this tutorial), which is retrieved by `chain2` self-inspecting its own consensus state; the expected connection end is `chain1`'s connection end created during the `ConnectionOpenInit` step.
5. [A connection end is created that `chain2` will store in state](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L103-L112).
6. [Verify against the app hash at height `proofHeight` that `chain1` stored in state the expected connection end](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L114-L120). This verification checks that `chain1` has stored in the path `connections/connection-0` of the `ibc` store the expected connection end with state `STATE_INIT` created during the execution of `MsgConnectionOpenInit`. It does this by computing the merkle root hash using `proofInit` and the expected connection end and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain1`.
7. [Verify against the app hash at height `proofHeight` that `chain1` stored in state the `clientState` for `chain2`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L122-L125). This verification checks that `chain1` has stored in the path `clients/07-tendermint-0/clientState` of the `ibc` store the `clientState` submitted in `MsgConnectionOpenTry`. It does this by computing the merkle root hash using `proofClient` and the `clientState` and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain1`.
8. [Verify against the app hash at height `proofHeight` that `chain1` stored in state the consensus state for `chain2`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L127-L132). This verification checks that `chain1` has stored in the path `clients/07-tendermint-0/consensusStates/72` of the `ibc` store the consensus state for `chain2` at `consensus_height` (72 in this tutorial). It does this by computing the merkle root hash using `proofConsensus` and the expected consensus state and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain1`.
9. The connection ID is also [added](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L134-L137) to the set of connections associated with a client (which is stored under key `clients/07-tendermint-0/connections` in this tutorial). And the connection end is [stored](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L139) under the key `connections/connection-0`. 
10. An [event is emitted](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L146) signalling that the connection open try has finished successfully. From the event information (which can also be found in the field `result.tx_result.log` of the transaction that included `MsgConnectionOpenTry`) it is possible to figure out what connection ID this new connection end has:

```json
[
   {
      "events":[
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.client.v1.MsgUpdateClient"
               },
               {
                  "key":"module",
                  "value":"ibc_client"
               }
            ]
         },
         {
            "type":"update_client",
            "attributes":[
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"client_type",
                  "value":"07-tendermint"
               },
               {
                  "key":"consensus_height",
                  "value":"0-74"
               },
               {
                  "key":"header",
                  "value":"0a262f6962632e6c69676874636c69656e74732e74656e6465726d696e742e76312e48656164657212cf060ac8040a8c030a02080b1206636861696e31184a220c08d5ac93990610c0848cb7012a480a209c2623c073092ee7ae40e52ae72cd622ec0a9c7f1f5635005fa584e915fafbbe122408011220379fd3afd3be6baf9690cfb3d9a4a3afdf3f817e51256dacdfd0e2963b31f4083220ec36c47f128f1132a700254e7e6353a6e668fba4f76bb4b0424e9737b374d0a43a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855422094608d913e610f621e6a0f6cfbaa9f62df3bdf1d7860e26754ad652dcc8a589c4a2094608d913e610f621e6a0f6cfbaa9f62df3bdf1d7860e26754ad652dcc8a589c5220048091bc7ddc283f77bfbf91d73c44da58c3df8a9cbc867405d8b7f3daada22f5a20c26593e274cf006f250239c96e88eb24f8b6f029f13b39d0277401b4556a6a7a6220e4aef17ca8dba0e854bede2e7b71fab521ec5cbf75e4c541e7e4b32c9ce481356a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b8557214fca1657d0c3f9a1b205fb8052926211eec6c51a912b601084a1a480a20493a594ed3e15debb26f0b9c50e864d4a0d100b792a8962e15cf50b60cd0bc33122408011220a91aba7a5d20ef7ebc3fd58d496abcc2a55d7b5a0a87efd3efe5759a354980d7226808021214fca1657d0c3f9a1b205fb8052926211eec6c51a91a0c08daac93990610c0c2a3e0012240e5d686dac40e7e685ddff0cfb753a5a4f63085c43c4d93a68d649469434c1f14becf16cda113f2643d5eb26650cf7adabff6049498aa5c8f5b9a9438cf3f9900127e0a3c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a123c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a180a1a02102a227e0a3c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a123c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a180a"
               }
            ]
         }
      ]
   },
   {
      "msg_index":1,
      "events":[
         {
            "type":"connection_open_try",
            "attributes":[
               {
                  "key":"connection_id",
                  "value":"connection-0"
               },
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_connection_id",
                  "value":"connection-0"
               }
            ]
         },
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.connection.v1.MsgConnectionOpenTry"
               },
               {
                  "key":"module",
                  "value":"ibc_connection"
               }
            ]
         }
      ]
   }
]
```

After `MsgConnectionOpenTry` successfully executes, there is a connection end stored on `chain2`. We can use ibc-go's REST interface to check the existence of the connection end with connection ID `connection-0` by simply entering `http://localhost:27011/ibc/core/connection/v1/connections/connection-0` and check that the state of the connection is `STATE_INIT`:

```json
{
  "connection": {
    "client_id": "07-tendermint-0",
    "versions": [
      {
        "identifier": "1",
        "features": [
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
      }
    ],
    "state": "STATE_TRYOPEN",
    "counterparty": {
      "client_id": "07-tendermint-0",
      "connection_id": "connection-0",
      "prefix": {
        "key_prefix": "aWJj"
      }
    },
    "delay_period": "0"
  },
  "proof": null,
  "proof_height": {
    "revision_number": "0",
    "revision_height": "80"
  }
}
```

### `ConnectionOpenAck`

After `MsgConnectionOpenTry` succeeds on `chain2`, then the relayer submits `MsgConnectionOpenAck` on `chain1` (see [the message proto definition](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/tx.proto#L75-L97).

In hermes `MsgConnectionOpenTry` is constructed and sent in function [`build_conn_ack_and_send`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1174). More specifically, the message is constructed in [build_conn_ack](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1096).

To build `MsgConnectionOpenAck` hermes queries `chain2` at a certain height to get proofs for the following things:

- A proof that `chain2` has stored a connection end with connection ID `connection-0` and state `STATE_TRY`.
- A proof that `chain2` has stored for the light client with client ID `07-tendermint-0` the client state for `chain1`.
- A proof that `chain2` has stored for the light client with client ID `07-tendermint-0` the consensus state for `chain1`.

In this tutorial the height at which hermes is going to query `chain2` for these proofs is 85 (we know this because we will see that `hermes` has submitted together with `MsgConnectionOpenAck` a `MsgUpdateClient` that updates the client state of `chain2` on `chain1` to the height 86). The query height is obtained [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1136) by [querying](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos/query/status.rs#L12) [Tendermint's `/status` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/status) and reading the values for `result.node_info.network` (which is the revision number, `chain1`) and `result.sync_info.latest_block_height` (which is the revision height, 85).

#### Building `MsgConnectionOpenAck`

The parameters needed to construct `MsgConnectionOpenAck` are:

##### `connection_id`

It is the [connection ID for the connection end on `chain1`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1100) (`connection-0` in this tutorial).

##### `counterparty_connection_id`

It is the [connection ID for the connection end on `chain2`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1097).

##### `version`

It is the [version selected by `chain2`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1165).

##### `client_state`

It is the client state for `chain1` that `chain2` has stored. It is retrieved [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1141) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L778) to the `ibc` store of `chain2`. The query uses the query height (85 in this tutorial). We will see a sample of the client state data in the `proof_client` item a bit further down.

##### `proof_height`

It is the [height for the commitment root](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L469) for proving the proofs for try, client and consensus. When creating these proofs, `chain2` is queried at height `proof_height` - 1 (85 in this tutorial). The reason why `proof_height` (86 in this tutorial) is `query_height` + 1 is because for Tendermint chains the app hash after applying all transactions in block `n` is included in block at height `n` + 1.

##### `proof_try`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L383) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L987) to the `ibc` store of `chain2`. This proof is used to verify that `chain2` has stored a connection end with state `STATE_TRYOPEN` at the query height (85 in this tutorial). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query):

```
path: "store/ibc/key"
data: "connections/connection-0" (in hex: 0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30)
prove: true (so that the response contains the merkle proof)
height: 85
URL: http://localhost:27010/abci_query?path="store/ibc/key"&data=0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30&prove=true&height=85
```

> See [sample JSON response](./connections-deep-dive/chain2-prooftry-height85.json).

The response to this ABCI RPC query contains both the value stored at the queried path (`connections/connection-0`) and the proof needed to verify it. If we take the base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the connection end stored in `chain2`:

```
{
  ClientId:07-tendermint-0 
  Versions:[
    identifier:"1" 
    features:"ORDER_ORDERED" 
    features:"ORDER_UNORDERED" 
  ]
  State:STATE_TRYOPEN 
  Counterparty:{
    ClientId:07-tendermint-0 
    ConnectionId:connection-0 
    Prefix:{
      KeyPrefix:[105 98 99]
    }
  } 
  DelayPeriod:0
}
```

We see that the connection end is in state `STATE_TRYOPEN`. The `key_prefix` is the byte representation of the string `ibc`.

##### `proof_client`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L421) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L778) to the `ibc` store of `chain1`. This proof is used to check that `chain2` has stored at the query height (85 in this tutorial) for the light client with client ID `07-tendermint-0` the client state for `chain1` (the same client state that is submitted in `MsgConnectionOpenAck` in the `client_state` field). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query):

```
path: "store/ibc/key"
data: "clients/07-tendermint-0/clientState" (in hex: 0x636c69656e74732f30372d74656e6465726d696e742d302f636c69656e745374617465)
prove: true (so that the response contains the merkle proof)
height: 85
URL: http://localhost:27010/abci_query?path="store/ibc/key"&data=0x636c69656e74732f30372d74656e6465726d696e742d302f636c69656e745374617465&prove=true&height=85
```

> See [sample JSON response](./connections-deep-dive/chain2-proofclient-height85.json).

If we take base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the client state of `chain1` stored in `chain2`:

```
chain_id:"chain1" 
trust_level:<numerator:1 denominator:3 > 
trusting_period:<seconds:1209600 > 
unbonding_period:<seconds:1814400 > 
max_clock_drift:<seconds:40 > 
frozen_height:<> 
latest_height:<revision_height:84 > 
proof_specs:<leaf_spec:<hash:SHA256 prehash_value:SHA256 length:VAR_PROTO prefix:"\000" > 
inner_spec:<child_order:0 child_order:1 child_size:33 min_prefix_length:4 max_prefix_length:12 hash:SHA256 > > proof_specs:<leaf_spec:<hash:SHA256 prehash_value:SHA256 length:VAR_PROTO prefix:"\000" > inner_spec:<child_order:0 child_order:1 child_size:32 min_prefix_length:1 max_prefix_length:1 hash:SHA256 > > 
upgrade_path:"upgrade" 
upgrade_path:"upgradedIBCState" 
allow_update_after_expiry:true 
allow_update_after_misbehaviour:true 
```

We see that the `latest_height` has a `revision_height` of 84, which means that the client state for `chain1` on `chain2` was last updated for block height 84 of `chain1`.

##### `proof_consensus`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L435) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L882) to the `ibc` store of `chain2`. This proof is used to check that `chain2` has stored at a certain height (85 in this tutorial) for the light client with client ID `07-tendermint-0` the consensus state at the `consensus_height` (84 in this tutorial) of `chain1`. We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query). The `data` query parameter follows the format `clients/{client-id}/consensusStates/{epoch}-{height}`. `epoch` is the revision number (0 in this tutorial) and `height` is the revision height (84 in this tutorial), both retrieved from the `latest_height` field of the client state stored on `chain2`.

```
path: "store/ibc/key"
data: "clients/07-tendermint-0/consensusStates/0-84" (in hex 0x636c69656e74732f30372d74656e6465726d696e742d302f636f6e73656e7375735374617465732f302d3834)
prove: true
height: 85
URL: http://localhost:27010/abci_query?path="store/ibc/key"&data=0x636c69656e74732f30372d74656e6465726d696e742d302f636f6e73656e7375735374617465732f302d3834&prove=true&height=85
```

> See [sample JSON response](./connections-deep-dive/chain2-proofconsensus-height85.json).

If we take base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the consensus state of `chain1` (at block height 84) stored in `chain2` (at block height 85):

```
timestamp:<seconds:1663358600 nanos:260515000 > 
root:<hash:"\354\234\007\034\230Z@)\232Q\223\236\264\001\240\2172\007;\375\306\021\017\377\265%7\323\250\027j\372" > next_validators_hash:"\224`\215\221>a\017b\036j\017l\373\252\237b\337;\337\035x`\342gT\255e-\314\212X\234" 
```

The `timestamp` corresponds to the block height in which the consensus state was stored. `root` is the app hash for block height 84 of `chain2` and `next_validators_hash` is the hash of the next validator set. The `root` hash is the byte representation of the hex string `ec9c071c985a40299a51939eb401a08f32073bfdc6110fffb52537d3a8176afa`. If we query `chain1` locally for block at height 84 by entering `http://localhost:27000/block?height=84` on the browser, we can check that the value in the response for the field `result.block.header.app_hash` (`EC9C071C985A40299A51939EB401A08F32073BFDC6110FFFB52537D3A8176AFA`) matches the `root` hash from the consensus state (see the [sample JSON response](./connections-deep-dive/chain1-consensusstate-height84.json)).

##### `consensus_height`

It is the latest height of `chain1` which `chain2` has stored in its `chain1` light client. In this tutorial it is 84 (i.e. the value for `latest_height` in the stored client state).

##### `signer` 

It is the address of the relayer that submits the message.

#### Submitting `MsgConnectionOpenAck`

Using hermes to submit this message we execute the following command:

```
> hermes --config config.toml tx conn-ack \
--dst-chain chain1 \
--src-chain chain2 \
--dst-client 07-tendermint-0 \
--src-client 07-tendermint-0 \
--dst-connection connection-0 \
--src-connection connection-0
```

From the hermes log we can retrieve the hash of the transaction that executed `MsgConnectionOpenAck`:

```
2022-09-16T20:03:37.560949Z DEBUG ThreadId(13) send_tx_commit{id=ConnectionOpenAck}:send_tx_with_account_sequence_retry{id=chain1}: broadcast_tx_sync: Response { code: Ok, data: Data([]), log: Log("[]"), hash: transaction::Hash(1C67F28173F3933D5C1D3C67EB8F4C1E05167F35F872F62CDDC676CB9BE0921D) }
```

And we can use this hash to get the transaction information using [Tendermint's `/tx` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/tx):

```
http://localhost:27000/tx?hash=0x1C67F28173F3933D5C1D3C67EB8F4C1E05167F35F872F62CDDC676CB9BE0921D
```

> See [sample JSON result](./connections-deep-dive/chain1-connection-open-ack.json).

The transaction was successfully executed and included in the block at height 87. The value in the field `result.tx` is a base64-encoded string of the bytes of the messages that were executed as part of the transaction. This transaction contains two messages: `MsgUpdateClient` and `MsgConnectionOpenAck`; and if we decode these bytes we can retrieve back the message data that the relayer submitted:

```
> simd tx decode
CrcaCuUHCiMvaWJjLmNvcmUuY2xpZW50LnYxLk1zZ1VwZGF0ZUNsaWVudBK9BwoPMDctdGVuZGVybWludC0wEvoGCiYvaWJjLmxpZ2h0Y2xpZW50cy50ZW5kZXJtaW50LnYxLkhlYWRlchLPBgrIBAqMAwoCCAsSBmNoYWluMhhWIgwIlK2TmQYQiOeLjgEqSAogj1zgQBBTXGADGvEqhij6gHyC/AzhaOx5rq2pb7KTVxkSJAgBEiBgPk3BtlSEfCJ0lYQXhiO8iZ2uOezAdnzKB4Cm4O9/nDIg1qdhmvKbWpYLm2hEkYdqdTILA3sDpUOoj9YAvcMYlpM6IOOwxEKY/BwUmvv0yJlvuSQnrkHkZJuTTKSVmRt4UrhVQiA9mbmosUkU9lfrGV+ueUkxBe0hLclJ18/iR79Ffy9s0kogPZm5qLFJFPZX6xlfrnlJMQXtIS3JSdfP4ke/RX8vbNJSIASAkbx93Cg/d7+/kdc8RNpYw9+KnLyGdAXYt/ParaIvWiChiWQmw0ZvHPZUJ8RJBLG1uEEClniM20Sz1nulm9Lk6WIgd1LPZ7QFoXoJkC+vcN3UCD0H7wjE5eGoefOPk8RDJd1qIOOwxEKY/BwUmvv0yJlvuSQnrkHkZJuTTKSVmRt4UrhVchQUpPFbdy7dTOCvhoZmmDr++eL0NRK2AQhWGkgKIPGhc3eCq6HKBhtl9qSDz9M5diCbnS+vzHYyfRgSevOsEiQIARIggAABVi0TVfEjlj044zu7t3G3kql/5sCv130Teda8TZsiaAgCEhQUpPFbdy7dTOCvhoZmmDr++eL0NRoMCJmtk5kGEICTmbgBIkC7WtkuFIbNiACRmKzlJhsZI5qRWUMieKfEZGX+9YdnYOX0vFywksP471jPtrdqAku62lFF+nl6SR8RGj7HzJ4BEn4KPAoUFKTxW3cu3Uzgr4aGZpg6/vni9DUSIgogbbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfsYChI8ChQUpPFbdy7dTOCvhoZmmDr++eL0NRIiCiBtscgP2HyYNUFblTCRVO4yrLSRENwJM72T/HZeBscR+xgKGAoaAhBIIn4KPAoUFKTxW3cu3Uzgr4aGZpg6/vni9DUSIgogbbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfsYChI8ChQUpPFbdy7dTOCvhoZmmDr++eL0NRIiCiBtscgP2HyYNUFblTCRVO4yrLSRENwJM72T/HZeBscR+xgKGAoaLWNvc21vczE5ZW5lcHozcHd4ZDVkZ3VjcTJxcDJyOGw1eW5tOTBncHRmNTJudgqUEgosL2liYy5jb3JlLmNvbm5lY3Rpb24udjEuTXNnQ29ubmVjdGlvbk9wZW5BY2sS4xEKDGNvbm5lY3Rpb24tMBIMY29ubmVjdGlvbi0wGiMKATESDU9SREVSX09SREVSRUQSD09SREVSX1VOT1JERVJFRCKoAQorL2liYy5saWdodGNsaWVudHMudGVuZGVybWludC52MS5DbGllbnRTdGF0ZRJ5CgZjaGFpbjESBAgBEAMaBAiA6kkiBAiA324qAggoMgA6AhBUQhkKCQgBGAEgASoBABIMCgIAARAhGAQgDDABQhkKCQgBGAEgASoBABIMCgIAARAgGAEgATABSgd1cGdyYWRlShB1cGdyYWRlZElCQ1N0YXRlUAFYASoCEFYy7wQK6wIK6AIKGGNvbm5lY3Rpb25zL2Nvbm5lY3Rpb24tMBJgCg8wNy10ZW5kZXJtaW50LTASIwoBMRINT1JERVJfT1JERVJFRBIPT1JERVJfVU5PUkRFUkVEGAIiJgoPMDctdGVuZGVybWludC0wEgxjb25uZWN0aW9uLTAaBQoDaWJjGgwIARgBIAEqBAAClAEiKggBEiYCBKoBIOpMZ3YZavvG4EmCWqlvlx35aYSbB8g9IqdT5Asr5oD9ICIqCAESJgQIqgEgZLaDWRGVrvu5EEnYsG1Lkx4Zs/DN2C9ezhNpNrLWJUQgIiwIARIFBg6qASAaISALAqVrBcSTk9QX1ghzQ3XgDXqg15fSrprw7PzeeTAfNiIqCAESJggaqgEgrNK6iWIfi5TnDfciLdSIfhX1WWXDk9177P7ZIHjRWwggIioIARImCiSqASBxWU9oVg2nJz7OXs9vG7zTB4FhAW6WCEQfjBi4d3K1MyAK/gEK+wEKA2liYxIg5sTuHcXKQQcC4YpyGoH/bMGBd7bsZCpLQbDRqx4KkLcaCQgBGAEgASoBACIlCAESIQFGsg9bKg+Td5KCS6A+Qnp6eIVOcOR7NdKpisvlOJb5EyInCAESAQEaIKplBAbqDXbjndQ9LqapHj/aockI/CGnymjl5izIEVY5IicIARIBARogD5CP7GJ2hWrSdEL/UQOZ4QbqC8t5ZGP1EYmDl33BUAoiJQgBEiEBCwswWR9ZtCECzylkTpvn8ubWmjq0/q6Ip9Os5ommJ4QiJwgBEgEBGiAQGV68dTTvW/LQf7nXRs7wCd9/mG832SBSSMz2ATFTSTqdBQqZAwqWAwojY2xpZW50cy8wNy10ZW5kZXJtaW50LTAvY2xpZW50U3RhdGUSqAEKKy9pYmMubGlnaHRjbGllbnRzLnRlbmRlcm1pbnQudjEuQ2xpZW50U3RhdGUSeQoGY2hhaW4xEgQIARADGgQIgOpJIgQIgN9uKgIIKDIAOgIQVEIZCgkIARgBIAEqAQASDAoCAAEQIRgEIAwwAUIZCgkIARgBIAEqAQASDAoCAAEQIBgBIAEwAUoHdXBncmFkZUoQdXBncmFkZWRJQkNTdGF0ZVABWAEaDAgBGAEgASoEAAKqASIsCAESBQIEqgEgGiEgI0MHreWgigsxTfKEEhV3M43SHbYsVvr/bylQw4BXKqciLAgBEgUEBqoBIBohIMIZja517OviswSl85ls+HWBPaV4hdguh2s7DnnNGVmmIiwIARIFBgqqASAaISCrwOnxp5sHL5pSjIi0YMs6mt0+LNFZRHNxEHZRPQIYHiIsCAESBQokqgEgGiEgZe2+NxjUE4y6SoKXXyDOD1kuknmgxDT1mBkdzoWowU0K/gEK+wEKA2liYxIg5sTuHcXKQQcC4YpyGoH/bMGBd7bsZCpLQbDRqx4KkLcaCQgBGAEgASoBACIlCAESIQFGsg9bKg+Td5KCS6A+Qnp6eIVOcOR7NdKpisvlOJb5EyInCAESAQEaIKplBAbqDXbjndQ9LqapHj/aockI/CGnymjl5izIEVY5IicIARIBARogD5CP7GJ2hWrSdEL/UQOZ4QbqC8t5ZGP1EYmDl33BUAoiJQgBEiEBCwswWR9ZtCECzylkTpvn8ubWmjq0/q6Ip9Os5ommJ4QiJwgBEgEBGiAQGV68dTTvW/LQf7nXRs7wCd9/mG832SBSSMz2ATFTSUKrBQqnAwqkAwosY2xpZW50cy8wNy10ZW5kZXJtaW50LTAvY29uc2Vuc3VzU3RhdGVzLzAtODQShQEKLi9pYmMubGlnaHRjbGllbnRzLnRlbmRlcm1pbnQudjEuQ29uc2Vuc3VzU3RhdGUSUwoLCIitk5kGELjJnHwSIgog7JwHHJhaQCmaUZOetAGgjzIHO/3GEQ//tSU306gXavoaIJRgjZE+YQ9iHmoPbPuqn2LfO98deGDiZ1StZS3MilicGgwIARgBIAEqBAACqgEiKggBEiYCBKoBIMfNwEP6/uJ35oA6BzW+sv4Cj085MF1tjADwz78r/vH/ICIsCAESBQQIqgEgGiEgEMmKIaJ1mxkuOMU8xJbSCmib98U5m4XcqER4d19Qtz4iKggBEiYGDKoBIAu0jiKvrAN9IdlrHwSF13X5ISbtXoadUJhFVSsu5DigICIsCAESBQgaqgEgGiEgaOQCoEbpOKLg4VrPh3TU6K+6C4syRbKF/97Y9sClUgAiKggBEiYKJKoBIHFZT2hWDacnPs5ez28bvNMHgWEBbpYIRB+MGLh3crUzIAr+AQr7AQoDaWJjEiDmxO4dxcpBBwLhinIagf9swYF3tuxkKktBsNGrHgqQtxoJCAEYASABKgEAIiUIARIhAUayD1sqD5N3koJLoD5Cenp4hU5w5Hs10qmKy+U4lvkTIicIARIBARogqmUEBuoNduOd1D0upqkeP9qhyQj8IafKaOXmLMgRVjkiJwgBEgEBGiAPkI/sYnaFatJ0Qv9RA5nhBuoLy3lkY/URiYOXfcFQCiIlCAESIQELCzBZH1m0IQLPKWROm+fy5taaOrT+roin06zmiaYnhCInCAESAQEaIBAZXrx1NO9b8tB/uddGzvAJ33+YbzfZIFJIzPYBMVNJSgIQVFItY29zbW9zMTllbmVwejNwd3hkNWRndWNxMnFwMnI4bDV5bm05MGdwdGY1Mm52EjZoZXJtZXMgMS4wLjArZWQ0ZGQ4YyAoaHR0cHM6Ly9oZXJtZXMuaW5mb3JtYWwuc3lzdGVtcykSZgpQCkYKHy9jb3Ntb3MuY3J5cHRvLnNlY3AyNTZrMS5QdWJLZXkSIwohAuGyySk5DntaEH7ceFV/0tcrgL0p6N2e1oiShBqqkLgMEgQKAggBGAMSEgoMCgVzdGFrZRIDMTY1EL2DChpAvzVyti3AfnKCV3Y7ZISHzHRs0/gVS9y5xcocCPevkf96d1mM1N9onj7WitAYD3291Wd+5Plii0nJelOsG6WdyQ==
```

> See [sample JSON result](./connections-deep-dive/chain1-connection-open-ack-tx.json).

In particular the `MsgUpdateClient` and `MsgConnectionOpenAck` look like this:

```json
{
  "@type":"/ibc.core.client.v1.MsgUpdateClient",
  "client_id":"07-tendermint-0",
  "header":{
    "@type":"/ibc.lightclients.tendermint.v1.Header",
    "signed_header":{
        "header":{
          "version":{
              "block":"11",
              "app":"0"
          },
          "chain_id":"chain2",
          "height":"86",
          "time":"2022-09-16T20:03:32.297989Z",
          "last_block_id":{
              "hash":"j1zgQBBTXGADGvEqhij6gHyC/AzhaOx5rq2pb7KTVxk=",
              "part_set_header":{
                "total":1,
                "hash":"YD5NwbZUhHwidJWEF4YjvImdrjnswHZ8ygeApuDvf5w="
              }
          },
          "last_commit_hash":"1qdhmvKbWpYLm2hEkYdqdTILA3sDpUOoj9YAvcMYlpM=",
          "data_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "validators_hash":"PZm5qLFJFPZX6xlfrnlJMQXtIS3JSdfP4ke/RX8vbNI=",
          "next_validators_hash":"PZm5qLFJFPZX6xlfrnlJMQXtIS3JSdfP4ke/RX8vbNI=",
          "consensus_hash":"BICRvH3cKD93v7+R1zxE2ljD34qcvIZ0Bdi389qtoi8=",
          "app_hash":"oYlkJsNGbxz2VCfESQSxtbhBApZ4jNtEs9Z7pZvS5Ok=",
          "last_results_hash":"d1LPZ7QFoXoJkC+vcN3UCD0H7wjE5eGoefOPk8RDJd0=",
          "evidence_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "proposer_address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU="
        },
        "commit":{
          "height":"86",
          "round":0,
          "block_id":{
              "hash":"8aFzd4KrocoGG2X2pIPP0zl2IJudL6/MdjJ9GBJ686w=",
              "part_set_header":{
                "total":1,
                "hash":"gAABVi0TVfEjlj044zu7t3G3kql/5sCv130Teda8TZs="
              }
          },
          "signatures":[
              {
                "block_id_flag":"BLOCK_ID_FLAG_COMMIT",
                "validator_address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU=",
                "timestamp":"2022-09-16T20:03:37.386288Z",
                "signature":"u1rZLhSGzYgAkZis5SYbGSOakVlDIninxGRl/vWHZ2Dl9LxcsJLD+O9Yz7a3agJLutpRRfp5ekkfERo+x8yeAQ=="
              }
          ]
        }
    },
    "validator_set":{
        "validators":[
          {
              "address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU=",
              "pub_key":{
                "ed25519":"bbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfs="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU=",
          "pub_key":{
              "ed25519":"bbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfs="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    },
    "trusted_height":{
        "revision_number":"0",
        "revision_height":"72"
    },
    "trusted_validators":{
        "validators":[
          {
              "address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU=",
              "pub_key":{
                "ed25519":"bbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfs="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"FKTxW3cu3Uzgr4aGZpg6/vni9DU=",
          "pub_key":{
              "ed25519":"bbHID9h8mDVBW5UwkVTuMqy0kRDcCTO9k/x2XgbHEfs="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    }
  },
  "signer":"cosmos19enepz3pwxd5dgucq2qp2r8l5ynm90gptf52nv"
},
{
  "@type":"/ibc.core.connection.v1.MsgConnectionOpenAck",
  "connection_id":"connection-0",
  "counterparty_connection_id":"connection-0",
  "version":{
    "identifier":"1",
    "features":[
        "ORDER_ORDERED",
        "ORDER_UNORDERED"
    ]
  },
  "client_state":{
    "@type":"/ibc.lightclients.tendermint.v1.ClientState",
    "chain_id":"chain1",
    "trust_level":{
        "numerator":"1",
        "denominator":"3"
    },
    "trusting_period":"1209600s",
    "unbonding_period":"1814400s",
    "max_clock_drift":"40s",
    "frozen_height":{
        "revision_number":"0",
        "revision_height":"0"
    },
    "latest_height":{
        "revision_number":"0",
        "revision_height":"84"
    },
    "proof_specs":[
        {
          "leaf_spec":{
              "hash":"SHA256",
              "prehash_key":"NO_HASH",
              "prehash_value":"SHA256",
              "length":"VAR_PROTO",
              "prefix":"AA=="
          },
          "inner_spec":{
              "child_order":[
                0,
                1
              ],
              "child_size":33,
              "min_prefix_length":4,
              "max_prefix_length":12,
              "empty_child":null,
              "hash":"SHA256"
          },
          "max_depth":0,
          "min_depth":0
        },
        {
          "leaf_spec":{
              "hash":"SHA256",
              "prehash_key":"NO_HASH",
              "prehash_value":"SHA256",
              "length":"VAR_PROTO",
              "prefix":"AA=="
          },
          "inner_spec":{
              "child_order":[
                0,
                1
              ],
              "child_size":32,
              "min_prefix_length":1,
              "max_prefix_length":1,
              "empty_child":null,
              "hash":"SHA256"
          },
          "max_depth":0,
          "min_depth":0
        }
    ],
    "upgrade_path":[
        "upgrade",
        "upgradedIBCState"
    ],
    "allow_update_after_expiry":true,
    "allow_update_after_misbehaviour":true
  },
  "proof_height":{
    "revision_number":"0",
    "revision_height":"86"
  },
  "proof_try":"CusCCugCChhjb25uZWN0aW9ucy9jb25uZWN0aW9uLTASYAoPMDctdGVuZGVybWludC0wEiMKATESDU9SREVSX09SREVSRUQSD09SREVSX1VOT1JERVJFRBgCIiYKDzA3LXRlbmRlcm1pbnQtMBIMY29ubmVjdGlvbi0wGgUKA2liYxoMCAEYASABKgQAApQBIioIARImAgSqASDqTGd2GWr7xuBJglqpb5cd+WmEmwfIPSKnU+QLK+aA/SAiKggBEiYECKoBIGS2g1kRla77uRBJ2LBtS5MeGbPwzdgvXs4TaTay1iVEICIsCAESBQYOqgEgGiEgCwKlawXEk5PUF9YIc0N14A16oNeX0q6a8Oz83nkwHzYiKggBEiYIGqoBIKzSuoliH4uU5w33Ii3UiH4V9Vllw5Pde+z+2SB40VsIICIqCAESJgokqgEgcVlPaFYNpyc+zl7Pbxu80weBYQFulghEH4wYuHdytTMgCv4BCvsBCgNpYmMSIObE7h3FykEHAuGKchqB/2zBgXe27GQqS0Gw0aseCpC3GgkIARgBIAEqAQAiJQgBEiEBRrIPWyoPk3eSgkugPkJ6eniFTnDkezXSqYrL5TiW+RMiJwgBEgEBGiCqZQQG6g12453UPS6mqR4/2qHJCPwhp8po5eYsyBFWOSInCAESAQEaIA+Qj+xidoVq0nRC/1EDmeEG6gvLeWRj9RGJg5d9wVAKIiUIARIhAQsLMFkfWbQhAs8pZE6b5/Lm1po6tP6uiKfTrOaJpieEIicIARIBARogEBlevHU071vy0H+510bO8Anff5hvN9kgUkjM9gExU0k=",
  "proof_client":"CpkDCpYDCiNjbGllbnRzLzA3LXRlbmRlcm1pbnQtMC9jbGllbnRTdGF0ZRKoAQorL2liYy5saWdodGNsaWVudHMudGVuZGVybWludC52MS5DbGllbnRTdGF0ZRJ5CgZjaGFpbjESBAgBEAMaBAiA6kkiBAiA324qAggoMgA6AhBUQhkKCQgBGAEgASoBABIMCgIAARAhGAQgDDABQhkKCQgBGAEgASoBABIMCgIAARAgGAEgATABSgd1cGdyYWRlShB1cGdyYWRlZElCQ1N0YXRlUAFYARoMCAEYASABKgQAAqoBIiwIARIFAgSqASAaISAjQwet5aCKCzFN8oQSFXczjdIdtixW+v9vKVDDgFcqpyIsCAESBQQGqgEgGiEgwhmNrnXs6+KzBKXzmWz4dYE9pXiF2C6HazsOec0ZWaYiLAgBEgUGCqoBIBohIKvA6fGnmwcvmlKMiLRgyzqa3T4s0VlEc3EQdlE9AhgeIiwIARIFCiSqASAaISBl7b43GNQTjLpKgpdfIM4PWS6SeaDENPWYGR3OhajBTQr+AQr7AQoDaWJjEiDmxO4dxcpBBwLhinIagf9swYF3tuxkKktBsNGrHgqQtxoJCAEYASABKgEAIiUIARIhAUayD1sqD5N3koJLoD5Cenp4hU5w5Hs10qmKy+U4lvkTIicIARIBARogqmUEBuoNduOd1D0upqkeP9qhyQj8IafKaOXmLMgRVjkiJwgBEgEBGiAPkI/sYnaFatJ0Qv9RA5nhBuoLy3lkY/URiYOXfcFQCiIlCAESIQELCzBZH1m0IQLPKWROm+fy5taaOrT+roin06zmiaYnhCInCAESAQEaIBAZXrx1NO9b8tB/uddGzvAJ33+YbzfZIFJIzPYBMVNJ",
  "proof_consensus":"CqcDCqQDCixjbGllbnRzLzA3LXRlbmRlcm1pbnQtMC9jb25zZW5zdXNTdGF0ZXMvMC04NBKFAQouL2liYy5saWdodGNsaWVudHMudGVuZGVybWludC52MS5Db25zZW5zdXNTdGF0ZRJTCgsIiK2TmQYQuMmcfBIiCiDsnAccmFpAKZpRk560AaCPMgc7/cYRD/+1JTfTqBdq+hoglGCNkT5hD2Ieag9s+6qfYt873x14YOJnVK1lLcyKWJwaDAgBGAEgASoEAAKqASIqCAESJgIEqgEgx83AQ/r+4nfmgDoHNb6y/gKPTzkwXW2MAPDPvyv+8f8gIiwIARIFBAiqASAaISAQyYohonWbGS44xTzEltIKaJv3xTmbhdyoRHh3X1C3PiIqCAESJgYMqgEgC7SOIq+sA30h2WsfBIXXdfkhJu1ehp1QmEVVKy7kOKAgIiwIARIFCBqqASAaISBo5AKgRuk4ouDhWs+HdNTor7oLizJFsoX/3tj2wKVSACIqCAESJgokqgEgcVlPaFYNpyc+zl7Pbxu80weBYQFulghEH4wYuHdytTMgCv4BCvsBCgNpYmMSIObE7h3FykEHAuGKchqB/2zBgXe27GQqS0Gw0aseCpC3GgkIARgBIAEqAQAiJQgBEiEBRrIPWyoPk3eSgkugPkJ6eniFTnDkezXSqYrL5TiW+RMiJwgBEgEBGiCqZQQG6g12453UPS6mqR4/2qHJCPwhp8po5eYsyBFWOSInCAESAQEaIA+Qj+xidoVq0nRC/1EDmeEG6gvLeWRj9RGJg5d9wVAKIiUIARIhAQsLMFkfWbQhAs8pZE6b5/Lm1po6tP6uiKfTrOaJpieEIicIARIBARogEBlevHU071vy0H+510bO8Anff5hvN9kgUkjM9gExU0k=",
  "consensus_height":{
    "revision_number":"0",
    "revision_height":"84"
  },
  "signer":"cosmos19enepz3pwxd5dgucq2qp2r8l5ynm90gptf52nv"
}
```

#### Executing `MsgConnectionOpenAck`

After the message reaches the [message server](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/keeper/msg_server.go#L131) the execution continues in [`ConnectionKeeper`'s `ConnOpenAck` function](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L155), to which the message fields are passed in. The steps in `ConnOpenAck` consist of:

1. Check to make sure that [the height of `chain1` is greater than the latest height of `chain1` that `chain2` has stored in its `chain1` client](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L167-L174).
2. [Retrieve the connection end previously stored during execution of `ConnOpenInit` and check that the state is `STATE_INIT`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L176-L188).
3. [Make sure that the version selected by `chain2` is supported by `chain1`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L190-L196).
4. Validate that [the parameters for the client state of `chain1` stored on `chain2` are correct](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L198-L201).
5. [Construct the expected consensus state and connection end that `chain1` expects `chain2` to have stored in its state](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L203-L211). The expected consensus state is `chain1`'s consensus state at `consensusHeight` (84 in this example), which is retrieved by `chain1` self-inspecting its own consensus state; the expected connection end is `chain2`'s connection end created during the `ConnectionOpenTry` step.
6. [Verify against the app hash at height `proofHeight` that `chain2` stored in state the expected connection end](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L213-L219). This verification checks that `chain2` has stored in the path `connections/connection-0` of the `ibc` store the expected connection end with state `STATE_TRY` created during the execution of `MsgConnectionOpenTry`. It does this by computing the merkle root hash using `proofTry` and the expected connection end and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain2`.
7. [Verify against the app hash at height `proofHeight` that `chain2` stored in state the `clientState` for `chain1`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L221-L224). This verification checks that `chain2` has stored in the path `clients/07-tendermint-0/clientState` of the `ibc` store the `clientState` submitted in `MsgConnectionOpenTry` message at block height `proofHeight` and it does this by computing the merkle root hash using `proofClient` and the `clientState` and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain2`.
8. [Verify against the app hash at height `proofHeight` that `chain2` stored in state the consensus state for `chain1`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L226-L231). This verification checks that `chain2` has stored in the path `clients/07-tendermint-0/consensusStates/84` of the `ibc` store the consensus state for `chain1` at `consensus_height` (84 in this tutorial). It does this by computing the merkle root hash using `proofConsensus` and the expected consensus state and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain2`.
9. [Update the state of the connection end on `chain1` to `STATE_OPEN`, the versions and the counterparty connection ID](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L239-L243).
10. An [event is emitted](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L245) signalling that the connection open ack has finished successfully:

```json
[
   {
      "events":[
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.client.v1.MsgUpdateClient"
               },
               {
                  "key":"module",
                  "value":"ibc_client"
               }
            ]
         },
         {
            "type":"update_client",
            "attributes":[
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"client_type",
                  "value":"07-tendermint"
               },
               {
                  "key":"consensus_height",
                  "value":"0-86"
               },
               {
                  "key":"header",
                  "value":"0a262f6962632e6c69676874636c69656e74732e74656e6465726d696e742e76312e48656164657212cf060ac8040a8c030a02080b1206636861696e321856220c0894ad9399061088e78b8e012a480a208f5ce04010535c60031af12a8628fa807c82fc0ce168ec79aeada96fb2935719122408011220603e4dc1b654847c22749584178623bc899dae39ecc0767cca0780a6e0ef7f9c3220d6a7619af29b5a960b9b684491876a75320b037b03a543a88fd600bdc31896933a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b85542203d99b9a8b14914f657eb195fae79493105ed212dc949d7cfe247bf457f2f6cd24a203d99b9a8b14914f657eb195fae79493105ed212dc949d7cfe247bf457f2f6cd25220048091bc7ddc283f77bfbf91d73c44da58c3df8a9cbc867405d8b7f3daada22f5a20a1896426c3466f1cf65427c44904b1b5b8410296788cdb44b3d67ba59bd2e4e962207752cf67b405a17a09902faf70ddd4083d07ef08c4e5e1a879f38f93c44325dd6a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855721414a4f15b772edd4ce0af868666983afef9e2f43512b60108561a480a20f1a1737782aba1ca061b65f6a483cfd33976209b9d2fafcc76327d18127af3ac122408011220800001562d1355f123963d38e33bbbb771b792a97fe6c0afd77d1379d6bc4d9b22680802121414a4f15b772edd4ce0af868666983afef9e2f4351a0c0899ad93990610809399b8012240bb5ad92e1486cd88009198ace5261b19239a9159432278a7c46465fef5876760e5f4bc5cb092c3f8ef58cfb6b76a024bbada5145fa797a491f111a3ec7cc9e01127e0a3c0a1414a4f15b772edd4ce0af868666983afef9e2f43512220a206db1c80fd87c9835415b95309154ee32acb49110dc0933bd93fc765e06c711fb180a123c0a1414a4f15b772edd4ce0af868666983afef9e2f43512220a206db1c80fd87c9835415b95309154ee32acb49110dc0933bd93fc765e06c711fb180a180a1a021048227e0a3c0a1414a4f15b772edd4ce0af868666983afef9e2f43512220a206db1c80fd87c9835415b95309154ee32acb49110dc0933bd93fc765e06c711fb180a123c0a1414a4f15b772edd4ce0af868666983afef9e2f43512220a206db1c80fd87c9835415b95309154ee32acb49110dc0933bd93fc765e06c711fb180a180a"
               }
            ]
         }
      ]
   },
   {
      "msg_index":1,
      "events":[
         {
            "type":"connection_open_ack",
            "attributes":[
               {
                  "key":"connection_id",
                  "value":"connection-0"
               },
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_connection_id",
                  "value":"connection-0"
               }
            ]
         },
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.connection.v1.MsgConnectionOpenAck"
               },
               {
                  "key":"module",
                  "value":"ibc_connection"
               }
            ]
         }
      ]
   }
]
```

After `MsgConnectionOpenAck` successfully executes, the connection end stored on `chain1` is now in state `STATE_OPEN`. We can use ibc-go's REST interface to check by simply entering `http://localhost:27001/ibc/core/connection/v1/connections/connection-0` and check that the state of the connection is `STATE_INIT`:

```json
{
  "connection": {
    "client_id": "07-tendermint-0",
    "versions": [
      {
        "identifier": "1",
        "features": [
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
      }
    ],
    "state": "STATE_OPEN",
    "counterparty": {
      "client_id": "07-tendermint-0",
      "connection_id": "connection-0",
      "prefix": {
        "key_prefix": "aWJj"
      }
    },
    "delay_period": "0"
  },
  "proof": null,
  "proof_height": {
    "revision_number": "0",
    "revision_height": "100"
  }
}
```

### `ConnectionOpenConfirm`

After `MsgConnectionOpenAck` succeeds on `chain1`, then the relayer submits `MsgConnectionOpenConfirm` on `chain2` (see [the message proto definition](https://github.com/cosmos/ibc-go/blob/v4.0.0/proto/ibc/core/connection/v1/tx.proto#L102-L114).

In hermes `MsgConnectionOpenConfirm` is constructed and sent in function [`build_conn_confirm_and_send`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1266). More specifically, the message is constructed in [build_conn_confirm](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1208).

To build `MsgConnectionOpenConfirm` hermes queries `chain1` at a certain height to get proof for the following thing:

- A proof that `chain1` has updated the state of its connection end with connection ID `connection-0` to `STATE_OPEN`.

In this tutorial the height at which hermes is going to query `chain1` for this proof is 94 (we know this because we will see that `hermes` has submitted together with `MsgConnectionOpenConfirm` a `MsgUpdateClient` that updates the client state of `chain1` on `chain2` to the height 95). The query height is obtained [here](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1219) by [querying](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos/query/status.rs#L12) [Tendermint's `/status` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/status) and reading the values for `result.node_info.network` (which is the revision number, `chain1`) and `result.sync_info.latest_block_height` (which is the revision height, 94).

#### Building `MsgConnectionOpenConfirm`

The parameters needed to construct `MsgConnectionOpenConfirm` are:

##### `connection_id`

It is the [connection ID for the connection end on `chain2`](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/connection.rs#L1212) (`connection-0` in this tutorial).

##### `proof_ack`

It is [obtained](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L383) by performing an [ABCI RPC query](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/cosmos.rs#L987) to the `ibc` store of `chain1`. This proof is used to verify that `chain1` has stored a connection end with state `STATE_OPEN` at the query height (94 in this tutorial). We can make the same ABCI RPC query on the browser by simply using [Tendermint's `/abci_query` REST endpoint](https://docs.tendermint.com/v0.34/rpc/#/ABCI/abci_query):

```
path: "store/ibc/key"
data: "connections/connection-0" (in hex: 0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30)
prove: true (so that the response contains the merkle proof)
height: 94
URL: http://localhost:27000/abci_query?path="store/ibc/key"&data=0x636f6e6e656374696f6e732f636f6e6e656374696f6e2d30&prove=true&height=94
```

> See [sample JSON response](./connections-deep-dive/chain1-proofack-height94.json).

The response to this ABCI RPC query contains both the value stored at the queried path (`connections/connection-0`) and the proof needed to verify it. If we take the base64-encoded byte string from the value for the field `result.response.value` and we decode it, then we can inspect the information for the connection end stored in `chain1`:

```
{
  ClientId:07-tendermint-0 
  Versions:[
    identifier:"1" 
    features:"ORDER_ORDERED" 
    features:"ORDER_UNORDERED" 
  ]
  State:STATE_OPEN
  Counterparty:{
    ClientId:07-tendermint-0 
    ConnectionId:connection-0 
    Prefix:{
      KeyPrefix:[105 98 99]
      }
    }
  DelayPeriod:0
}
```

We see that the connection end is in state `STATE_OPEN`. The `key_prefix` is the byte representation of the string `ibc`.

##### `proof_height`

It is the [height for the commitment root](https://github.com/informalsystems/ibc-rs/blob/v1.0.0/relayer/src/chain/endpoint.rs#L469) for proving the proof for ack. When creating this proof, `chain1` is queried at height `proof_height` - 1 (94 in this tutorial). The reason why `proof_height` (95 in this tutorial) is `query_height` + 1 is because for Tendermint chains the app hash after applying all transactions in block `n` is included in block at height `n` + 1.

#### `signer`

It is the address of the relayer that submits the message.

#### Submitting `MsgConnectionOpenConfirm`

Using hermes to submit this message we execute the following command:

```
> hermes --config config.toml tx conn-confirm \
--dst-chain chain2 \
--src-chain chain1 \
--dst-client 07-tendermint-0 \
--src-client 07-tendermint-0 \
--dst-connection connection-0 \
--src-connection connection-0
```

From the hermes log we can retrieve the hash of the transaction that executed `MsgConnectionOpenConfirm`:

```
2022-09-16T20:04:21.469354Z DEBUG ThreadId(13) send_tx_commit{id=ConnectionOpenConfirm}:send_tx_with_account_sequence_retry{id=chain2}: broadcast_tx_sync: Response { code: Ok, data: Data([]), log: Log("[]"), hash: transaction::Hash(605157184071DB38CBC310FF6A5DB9801C18B345E44C23C15D689418F7363997) }
```

And we can use this hash to get the transaction information using [Tendermint's `/tx` RPC endpoint](https://docs.tendermint.com/v0.34/rpc/#/Info/tx):

```
http://localhost:27010/tx?hash=0x605157184071DB38CBC310FF6A5DB9801C18B345E44C23C15D689418F7363997
```

> See [sample JSON result](./connections-deep-dive/chain2-connection-open-confirm.json).

The transaction was successfully executed and included in the block at height 95. The value in the field `result.tx` is a base64-encoded string of the bytes of the messages that were executed as part of the transaction. This transaction contains two messages: `MsgUpdateClient` and `MsgConnectionOpenConfirm`; and if we decode these bytes we can retrieve back the message data that the relayer submitted:

```
simd tx decode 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
```

> See [sample JSON result](./connections-deep-dive/chain2-connection-open-confirm-tx.json).

In particular the `MsgUpdateClient` and `MsgConnectionOpenConfirm` look like this:

```json
{
  "@type":"/ibc.core.client.v1.MsgUpdateClient",
  "client_id":"07-tendermint-0",
  "header":{
    "@type":"/ibc.lightclients.tendermint.v1.Header",
    "signed_header":{
        "header":{
          "version":{
              "block":"11",
              "app":"0"
          },
          "chain_id":"chain1",
          "height":"95",
          "time":"2022-09-16T20:04:16.222625Z",
          "last_block_id":{
              "hash":"0MG3KovS+4JV3ZMnSeJz8HFruOpZp93VD0m5jnlK/Ic=",
              "part_set_header":{
                "total":1,
                "hash":"0IyyZU/N9hLrSklrUkqYuNMIEai0kV/6rPFuZG/vuOA="
              }
          },
          "last_commit_hash":"nClNW1t/bX/aDbqyADRgp6WGMhgbGeVTfZp3HFoJGnw=",
          "data_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "validators_hash":"lGCNkT5hD2Ieag9s+6qfYt873x14YOJnVK1lLcyKWJw=",
          "next_validators_hash":"lGCNkT5hD2Ieag9s+6qfYt873x14YOJnVK1lLcyKWJw=",
          "consensus_hash":"BICRvH3cKD93v7+R1zxE2ljD34qcvIZ0Bdi389qtoi8=",
          "app_hash":"BPXEK92hpg4LNBhpQL5RHCwwUld5qavkh5D6Xc5JwYc=",
          "last_results_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "evidence_hash":"47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=",
          "proposer_address":"/KFlfQw/mhsgX7gFKSYhHuxsUak="
        },
        "commit":{
          "height":"95",
          "round":0,
          "block_id":{
              "hash":"/0qe7FjB1afblkYBw9EEIS1hTK2HXSaGZR5VPPyIKuk=",
              "part_set_header":{
                "total":1,
                "hash":"vmvhG93jWgjl1v1QtAz7ptbFWGSReTa4jBPdvOM2p5s="
              }
          },
          "signatures":[
              {
                "block_id_flag":"BLOCK_ID_FLAG_COMMIT",
                "validator_address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
                "timestamp":"2022-09-16T20:04:21.308390Z",
                "signature":"h9I6uZZwQG7QYKdT51pDVfqXUH3en4+2LJMurqBDmj8lRXPrLrrQkfqI+zUhZfjuxAilELLOYqCmN1Dre+5eBg=="
              }
          ]
        }
    },
    "validator_set":{
        "validators":[
          {
              "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
              "pub_key":{
                "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
          "pub_key":{
              "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    },
    "trusted_height":{
        "revision_number":"0",
        "revision_height":"84"
    },
    "trusted_validators":{
        "validators":[
          {
              "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
              "pub_key":{
                "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
              },
              "voting_power":"10",
              "proposer_priority":"0"
          }
        ],
        "proposer":{
          "address":"/KFlfQw/mhsgX7gFKSYhHuxsUak=",
          "pub_key":{
              "ed25519":"Vf2Pj3yaGBnAtQLbKCb9tWC7WpLyn8u9nWkoNKB7PbU="
          },
          "voting_power":"10",
          "proposer_priority":"0"
        },
        "total_voting_power":"10"
    }
  },
  "signer":"cosmos1flqvlaum0drg089fhzqq3n042sdlvukj8dae3z"
},
{
  "@type":"/ibc.core.connection.v1.MsgConnectionOpenConfirm",
  "connection_id":"connection-0",
  "proof_ack":"Cr8CCrwCChhjb25uZWN0aW9ucy9jb25uZWN0aW9uLTASYAoPMDctdGVuZGVybWludC0wEiMKATESDU9SREVSX09SREVSRUQSD09SREVSX1VOT1JERVJFRBgDIiYKDzA3LXRlbmRlcm1pbnQtMBIMY29ubmVjdGlvbi0wGgUKA2liYxoMCAEYASABKgQAAq4BIioIARImAgSuASCtES5mNpnASV5DIsassM4rXhg2muVS2U3bkjnGFmFDSiAiKggBEiYECK4BILsfXmedsar+8YityuPCjWzznygycPV+MbB6AhWJJSLEICIsCAESBQYOrgEgGiEgdNmc9jMF1nW8wb6szFyhhcblknLg9gV8WfNxC9Q+FsIiKggBEiYKJK4BIJ559GyGERdmsYKN+Ot+SKFOKNLMHwfryBGLfnJLCPehIAr+AQr7AQoDaWJjEiD/6khewxcAA670Y2nZoTYSNvOlUUnzRo2qmV6mRA+F0BoJCAEYASABKgEAIiUIARIhAUayD1sqD5N3koJLoD5Cenp4hU5w5Hs10qmKy+U4lvkTIicIARIBARogqmUEBuoNduOd1D0upqkeP9qhyQj8IafKaOXmLMgRVjkiJwgBEgEBGiD3ahM3SsTt77mM0ViGwGdlkTS4fa5m/kWwQNWJTJva5iIlCAESIQEz6WE/ryxsXgBtrCQpgAEv2iHhOnyvk8c95G7FHkBrsyInCAESAQEaIPtZ/pVEWv4h5UG4OKrJrpqx1Sw9epqX47wcNMkRHIYn",
  "proof_height":{
    "revision_number":"0",
    "revision_height":"95"
  },
  "signer":"cosmos1flqvlaum0drg089fhzqq3n042sdlvukj8dae3z"
}
```

#### Executing `MsgConnectionOpenConfirm`

After the message reaches the [message server](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/keeper/msg_server.go#L150) the execution continues in [`ConnectionKeeper`'s `ConnOpenConfirm` function](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L254), to which the message fields are passed in. The steps in `ConnOpenConfirm` consist of:

1. [Retrieve the connection end previously stored during execution of `ConnOpenTry` and check that the state is `STATE_TRYOPEN`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L260-L272).
2. [Construct the expected connection end that `chain2` expects `chain1` to have stored in its state](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L274-L276). The expected connection end is `chain1`'s connection end updated during the `ConnectionOpenAck` step (i.e. the state was updated from `STATE_INIT` to `STATE_OPEN`).
3. [Verify against the app hash at height `proofHeight` that `chain1` stored in state the expected connection end](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L278-L284). This verification checks that `chain1` has stored in the path `connections/connection-0` of the `ibc` store the expected connection end with state `STATE_OPEN` updated during the execution of `MsgConnectionOpenAck`. It does this by computing the merkle root hash using `proofAck` and the expected connection end and checking that it matches the root hash at `proofHeight` of the consensus state stored for the light client of `chain1`.
4. [Update the state of the connection end on `chain2` to `STATE_OPEN`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L286-L288).
5. An [event is emitted](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/core/03-connection/keeper/handshake.go#L245) signalling that the connection open confirm has finished successfully:

```json
[
   {
      "events":[
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.client.v1.MsgUpdateClient"
               },
               {
                  "key":"module",
                  "value":"ibc_client"
               }
            ]
         },
         {
            "type":"update_client",
            "attributes":[
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"client_type",
                  "value":"07-tendermint"
               },
               {
                  "key":"consensus_height",
                  "value":"0-95"
               },
               {
                  "key":"header",
                  "value":"0a262f6962632e6c69676874636c69656e74732e74656e6465726d696e742e76312e48656164657212ce060ac7040a8b030a02080b1206636861696e31185f220b08c0ad93990610e8f9936a2a480a20d0c1b72a8bd2fb8255dd932749e273f0716bb8ea59a7ddd50f49b98e794afc87122408011220d08cb2654fcdf612eb4a496b524a98b8d30811a8b4915ffaacf16e646fefb8e032209c294d5b5b7f6d7fda0dbab2003460a7a58632181b19e5537d9a771c5a091a7c3a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855422094608d913e610f621e6a0f6cfbaa9f62df3bdf1d7860e26754ad652dcc8a589c4a2094608d913e610f621e6a0f6cfbaa9f62df3bdf1d7860e26754ad652dcc8a589c5220048091bc7ddc283f77bfbf91d73c44da58c3df8a9cbc867405d8b7f3daada22f5a2004f5c42bdda1a60e0b34186940be511c2c30525779a9abe48790fa5dce49c1876220e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b8556a20e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b8557214fca1657d0c3f9a1b205fb8052926211eec6c51a912b601085f1a480a20ff4a9eec58c1d5a7db964601c3d104212d614cad875d2686651e553cfc882ae9122408011220be6be11bdde35a08e5d6fd50b40cfba6d6c55864917936b88c13ddbce336a79b226808021214fca1657d0c3f9a1b205fb8052926211eec6c51a91a0c08c5ad93990610f0d0869301224087d23ab99670406ed060a753e75a4355fa97507dde9f8fb62c932eaea0439a3f254573eb2ebad091fa88fb352165f8eec408a510b2ce62a0a63750eb7bee5e06127e0a3c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a123c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a180a1a021054227e0a3c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a123c0a14fca1657d0c3f9a1b205fb8052926211eec6c51a912220a2055fd8f8f7c9a1819c0b502db2826fdb560bb5a92f29fcbbd9d692834a07b3db5180a180a"
               }
            ]
         }
      ]
   },
   {
      "msg_index":1,
      "events":[
         {
            "type":"connection_open_confirm",
            "attributes":[
               {
                  "key":"connection_id",
                  "value":"connection-0"
               },
               {
                  "key":"client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_client_id",
                  "value":"07-tendermint-0"
               },
               {
                  "key":"counterparty_connection_id",
                  "value":"connection-0"
               }
            ]
         },
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/ibc.core.connection.v1.MsgConnectionOpenConfirm"
               },
               {
                  "key":"module",
                  "value":"ibc_connection"
               }
            ]
         }
      ]
   }
]
```

After `MsgConnectionOpenConfirm` successfully executes, the connection end on both `chain1` and `chain2` is in state `STATE_OPEN`. We can use ibc-go's REST interface to check; first for `chain1` by simply entering `http://localhost:27001/ibc/core/connection/v1/connections/connection-0`:

```json
{
  "connection": {
    "client_id": "07-tendermint-0",
    "versions": [
      {
        "identifier": "1",
        "features": [
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
      }
    ],
    "state": "STATE_OPEN",
    "counterparty": {
      "client_id": "07-tendermint-0",
      "connection_id": "connection-0",
      "prefix": {
        "key_prefix": "aWJj"
      }
    },
    "delay_period": "0"
  },
  "proof": null,
  "proof_height": {
    "revision_number": "0",
    "revision_height": "120"
  }
}
```

And then also for `chain2` by simply entering `http://localhost:27011/ibc/core/connection/v1/connections/connection-0`:

```json
{
  "connection": {
    "client_id": "07-tendermint-0",
    "versions": [
      {
        "identifier": "1",
        "features": [
          "ORDER_ORDERED",
          "ORDER_UNORDERED"
        ]
      }
    ],
    "state": "STATE_OPEN",
    "counterparty": {
      "client_id": "07-tendermint-0",
      "connection_id": "connection-0",
      "prefix": {
        "key_prefix": "aWJj"
      }
    },
    "delay_period": "0"
  },
  "proof": null,
  "proof_height": {
    "revision_number": "0",
    "revision_height": "125"
  }
}
```

## Graphics

The sequence diagram was generated with the following code:

```
sequenceDiagram
    participant chain1
    participant hermes
    participant chain2
    hermes->>chain1: MsgConnectionOpenInit
    Note over chain1: ConnOpenInit succeeds at height 61
    hermes->>chain1: MsgUpdateClient
    Note over chain1: chain2's consensus state updated to height 72
    Note over chain1: MsgUpdateClient succeeds at height 73
    hermes-->>chain1: query chain2's client_state (height 73)
    hermes-->>chain1: query proof_init (height 73)
    hermes-->>chain1: query proof_client (height 73)
    hermes-->>chain1: query proof_consensus (height 73)
    hermes->>chain2: MsgUpdateClient
    Note over chain2: chain1's consensus state updated to height 7
    hermes->>chain2: MsgConnectionOpenTry
    Note over chain2: Verify proofs against chain1's consensus state at height 74
    Note over chain2: MsgUpdateClient and ConnOpenTry succeed at height 74
    hermes->>chain2: MsgUpdateClient
    Note over chain2: chain1's consensus state updated to height 84
    Note over chain2: MsgUpdateClient succeeds at height 85
    hermes-->>chain2: query chain1's client_state (height 85)
    hermes-->>chain2: query proof_try (height 85)
    hermes-->>chain2: query proof_client (height 85)
    hermes-->>chain2: query proof_consensus (height 85)
    hermes->>chain1: MsgUpdateClient
    Note over chain1: chain2's consensus state updated to height 86
    hermes->>chain1: MsgConnectionOpenAck
    Note over chain1: Verify proofs against chain2's consensus state at height 86
    Note over chain1: MsgUpdateClient and ConnOpenAck succeed at height 95
    hermes-->>chain1: query proof_ack (height 94)
    hermes->>chain2: MsgUpdateClient
    Note over chain2: chain1's consensus state updated to height 95
    hermes->>chain2: MsgConnectionOpenConfirm
    Note over chain2: Verify proof against chain1's consensus state at height 95
    Note over chain2: MsgUpdateClient and ConnOpenConfirmck succeed at height 95
```

using [Mermaid](https://mermaid-js.github.io)'s [live editor](https://mermaid.live).