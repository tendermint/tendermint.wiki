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
    make get_deps
    make
    ./tendermint daemon

This creates the default Tendermint daemon configuration at `~/.tendermint/config.toml`.

### Edit your config file

When `./tendermint daemon` is first run, a file will be create in `~/.tendermint/config.toml`.  Edit the config file to include the following seed server:

```toml
SeedNode =        "23.239.22.253:8080"
```

You will also to need `~/.tendermint/genesis.json`.

```json
{
  "Accounts": [
    {
      "Address": "553722287BF1230C081C270908C1F453E7D1C397",
      "Amount":  200000000
    },
    {
      "Address": "AC89A6DDF4C309A89A2C4078CE409A5A7B282270",
      "Amount":  200000000
    }
  ],
  "Validators": [
    {
      "PubKey": [1, "932A857D334BA5A38DD8E0D9CDE9C84687C21D0E5BEE64A1EDAB9C6C32344F1A"],
      "Amount": 100000000,
      "UnbondTo": [
        {
          "Address": "553722287BF1230C081C270908C1F453E7D1C397",
          "Amount":  100000000
        }
      ]
    }
  ]
}
```

### Run Tendermint

Run the daemon again.

    ./tendermint daemon

Happy hacking!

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