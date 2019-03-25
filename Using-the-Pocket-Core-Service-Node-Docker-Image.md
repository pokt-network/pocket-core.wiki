# Configuring your Pocket Core docker image

Below you will find all the necessary steps to run the Pocket Core MVP image.

# Environment variables configuration

_NOTE: For more information about the configuration files, please refer to [config-files-for-pocket-core-mpv](https://github.com/pokt-network/pocket-core/wiki/Config-Files-For-Pocket-Core-MVP)_

## Server configuration related variables

#### POCKET_CORE_DISPATCH_IP
Dispatch node address

> Defaults to `dispatch.pokt.network`

> Example `POCKET_CORE_DISPATCH=dispatch.mydomain.com`


#### POCKET_CORE_DISPATCH_PORT
Dispatch node port (defaults to `443`)

> Defaults to `443`

> Example `POCKET_CORE_DISPATCH_PORT=80`

#### POCKET_PATH_DATADIR 
Absolute path to the datadirectory (defaults to `datadir`)

> Defaults to `datadir`

> Example `POCKET_PATH_DATADIR=pocket-core-config`


## Node configuration related variables

You can define pocket core configuration in various ways

- Fetching configuration from S3 bucket
- Passing local configuration via env variable
- Mapping `datadir` or config folder

### Fetching configuration from S3 bucket

#### POCKET_CORE_S3_CONFIG_URL `Required`
Receives a URL for S3 bucket or S3 bucket and directory path to download configurations from
If not provided, it starts using the env variables `POCKET_CORE_DEVELOPER_WHITELIST`, `POCKET_CORE_CHAINS` `POCKET_CORE_SERVICE_WHITELIST`

The path should contain `chains.json` and `developer_whitelist.json` files which will be provided from the pocket organization

In order to download the configuration properly from s3. You also need to define:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_DEFAULT_REGION


> Defaults to `[]` and starts using the env variables `POCKET_CORE_DEVELOPER_WHITELIST`, `POCKET_CORE_CHAINS` `POCKET_CORE_SERVICE_WHITELIST`

> Example with bucket `POCKET_CORE_S3_CONFIG_URL=s3://mypocketconfigbucket/`

> Example with bucket sub-directory `POCKET_CORE_S3_CONFIG_URL=s3://mypocketconfigbucket/staging`

## Passing local configuration via env variable

#### POCKET_CORE_DEVELOPER_WHITELIST `Required`
Receives a .json with the developer whitelists

> Defaults to `[]`

> Example `POCKET_CORE_DEVELOPER_WHITELIST='["DEVELOPER_OVER_9999"]'`


#### POCKET_CORE_SERVICE_WHITELIST `Required`
Receives a .json with the service whitelist

> Defaults to `[]`

> Example `POCKET_CORE_SERVICE_WHITELIST='["SERVICE999"]'`


#### POCKET_CORE_CHAINS `Required`
Receives a .json with the chains.json information

> Defaults to `[]`

> Example `POCKET_CORE_CHAINS='[{"blockchain":{"name":"AION","netid":"256","version":"0"},"port":"80","medium":"rpc","host":"myaionmainnetnode.com"},{"blockchain":{"name":"AION","netid":"32","version":"0"},"port":"80","medium":"rpc","host":"myaionmasterynode.com"},{"blockchain":{"name":"ETH","netid":"1","version":"0"},"port":"80","medium":"rpc","host":"mygethmainnetnode.com"},{"blockchain":{"name":"ETH","netid":"4","version":"0"},"port":"80","medium":"rpc","host":"mygethtestnetnode.com"}]'`


## Examples


#### Running service node with official pocket dispatch mvp using s3 config

``` 
$ docker run 
    -e POCKET_CORE_DISPATCH_IP=dispatch.pokt.network
    -e POCKET_CORE_DISPATCH_PORT=443 
    -e POCKET_CORE_SERVICE_GID=GID99  
    -e POCKET_CORE_S3_CONFIG_URL=s3://mypocketconfigbucket/
    -it poktnetwork/pocket-core:mvp-latest
```


#### Running service node with custom dispatch using s3 config

```
$ docker run 
    -e POCKET_CORE_DISPATCH_IP=myowndispatchserver.com
    -e POCKET_CORE_DISPATCH_PORT=443 
    -e POCKET_CORE_SERVICE_GID=GID99  
    -e POCKET_CORE_S3_CONFIG_URL=s3://mypocketconfigbucket/
    -it poktnetwork/pocket-core:mvp-latest
```

#### Running service node with custom dispatch and local configuration

```
$ docker run 
    -e POCKET_CORE_DISPATCH_IP=myowndispatchserver.com
    -e POCKET_CORE_DISPATCH_PORT=443 
    -e POCKET_CORE_SERVICE_GID=GID99  
    -e POCKET_CORE_DEVELOPER_WHITELIST='["DEVELOPER_OVER_9999"]'
    -e POCKET_CORE_SERVICE_WHITELIST='["SERVICE999"]'
    -e POCKET_CORE_CHAINS='[{"blockchain":{"name":"AION","netid":"256","version":"0"},"port":"80","medium":"rpc","host":"myaionmainnetnode.com"},{"blockchain":{"name":"AION","netid":"32","version":"0"},"port":"80","medium":"rpc","host":"myaionmasterynode.com"},{"blockchain":{"name":"ETH","netid":"1","version":"0"},"port":"80","medium":"rpc","host":"mygethmainnetnode.com"},{"blockchain":{"name":"ETH","netid":"4","version":"0"},"port":"80","medium":"rpc","host":"mygethtestnetnode.com"}]'
    -it poktnetwork/pocket-core:mvp-latest

```


#### Running service node with local configuration

```
$ docker run 
    -e POCKET_CORE_SERVICE_GID=GID99  
    -e POCKET_CORE_DEVELOPER_WHITELIST='["DEVELOPER_OVER_9999"]'
    -e POCKET_CORE_SERVICE_WHITELIST='["SERVICE999"]'
    -e POCKET_CORE_CHAINS='[{"blockchain":{"name":"AION","netid":"256","version":"0"},"port":"80","medium":"rpc","host":"myaionmainnetnode.com"},{"blockchain":{"name":"AION","netid":"32","version":"0"},"port":"80","medium":"rpc","host":"myaionmasterynode.com"},{"blockchain":{"name":"ETH","netid":"1","version":"0"},"port":"80","medium":"rpc","host":"mygethmainnetnode.com"},{"blockchain":{"name":"ETH","netid":"4","version":"0"},"port":"80","medium":"rpc","host":"mygethtestnetnode.com"}]'
    -it poktnetwork/pocket-core:mvp-latest

```