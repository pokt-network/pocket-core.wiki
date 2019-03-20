### Environment variables configuration

#### POCKET_CORE_DISPATCH_IP
Dispatch node address (defaults to `dispatch.pokt.network`)

#### POCKET_CORE_DISPATCH_PORT
Dispatch node port (defaults to `443`)

#### POCKET_PATH_DATADIR
Absolute path to the datadirectory (defaults to `datadir`)

#### POCKET_CORE_S3_CONFIG_URL
S3 bucket or S3 bucket and directory path to download configurations from

The path should contain `chains.json` and `developer_whitelist.json` files which will be provided from the pocket organization

Defaults to `datadir/chains.json` and `datadir/developer_whitelist.json` Which values are `[]` (empty)


### Examples

`$ docker run -e POCKET_CORE_DISPATCH_PORT=443 -e POCKET_CORE_SERVICE_GID=xxxxx  -it pokt`