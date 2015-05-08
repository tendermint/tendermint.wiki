### Dependencies

Install the dependencies.

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install make screen gcc git mercurial libc6-dev pkg-config libgmp-dev

### Install Go

Install Go separately, from here: <http://golang.org/doc/install>

Don't use `apt-get install golang`, it's still on an old version. Instead:

    wget <Go download url for your platform>
    tar -xzvf go*.tar.gz
    sudo mv go /usr/local/

Then, set up Go. For example:

    mkdir -p ~/go/src
    echo "export GOPATH=$HOME/go" >> ~/.bashrc
    echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc
    source ~/.bashrc

### Compile and run

Finally, head back to [Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Developer-Quick-Start) to compile and run Tendermint.