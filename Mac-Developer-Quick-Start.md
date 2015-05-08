You'll need Homebrew.

Once you have that, here's a script that sets up the dependencies. If you already have some of these dependencies installed with brew, make sure to do `brew update` and `brew upgrade` to make sure you have the latest versions.

Finally, head back to [Developer Quick Start](https://github.com/tendermint/tendermint/wiki/Developer-Quick-Start) to compile and run Tendermint.

```bash
brew update
brew install go git hg gmp
echo "export GOPATH=$HOME/go" >> ~/.bashrc
source ~/.bashrc
```