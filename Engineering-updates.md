# Engineering updates

_The engineering team at Interchain GmbH shares on a bi-weekly basis, on the last day of their 2-week iterations, an update on the progress of the work, the decisions made and the short-term plans with respect to the development of ibc-go._

---

_July 8th, 20222_

Today is the last day for iteration 13 and we have:

- made a lot of progress on the issues for the [02-client refactor](https://github.com/orgs/cosmos/projects/7/views/14). 
- very good progress on adding automated e2e tests to our CI (you can see in some PRs GitHub actions running e2e tests using [ibctest](https://github.com/strangelove-ventures/ibctest) framework).
- worked on several improvements for [applications](https://github.com/cosmos/ibc-go/pull/1675), [middleware](https://github.com/cosmos/ibc-go/pull/1639) and [fee middleware](https://github.com/cosmos/ibc-go/pull/1665) documentation.
- removed crossing hellos in [04-channel](https://github.com/cosmos/ibc-go/pull/1317) (many thanks to @vuong177 for his contribution) and [03-connection](https://github.com/cosmos/ibc-go/pull/1672).
- released [v4.0.0-rc0](https://github.com/cosmos/ibc-go/releases/tag/v4.0.0-rc0).

Next iteration we are going to try to focus on wrapping up the 02-client refactor and all the remaining work for the final release of [v4.0.0](https://github.com/cosmos/ibc-go/milestone/26). We will also resume work on upgrading to SDK 0.46 on a branch based on v3 (we are thinking at this moment that it would be possible to release this upgrade first as a new minor version in the v3 release line, so that it can be used in the Rho upgrade of the Cosmos Hub).

That's all for this week, folks. Happy IBCing!