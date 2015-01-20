You can develop on Ubuntu or Mac.

[Ubuntu Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Ubuntu-Developer-Quick-Start)

[Mac Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Mac-Developer-Quick-Start)

### Running Tendermint

    go get github.com/tendermint/tendermint
    # If you see an error about no buildable source files, you can ignore it.

Compile and run:

    cd $GOPATH/src/github.com/tendermint/tendermint
    make get_deps
    make
    ./tendermint daemon

This creates the default Tendermint daemon configuration at `~/.tendermint/config.toml`.

Run the daemon again.

    ./tendermint daemon

Happy hacking!

### Coding style

* Go
  * Standard formatting. Using `gofmt` before committing. 
  * Write godoc. 
  * Write tests.
  * Tabs, not spaces

### First pull request
You can make your first pull request in an hour or so!

* Fix a bug: https://github.com/tendermint/tendermint/issues
* Write a unit test
* Pull requests that only add comments or documentation are still cool


## Welcome aboard!

![ship](http://i.imgur.com/Z2it1La.png)