Thanks for considering making contributions to Tendermint!

Please follow standard github best practices: fork the repo, branch from the tip of develop, make some commits, and submit a pull request to develop. See the [open issues](https://github.com/tendermint/tendermint/issues) for things we need help with!

Please make sure to use `gofmt` before every commit - the easiest way to do this is have your editor run it for you upon saving a file.

# Dependencies

We use [glide](https://github.com/masterminds/glide) to manage dependencies.
That said, the master branch of every Tendermint repository should just build with `go get`, which means they should be kept up-to-date with their dependencies so we can get away with telling people they can just `go get` our software.
Since some dependencies are not under our control, a third party may break our build, in which case we can fall back on `glide install`. Anything with an executable, such as apps, tools, and the core, should use glide.

# Testing

All repos should be hooked up to circle. 
If they have `.go` files in the root directory, they will be automatically tested by circle using `go test -v -race ./...`. If not, they will need a `circle.yml`. Ideally, every repo has a `Makefile` that defines `make test` and includes its continuous integration status using a badge in the README.md.

# Branching Model

User-facing repos should adhere to the branching model: http://nvie.com/posts/a-successful-git-branching-model/.
That is, these repos should be well versioned, and any merge to master requires a version bump and tagged release.

Libraries need not follow the model strictly, but would be wise to.

# Release

Before merging to master on github.com/tendermint/tendermint or on github.com/tendermint/tmsp, integration tests should be run by pushing to a `staging` branch. 
If the tests pass, the new release may be pushed out and merged to master. 
On pushing to master, the integration tests should be run again.

The integration tests include:
  - test all github.com/tendermint dependencies
  - test counter/dummy from bash through rpc (socket and grpc)
  - mintnet/netmon deploy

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

