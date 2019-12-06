[dhsm-signer](https://github.com/niclabs/dhsm-signer) is a local implementation of a DNSSEC zone signer, that uses PKCS#11.

Their building instructions are on the [project README].

## How to use it with DTC

First, you have to have the [library compiled](https://github.com/niclabs/dtc/wiki/Library-Compilation), the [configurations created](https://github.com/niclabs/dtc/wiki/Create-Configurations) and the nodes deployed [with real or virtual machines](https://github.com/niclabs/dtc/wiki/Nodes-Compilation) or [with Docker](https://github.com/niclabs/dtc/wiki/Quick-Node-Deployment). 

Then, you need to set the `-p` parameter to point to the `dtc.so` library location.

Finally, you execute the dHSM-signed as explained on its README.