_The engineering team at Interchain GmbH shares on a bi-weekly basis, on the last day of their 2-week iterations, an update on the progress of the work, the decisions made and the short-term plans with respect to the development of ibc-go._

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

- Finished the remaining issues that required code changes for [`v4.0.0`](https://github.com/cosmos/ibc-go/milestone/26), mainly:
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