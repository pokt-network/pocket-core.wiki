## Response To Dispatch Request
````
[
  {
    "<blockchain_name>V<version>|NetID <netid>": [
      "ip1:port1",
      "ip2:port2",
      "ip3:port3"
    ]
  },
  {
    "<blockchain_name>V<version>|NetID <netid>": [
      "ip4:port4",
      "ip5:port5",
      "ip6:port6"
    ]
  }
]
````
### Example Request Response
##### Request
````
{
  "DevID": "DEVID1",
  "Blockchains": [
    {
      "Name": "ethereum",
      "NetID": "1",
      "Version": "0"
    },
    {
      "Name": "bitcoin",
      "NetID": "1",
      "Version": "0"
    }
  ]
}
````
##### Response
````
[
  {
    "ethereumV0|NetID 1": [
      "8.8.8.8:8081"
    ]
  },
  {
    "bitcoinV0|NetID 1":[
    "8.8.8.8:8081",
    "8.8.8.9:8081"
    ]
  }
]
````