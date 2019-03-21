### Example Dispatch Request Response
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
   "name": "ETH",
   "version": "0",
   "netid": "4",
   "ips": [
    "8.8.8.8:8081"
   ]
  },
 {
   "name": "BTC",
   "version": "0",
   "netid": "1",
   "ips": [
    "8.8.8.9:8081"
   ]
 }
]
````