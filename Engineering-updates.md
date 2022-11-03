_The engineering team at Interchain GmbH shares on a bi-weekly basis, on the last **and** the first day of their 2-week iterations, an update on the progress of the work, the decisions made and the short-term plans with respect to the development of ibc-go._

---

_October 31st, 2022_

In iteration 22 our first priority is going to be tagging the following releases:

- `v2.5.0`, `v3.4.0`, `v4.2.0` and `v5.1.0` with the optional `memo` field in `FungibleTokenPacketData`.
- `v6.0.0-beta1` with the current status of the work on the ICA improvements.

Besides that, we are going to do a security audit of the ICA changes.

If time permits, we might start picking up again issues from the 02-client refactor.

---

_October 28th, 2022_

In iteration 21 we have tagged a few releases: 

- [`v2.4.2`](https://github.com/cosmos/ibc-go/releases/tag/v2.4.2) with Cosmos SDK v0.45.10.
- [`v3.3.1`](https://github.com/cosmos/ibc-go/releases/tag/v3.3.1) with Cosmos SDK v0.45.10.
- [`v4.1.1`](https://github.com/cosmos/ibc-go/releases/tag/v4.1.1) with Cosmos SDK v0.45.10.
- [`v5.0.1`](https://github.com/cosmos/ibc-go/releases/tag/v5.0.1) with Cosmos SDK v0.46.3.

The `memo` field has been added to `FungibleTokenPacketData` and the `SendPacket` API has been simplified.

---

_October 17th, 2022_

In iteration 21 we are continuing with the work on ICA improvements and collaborating with contributors to add a `memo` field to `FungibleTokenPacketData`.

---

_October 14th, 2022_

In iteration 20 we have tagged the following releases:

- [`v5.0.0`](https://github.com/cosmos/ibc-go/releases/tag/v5.0.0) with Cosmos SDK v0.46.1.
- [`v6.0.0-alpha1`](https://github.com/cosmos/ibc-go/releases/tag/v6.0.0-alpha1).

---

_October 3rd, 2022_

In iteration 20 we are continuing with the work on ICA improvements and we are planning to tag `v6.0.0-alpha1`. We are also planning to tag the final release of `v5.0.0`.

---

_September 30th, 20222_

In iteration 19 we made a lot of progress on ICA improvements, which resulted in the first pre-release for v6.0.0. We tagged several releases:

- [`v3.3.0`](https://github.com/cosmos/ibc-go/releases/tag/v3.3.0) and [`v4.1.0`](https://github.com/cosmos/ibc-go/releases/tag/v4.1.0) contain both a fix for a security vulnerability in the ICS-27 host submodule. Because of this vulnerability we decided to discontinue the `v3.0.x`, `v3.1.x`, `v3.2.x` and `v4.0.x` release lines. But please be also aware that `v3.3.0` and `v4.1.0` contain a bug that prevents fee-enabled ICA channels to be reopened again in close of channel closure due to packet timeout.
- [`v5.0.0`](https://github.com/cosmos/ibc-go/releases/tag/v5.0.0) with the upgrade to Cosmos SDK v0.46.1.
- [`v6.0.0-alpha1`](https://github.com/cosmos/ibc-go/releases/tag/v6.0.0-alpha1) with ICA improvements.

For v6.0.0 we have decided to include several more changes besides the improvements for ICA (see the [milestone](https://github.com/cosmos/ibc-go/milestone/35) for more details). These are:

- Adding a `metadata` field to `FungibleTokenPacketData`.
- [Making `SendTransfer` method private](https://github.com/cosmos/ibc-go/issues/1918).
- [Including the packet sequence in `MsgTransferResponse`](https://github.com/cosmos/ibc-go/issues/1969).
- [Improving the `SendPacket` interface](https://github.com/cosmos/ibc-go/issues/1395).

We have also articulated in a document the process that we envision for taking [maintanership of application developed by other engineering teams](https://github.com/cosmos/ibc-go/pull/2453).

---

_September 19th, 20222_

In iteration 19 we are continuing with the work on ICA improvements and we are planning to tag `v6.0.0-alpha1`. We are also planning to tag the final release of `v5.0.0`.

---

_September 16th, 20222_

In iteration 18 we have been working mostly on the ICA improvements feature that will be released as `v6.0.0` (see the [milestone](https://github.com/cosmos/ibc-go/milestone/35) or [project board](https://github.com/orgs/cosmos/projects/7/views/23).

---

_September 5th, 20222_

In iteration 18 we are going to focus on ICA improvements. Initially we thought we could release these changes in a new minor version of the v5 release line (i.e. `v5.1.0`), but while working on the feature we had to make some API breaking changes (see this [PR](https://github.com/cosmos/ibc-go/pull/2133) for details), so we will release this instead as `v6.0.0`. That means the 02-client refactor work will be released as `v7.0.0`. During this iteration we will do a first internal audit of the changes. Follow the progress on the [milestone](https://github.com/cosmos/ibc-go/milestone/35) or [project board](https://github.com/orgs/cosmos/projects/7/views/23).

For the `v5.0.0` release, we are going to tag `v5.0.0-rc2` during this iteration. Hopefully that will be the last RC, and, if no issues are found, in two weeks maximum we will tag the final release.

---

_September 2nd, 20222_

In iteration 17 we have been working mostly on automating some e2e tests for the `v5.0.0` release and on the ICA improvements (see the [milestone](https://github.com/cosmos/ibc-go/milestone/35) and [project board](https://github.com/orgs/cosmos/projects/7/views/23).

---

_August 22nd, 20222_

We have started iteration 17 today and we have 2 main themes for this iteration:

### v5.0.0

We are going to finish the QA for v5.0.0 and tag at least the first release candidate. Follow the progress on the [v5.0.0 milestone](https://github.com/cosmos/ibc-go/milestone/33).

### Interchain accounts improvements

We are going to work on ICA improvements. We have decided to prioritize this work over 02-client refactor and channel upgradability for a few reasons:

  - We have received a lot of feedback regarding interchain accounts and, even though interchain ccounts was released with ibc-go [v3.0.0 in March](https://github.com/cosmos/ibc-go/releases/tag/v3.0.0), adoption has been slow (i.e. there is still not a controller chain in the Cosmos ecosystem). One reason has to do with the fact that v3.0.0 did not ship with a custom authentication module. We developed one for demo purposes in the [cosmos/interchain-accounts-demo repository](https://github.com/cosmos/interchain-accounts-demo), but it turns out that teams were copying the code or importing it directly, and since that module is **not** production ready, we have decided to move it to ibc-go and release it with all the guarantees. 
  - With the release of Cosmos SDK v0.46 the new design of `x/gov` and `x/group` allow for arbitrary message passing via the Cosmos SDK's `MsgServiceRouter`. When a proposal is accepted it allows the state machine to execute an arbitrary number of `sdk.Msg`s. Since this functionality has been introduced it has become clear that `x/gov` and `x/group` act as authentication modules with respect to interchain accounts integration.

This improvement will, at a high level, consist of:

- Introducing a new `MsgServer` to `27-interchain-accounts/controller` and incrementally move towards deprecation of public APIs ([`RegisterInterchainAccount`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/apps/27-interchain-accounts/controller/keeper/account.go#L19) and [`SendTx`](https://github.com/cosmos/ibc-go/blob/v4.0.0/modules/apps/27-interchain-accounts/controller/keeper/relay.go#L18)). This allows for existing app developers to simply change their code from a public API call to message passing.
- Adding CLI commands to route new `MsgRegisterAccount` and `MsgSendTx` to the `27-interchain-accounts` message server.

Please follow the progress on the work for this improvement on the [`v5.1.0` milestone](https://github.com/cosmos/ibc-go/milestone/35) and on the [project board](https://github.com/orgs/cosmos/projects/7/views/23).

The work on 02-client refactor will continue possibly in the next iteration.

---

_August 19th, 20222_

Iteration 15 is ending today and we have:

- Tagged the final [`v4.0.0`](https://github.com/cosmos/ibc-go/releases/tag/v4.0.0) release with Fee Middleware.
- Tagged a couple of new minor releases:[`v3.2.0`](https://github.com/cosmos/ibc-go/releases/edit/v3.2.0) an [`v2.4.0`](https://github.com/cosmos/ibc-go/releases/tag/v2.4.0).
- Automated a large number of e2e tests for the QA for [v5](https://github.com/cosmos/ibc-go/issues/1800). These tests will be used from now on the QA phase of our releases and will save us a lot of time doing manual testing. This is a huge achievement!

---

_August 5th, 20222_

Iteration 15 is ending today and we have:

- Tagged a few releases:
  - For v4 with fee middleware:[`v4.0.0-rc1`](https://github.com/cosmos/ibc-go/releases/tag/v4.0.0-rc1) and [`v4.0.0-rc2`](https://github.com/cosmos/ibc-go/releases/tag/v4.0.0-rc2).
  - For v5 with Cosmos SDK 0.46: [`v5.0.0-beta1`](https://github.com/cosmos/ibc-go/releases/tag/v5.0.0-beta1). 
  - Patch releases for v2 and v3: [`v2.1.2`](https://github.com/cosmos/ibc-go/releases/tag/v2.1.2), [`v2.2.2`](https://github.com/cosmos/ibc-go/releases/tag/v2.2.2), [`v2.3.1`](https://github.com/cosmos/ibc-go/releases/tag/v2.3.1), [`v3.0.2`](https://github.com/cosmos/ibc-go/releases/tag/v3.0.2) and [`v3.1.1`](https://github.com/cosmos/ibc-go/releases/tag/v3.1.1).
- Merged a very important chunk of work for the 02-client work regarding [the refactor of the solomachine generic verification methods and signbytes simplification](https://github.com/cosmos/ibc-go/pull/1687) and written an [ADR](https://github.com/cosmos/ibc-go/pull/1846) to explain why this refactor was needed and what architectural decisions have been made.
- Completed multiple issues on channel upgradability.

For next iteration, at a high level, the main topics we will focus are:

- Working on the QA for v5, so that we tag a `v5.0.0-rc1` release.
- Working on the remaining issues for the [02-client refactor beta milestone](https://github.com/cosmos/ibc-go/milestone/25) with the goal of tagging a new beta tag once they are completed. We will also work on the issues to write the light client development guide.
- Once [the PR with the feature branch for the 02-client refactor](https://github.com/cosmos/ibc-go/pull/1871) is merged, we will be able to unblock the work on channel upgradability. We need to merge this PR first to `main` to be able to use the new `VerifyMembership/VerifyNonMembership` functions.
- We will probably tag a few new releases for v2 and v3: `v2.4.0` and `v3.2.0`.

---

_July 22th, 20222_

Iteration 14 has ended today and we have:

- Finished the remaining issues that required code changes for [v4.0.0](https://github.com/cosmos/ibc-go/milestone/26), mainly:
  - Adding a [migration](https://github.com/cosmos/ibc-go/pull/1680) to fix any malformed trace path information that could have been generated as a result of transfering tokens whose base denomination contains slashes to a receiving chain that had not upgraded to adding support for it. The transfer module consensus version has been bumped to version 2.
  - Changing the [parsing function that splits the full denomation into trace path and base denomination]((https://github.com/cosmos/ibc-go/pull/1730)) to use the channel ID (instead of the port ID `transfer`) as the reference.
- Almost completed all the issues for the [02-client refactor](https://github.com/orgs/cosmos/projects/7/views/14). There are a few issues in review and a couple of issues that still need to done next iteration.
- Made lots of progress on the [automated e2e tests](https://github.com/cosmos/ibc-go/milestone/32).
- Spent some time reviewing two PRs opened by @faddat: one that updates and improves the [linting used in the repository](https://github.com/cosmos/ibc-go/pull/1418); and another one that upgrades to [Cosmos SDK 0.46](https://github.com/cosmos/ibc-go/pull/1653). We appreciate very much the contribution of @faddat and him acting very quickly on our feedback.

For next iteration:

- Probably on Monday we will cut a `v4.0.0-rc1` tag. The code for v4.0.0 should now be complete and, unless bugs are found, the final v4.0.0 release should follow the week after. We still have [some manual testing to do](https://github.com/cosmos/ibc-go/issues/1757), but we don't expect that it will surface any issues.
- We should be able also to finalize all the issues for the 02-client refactor. At some point during the iteration we should also be able to cut a `02-client-refactor-beta1` tag. We will also start our QA process for this feature.
- Regarding the upgrade to Cosmos SDK 0.46, we have decided to release this as v5.0.0 (i.e. after v4.0.0). What was mentioned in the previous update about releasing the upgrade to SDK 0.46 as a new minor version of the v3 release line was not possible: the upgrade to SDK 0.46 contains API breaking changes and according to our [release policy](https://github.com/cosmos/ibc-go/blob/main/RELEASES.md) we need to release those changes as a new major version. Hopefully early in the first week of the iteration we will create a `v5.0.0-beta1` tag.
- And last, but not least, we will start working on the issues for [channel upgradability](https://github.com/orgs/cosmos/projects/7/views/17) and potentially also make a start on [adding the new channel type](https://github.com/orgs/cosmos/projects/7/views/20).

We have also now updated the [roadmap of ibc-go for Q3](https://github.com/cosmos/ibc-go/blob/main/docs/roadmap/roadmap.md). Please check it out if you're interested to read about our plans for this quarter.

That's all for this iteration, folks. Happy IBCing!

---

_July 8th, 20222_

Today is the last day for iteration 13 and we have:

- Made a lot of progress on the issues for the [02-client refactor](https://github.com/orgs/cosmos/projects/7/views/14).
- Very good progress on adding automated e2e tests to our CI (you can see in some PRs GitHub actions running e2e tests using [ibctest](https://github.com/strangelove-ventures/ibctest) framework).
- Worked on several improvements for [applications](https://github.com/cosmos/ibc-go/pull/1675), [middleware](https://github.com/cosmos/ibc-go/pull/1639) and [fee middleware](https://github.com/cosmos/ibc-go/pull/1665) documentation.
- Removed crossing hellos in [04-channel](https://github.com/cosmos/ibc-go/pull/1317) (many thanks to @vuong177 for his contribution) and [03-connection](https://github.com/cosmos/ibc-go/pull/1672).
- Released [`v4.0.0-rc0`](https://github.com/cosmos/ibc-go/releases/tag/v4.0.0-rc0).

Next iteration we are going to try to focus on wrapping up the 02-client refactor and all the remaining work for the final release of [v4.0.0](https://github.com/cosmos/ibc-go/milestone/26). We will also resume work on upgrading to SDK 0.46 on a branch based on v3 (we are thinking at this moment that it would be possible to release this upgrade first as a new minor version in the v3 release line, so that it can be used in the Rho upgrade of the Cosmos Hub).

That's all for this iteration, folks. Happy IBCing!