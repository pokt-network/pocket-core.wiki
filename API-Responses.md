### Example Dispatch Request Response
##### Request
````
{
  "DevID": "DEVID1",
  "Blockchains": [
    {
      "Name": "ethereum",
      "NetID": "1"
    },
    {
      "Name": "bitcoin",
      "NetID": "1"
    }
  ]
}
````
##### Response
````
[
  {
   "name": "ETH"
   "netid": "4",
   "ips": [
    "8.8.8.8:8081"
   ]
  },
 {
   "name": "BTC"
   "netid": "1",
   "ips": [
    "8.8.8.9:8081"
   ]
 }
]
````