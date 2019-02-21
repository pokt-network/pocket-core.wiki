## Example Config Files
This page will serve a simple reference of example configuration files for Pocket Core MVP node operators.


_NOTE: Not all configuration files will be relevant to your specific node. If you are not an internal Pocket Developer, please ignore the configuration files under 'Dispatch Node'._

***
### All Nodes
Example **chains.json** file (should be located in the pocket data directory).

````
[
  {
    "blockchain": {
      "name": "ethereum",
      "netid": "0",
      "version": "0"
    },
    "port": "8545",
    "medium": "rpc"
  },
  {
    "blockchain": {
      "name": "bitcoin",
      "netid": "0",
      "version": "0"
    },
    "port": "8332",
    "medium": "rpc"
  }
]
````
`name` is the name of the hosted blockchain. As of now, the convention is to put the full name of the network (as shown above)

`netid` is the network id that you are running of the specific hosted blockchain.

`version` is the version of the client running. For MVP, this should always be set to 0

`port` is the local port that you are running the hosted chain rpc client on.

***
### Dispatch Node Only
Example **developer_whitelist.json** file
````
[
    "DEVID1",
    "DEVID2",
    "DEVID3"
]
````

Example **service_whitelist.json**
````
[
    "GID1",
    "GID2",
    "GID3"
]
````