Make sure you have installed Go and [set the GOPATH](https://github.com/tendermint/tendermint/wiki/Setting-GOPATH).

You should be able to install the latest with a simple `go get -u github.com/tendermint/tendermint`.
The `-u` makes sure all dependencies are updated as well. 

Note that this should work in most cases but can break without our control because we depend on code we don't own. For dependency management, we use `glide` to lock dependencies to particular commits.

Install `glide`:

```
go get https://github.com/Masterminds/glide
```

Install tendermint. If you have not already run `go get`, make a directory and clone:

```
mkdir -p $GOPATH/src/github.com/tendermint
git clone https://github.com/tendermint/tendermint $GOPATH/src/github.com/tendermint/tendermint
```

Now,

```
cd $GOPATH/src/github.com/tendermint/tendermint
glide install
go install ./cmd/tendermint
```

The latest Tendermint Core version is now installed. Check by running `tendermint`. 

Initialize a sample tendermint directory with an example genesis file (in `~/.tendermint`):

```
tendermint init
```

Now run the tendermint node:

```
tendermint node --proxy_app=dummy
```

This will run the dummy application in-process.

See the [application developers guide](https://github.com/tendermint/tendermint/wiki/Application-Developers) for more details on building and running applications.
