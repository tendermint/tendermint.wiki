Thanks for considering making contributions to Tendermint!

Please follow standard github best practices: fork the repo, branch from the tip of develop, make some commits, and submit a pull request to develop. See the [open issues](https://github.com/tendermint/tendermint/issues) for things we need help with!

Please make sure to use `gofmt` before every commit - the easiest way to do this is have your editor run it for you upon saving a file.

# Dependencies

All user-facing repos (core, tools, apps, ie. repos with executables) should use [glide](https://github.com/masterminds/glide) to vendor dependencies.
Libraries need not use glide, though they should.

# Testing

All repos should be hooked up to circle. 
If they have `.go` files in the root directory, they will be automatically tested by circle using `go test -v -race ./...`. If not, they will need a `circle.yml`. Ideally, every repo has a `Makefile` and defines `make test`.

# Branching Model

User-facing repos should adhere to the branching model: http://nvie.com/posts/a-successful-git-branching-model/.
That is, these repos should be well versioned, and any merge to master requires a version bump and tagged release.

Libraries need not follow the model strictly, but would be wise to.

# Release

Before merging to master on core repos, integration tests should be run by pushing to a `staging` branch. 
If the tests pass, the new release may be pushed out and merged to master. 
On pushing to master, the integration tests should be run again.

------

core:

- tendermint

- tmsp

libs:

- go-events

- go-config

- go-p2p

- go-logger

- go-db

- go-alert

- go-rpc

- go-crypto

- go-event-meter

- go-wire

- go-common

- go-merkle

- go-process

- go-clist

- go-ed25519

tools:

- mintnet

- network_testing

- netmon

apps:

- merkleeyes

- basecoin

- governmint

- geth-tmsp

js:

- js-tmsp

- js-wire

- js-merkleeyes

- nomnomcoin 

