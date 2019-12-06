## System Requirements (Recommended)

* Debian 10.2 (Buster)
* 1 GB of RAM
* At least 1 GB of available local storage (for keyshare database)

## How to build

The following libraries should be installed in the systems which are going to use the compiled library:

* git
* tar
* wget
* libzmq3-dev v4 or greater (for zmq communication with the nodes)
* libczmq-dev (for zmq communication with the nodes)
* gcc
* Go (1.13.4 or higher)

On [Debian 10 (Buster)](https://www.debian.org), with a sudo-enabled user, the commands to run to install dependencies and 
build are the following:

```bash
# Install requirements
sudo apt install libzmq3-dev libczmq-dev build-essential pkg-config git tar wget
```

Then, you need to install Go 1.13.4 or higher. You can find how to install Go on [its official page](https://golang.org/doc/install).

The following command allows you to clone this repository.
```
# Clone and compile repository
git clone https://github.com/niclabs/dtcnode
```

Finally, you can build the program, executing the following commands:

```
cd dtcnode
go build
```

The program will be named `dtcnode` and will be compiled on the same folder as the cloned git repository. 
