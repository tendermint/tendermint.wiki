### Install dependencies

You can develop on Ubuntu or Mac.

[Ubuntu Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Ubuntu-Developer-Quick-Start)

[Mac Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Mac-Developer-Quick-Start)

### Initialize Tendermint

Fetch the code:

    go get github.com/tendermint/tendermint
    # If you see an error about no buildable source files, you can ignore it.

Compile and run:

    cd $GOPATH/src/github.com/tendermint/tendermint
    make
    ./build/tendermint node

This creates the default Tendermint node configuration at `~/.tendermint/config.toml`.

### Edit your config file

When `tendermint node` is first run, a file will be create in `~/.tendermint/config.toml`.  For example, you can change the seed node by editing the following line:

```toml
# in ~/.tendermint/config.toml:
SeedNode =        "188.166.55.222:8080"
```

### Coding style

* Go
  * Use gofmt. Consider vim-go or gosublime.
  * Write godoc. 
  * Write tests.
  * Tabs, not spaces

### First pull request
You can make your first pull request in an hour or so!

* Fix a bug: https://github.com/tendermint/tendermint/issues
* Write a unit test
* Pull requests that only add comments or documentation are still cool

### Docker

To install using docker:

```
sudo apt-get install docker.io
# set up tendermint_root
sudo docker run -v $(pwd)/tendermint_root:/tendermint_root tendermint/tendermint
```

## Welcome aboard!

![ship](http://i.imgur.com/Z2it1La.png)