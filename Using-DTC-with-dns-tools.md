[dns-tools](https://github.com/niclabs/dns-tools) is a set of tools for zone digest and DNSSEC zone signer. Their building instructions are in the project's [README](https://github.com/niclabs/hsm-tools/blob/master/README.md).

## How to use it with DTC

First, you have to have the [library compiled](https://github.com/niclabs/dtc/wiki/Library-Compilation), the [configurations created](https://github.com/niclabs/dtc/wiki/Create-Configurations) and the nodes deployed [with real or virtual machines](https://github.com/niclabs/dtc/wiki/Nodes-Compilation) or [with Docker](https://github.com/niclabs/dtc/wiki/Quick-Node-Deployment). 

Then, you need to set the `-p` parameter to point to the `dtc.so` library location.

Finally, you execute the dns-tools `sign` as explained on its [README](https://github.com/niclabs/dns-tools).