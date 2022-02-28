# How to upgrade ibc-go

This is a step-by-step guide of how to upgrade ibc-go. The example explained in this guide assumes the following:

- An upgrade of ibc-go from v2 to v3.
- A chain running locally with a single validator node.
- A chain that starts from clean state.
- A chain with 2 accounts (1 validator, 1 wallet).
- The binary of the chain is the [`simapp`](https://github.com/cosmos/ibc-go/blob/main/testing/simapp/app.go) from ibc-go.

Therefore based on your own situation, you might need to adjust the parameters or commands presented here.

## Step 1: change the `gov` parameters in `genesis.json`

For the purposes of this example we are going to change some of the `gov` parameters in the `genesis.json` file, so that we can complete the upgrade faster. These are the changes needed:

```diff
"gov": {
  "starting_proposal_id": "1",
  "deposits": [],
  "votes": [],
  "proposals": [],
  "deposit_params": {
    "min_deposit": [
      {
        "denom": "stake",
-       "amount": "10000000"
+       "amount": "100"
      }
    ],
    "max_deposit_period": "172800s"
  },
  "voting_params": {
-   "voting_period": "172800s"
+   "voting_period": "180s"
  },
  "tally_params": {
    "quorum": "0.334000000000000000",
-   "threshold": "0.500000000000000000",
+   "threshold": "0.300000000000000000",
    "veto_threshold": "0.334000000000000000"
  }
},
```

The `amount` is decreased so that a smaller minimum deposit amount is needed to vote for the software upgrade proposal. The voting period is also decreased, so that we don't need to wait very long before the proposal passes. The `threshold` is also decreased to make sure that voting `yes` with the single validator account in the chain is enough to make the proposal pass. The voting period will not start until the proposal's deposit equals the minimim deposit amount. To learn more about the `gov` module, please read the [Cosmos SDK documentation](https://docs.cosmos.network/master/modules/gov/).

## Step 2: submit proposal for software upgrade

This is the command that we need to run:

```
./simd tx gov submit-proposal software-upgrade v3 \
--upgrade-height 50 \
--title v3 \
--description v3 \
--deposit 100stake \
--from validator \
--chain-id chain1 \
--keyring-backend test \
--home ../../gm/chain1 \
--node http://localhost:27000
```

The upgrade height is the block height at which the chain will panic if the proposal is accepted. It must be a block height that is committed after the voting period finishes (the proposal will not be considered as passed if the voting period finishes after the upgrade height, even if enough voting power has voted `yes` for the proposal). To find out the current block height we can run the command `./simd status --node http://localhost:27000`, which would give a similar output as this:

```
{"NodeInfo":{"protocol_version":{"p2p":"8","block":"11","app":"0"},"id":"55656b6e7e80499c2ca5727aa7e6516b6ac61cbd","listen_addr":"tcp://0.0.0.0:27003","network":"chain1","version":"0.34.14","channels":"40202122233038606100","moniker":"chain1","other":{"tx_index":"on","rpc_address":"tcp://0.0.0.0:27000"}},"SyncInfo":{"latest_block_hash":"17285EB6EF6A88A9B07F143A96BE7A83279D13D924413AB99DE406CA52A727E9","latest_app_hash":"6D5BC3DF2ACFBCAAA4023E5AEBD5EBD79DA5CB5C703821751569A83EAC145A28","latest_block_height":"2","latest_block_time":"2022-02-28T13:43:34.902134Z","earliest_block_hash":"1C99A7BD5CC6014D604CCBF135BC46C329B2FF8E368DD21AD2E48404E7F8F8B9","earliest_app_hash":"E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855","earliest_block_height":"1","earliest_block_time":"2021-11-05T10:07:02.833229Z","catching_up":false},"ValidatorInfo":{"Address":"C177A466BCB22688D7C197B5DE28CCBEB0D64090","PubKey":{"type":"tendermint/PubKeyEd25519","value":"j3nRik8uLd7xcA7VG8zsa7v7zhA/6iM5u6+w4V1I1zk="},"VotingPower":"10"}}
```

The `latest_block_height` is 2, so we chose 50 for the upgrade height to make sure that the voting period will finish before block height 50 is reached. 

We can now query the chain to get the proposal information by executing the command `./simd q gov proposals --node http://localhost:27000`, which would give a similar output as this:

```
pagination:
  next_key: null
  total: "0"
proposals:
- content:
    '@type': /cosmos.upgrade.v1beta1.SoftwareUpgradeProposal
    description: v3
    plan:
      height: "50"
      info: ""
      name: v3
      time: "0001-01-01T00:00:00Z"
      upgraded_client_state: null
    title: v3
  deposit_end_time: "2022-03-02T13:43:50.226506Z"
  final_tally_result:
    abstain: "0"
    "no": "0"
    no_with_veto: "0"
    "yes": "0"
  proposal_id: "1"
  status: PROPOSAL_STATUS_VOTING_PERIOD
  submit_time: "2022-02-28T13:43:50.226506Z"
  total_deposit:
  - amount: "100"
    denom: stake
  voting_end_time: "2022-02-28T13:46:50.226506Z"
  voting_start_time: "2022-02-28T13:43:50.226506Z"
```  

## Step 3: vote for the proposal

We vote `yes` for the proposal by executing the following command:

```
./simd tx gov vote 1 yes \
--from validator \
--chain-id chain1 \
--keyring-backend test
--home ../../gm/chain1 \
--node http://localhost:27000
```

Now we wait 180 seconds for the voting period to finish and when the block height reaches 50, then we can check that the proposal has passed by executing the command `./simd q gov proposals --node http://localhost:27000`, which would give a similar output as this:

```
pagination:
  next_key: null
  total: "0"
proposals:
- content:
    '@type': /cosmos.upgrade.v1beta1.SoftwareUpgradeProposal
    description: v3
    plan:
      height: "50"
      info: ""
      name: v3
      time: "0001-01-01T00:00:00Z"
      upgraded_client_state: null
    title: v3
  deposit_end_time: "2022-03-02T13:43:50.226506Z"
  final_tally_result:
    abstain: "0"
    "no": "0"
    no_with_veto: "0"
    "yes": "10000000"
  proposal_id: "1"
  status: PROPOSAL_STATUS_PASSED
  submit_time: "2022-02-28T13:43:50.226506Z"
  total_deposit:
  - amount: "100"
    denom: stake
  voting_end_time: "2022-02-28T13:46:50.226506Z"
  voting_start_time: "2022-02-28T13:43:50.226506Z"
```  

If we check the logs of the chain, then we can see that it has panicked at the expected block height:

```
[90m2:47PM[0m [1m[31mERR[0m[0m UPGRADE "v3" NEEDED at height: 50: 
[90m2:47PM[0m [1m[31mERR[0m[0m CONSENSUS FAILURE!!! [36merr=[0m"UPGRADE \"v3\" NEEDED at height: 50: " [36mmodule=[0mconsensus [36mstack=[0m"goroutine 140 [running]:\nruntime/debug.Stack()\n\truntime/debug/stack.go:24 +0x65\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2()\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:726 +0x4c\npanic({0x5388280, 0xc0010a6090})\n\truntime/panic.go:1038 +0x215\ngithub.com/cosmos/cosmos-sdk/x/upgrade.BeginBlocker({{0x7ffeefbff74d, 0x35}, 0xc00053ced0, {0x5a90630, 0xc000d04e50}, {0x5ae5318, 0xc0010a6b90}, 0xc0000dbc20, {0x5a81200, 0xc0011acd00}}, ...)\n\tgithub.com/cosmos/cosmos-sdk@v0.44.5/x/upgrade/abci.go:54 +0xc1f\ngithub.com/cosmos/cosmos-sdk/x/upgrade.AppModule.BeginBlock(...)\n\tgithub.com/cosmos/cosmos-sdk@v0.44.5/x/upgrade/module.go:130\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(_, {{0x5abfde8, 0xc000118008}, {0x5aea160, 0xc003ac5100}, {{0xb, 0x0}, {0xc000ee4d4a, 0x6}, 0x32, ...}, ...}, ...)\n\tgithub.com/cosmos/cosmos-sdk@v0.44.5/types/module/module.go:465 +0x218\ngithub.com/cosmos/ibc-go/v2/testing/simapp.(*SimApp).BeginBlocker(...)\n\tgithub.com/cosmos/ibc-go/v2/testing/simapp/app.go:476\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(_, {{0xc0039ff820, 0x20, 0x20}, {{0xb, 0x0}, {0xc000ee4d4a, 0x6}, 0x32, {0x36fd2600, ...}, ...}, ...})\n\tgithub.com/cosmos/cosmos-sdk@v0.44.5/baseapp/abci.go:193 +0x8fc\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(_, {{0xc0039ff820, 0x20, 0x20}, {{0xb, 0x0}, {0xc000ee4d4a, 0x6}, 0x32, {0x36fd2600, ...}, ...}, ...})\n\tgithub.com/tendermint/tendermint@v0.34.14/abci/client/local_client.go:280 +0x118\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(_, {{0xc0039ff820, 0x20, 0x20}, {{0xb, 0x0}, {0xc000ee4d4a, 0x6}, 0x32, {0x36fd2600, ...}, ...}, ...})\n\tgithub.com/tendermint/tendermint@v0.34.14/proxy/app_conn.go:81 +0x55\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp({0x5ac0b08, 0xc000ce4180}, {0x5ad47d0, 0xc000d2d720}, 0xc00000c960, {0x5ae2f40, 0xc000d2caa0}, 0x31)\n\tgithub.com/tendermint/tendermint@v0.34.14/state/execution.go:307 +0x3dd\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(_, {{{0xb, 0x0}, {0xc00002c510, 0x7}}, {0xc00002c518, 0x6}, 0x1, 0x31, {{0xc003a87cc0, ...}, ...}, ...}, ...)\n\tgithub.com/tendermint/tendermint@v0.34.14/state/execution.go:140 +0x171\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc00003f500, 0x32)\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:1635 +0x9fd\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc00003f500, 0x32)\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:1546 +0x305\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1()\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:1481 +0x87\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc00003f500, 0x32, 0x0)\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:1519 +0xc06\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc00003f500, 0xc0034c6e60, {0x0, 0x0})\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:2132 +0xb6e\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc00003f500, 0xc0034c6e60, {0x0, 0x40762a6})\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:1930 +0x2c\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc00003f500, {{0x5a81e20, 0xc0034c0578}, {0x0, 0x0}})\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:838 +0x40b\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc00003f500, 0x0)\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:782 +0x512\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\tgithub.com/tendermint/tendermint@v0.34.14/consensus/state.go:378 +0x12f\n"
```

## Step 4: swap the chain binary with new ibc-go version

We stop the chain and swap the binary now. After restarting the log shows that the upgrade is executed:

```
[90m3:01PM[0m [32mINF[0m ABCI Replay Blocks [36mappHeight=[0m49 [36mmodule=[0mconsensus [36mstateHeight=[0m49 [36mstoreHeight=[0m50
[90m3:01PM[0m [32mINF[0m Replay last block using real app [36mmodule=[0mconsensus
[90m3:01PM[0m [32mINF[0m applying upgrade "v3" at height: 50
[90m3:01PM[0m [32mINF[0m minted coins from module account [36mamount=[0m4stake [36mfrom=[0mmint [36mmodule=[0mx/bank
[90m3:01PM[0m [32mINF[0m executed block [36mheight=[0m50 [36mmodule=[0mconsensus [36mnum_invalid_txs=[0m0 [36mnum_valid_txs=[0m0
[90m3:01PM[0m [32mINF[0m commit synced [36mcommit=[0m436F6D6D697449447B5B37362030203234312031313220313234203134342036322037342039312031383720343820323436203331203633203539203339203139302035322035362031322030203533203232203833203235302037362033352036302032333520363620323437203234325D3A33327D
[90m3:01PM[0m [32mINF[0m committed state [36mapp_hash=[0m4C00F1707C903E4A5BBB30F61F3F3B27BE34380C00351653FA4C233CEB42F7F2 [36mheight=[0m50 [36mmodule=[0mconsensus [36mnum_txs=[0m0
[90m3:01PM[0m [32mINF[0m Completed ABCI Handshake - Tendermint and App are synced [36mappHash=[0m"\x12�,J���\"��\x0f��7\x10M��:��\x10Z�Ռ�\x16-1�b" [36mappHeight=[0m49 [36mmodule=[0mconsensus
```

In this particular example the upgrade has set the host and controller submodule params of ICS-27. And we can check that those parameters are set:

`./simd q interchain-accounts controller params --height 100 --node http://localhost:27000`

```
controller_enabled: true
```

`./simd q interchain-accounts host params --height 100 --node http://localhost:27000`

```
allow_messages:
- /cosmos.bank.v1beta1.MsgSend
host_enabled: true
```