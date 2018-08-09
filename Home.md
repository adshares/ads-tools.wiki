# Installing

## Release version (recommended)

```
sudo add-apt-repository ppa:adshares/releases
sudo apt-get update
sudo install ads-tools
```

## Snapshot version

```
sudo add-apt-repository ppa:adshares/snapshots
sudo apt-get update
sudo install ads-tools
```

## Install from Source Code

```
sudo apt-get install python
git clone https://github.com/adshares/ads-tools.git
cd ads-tools
```

# Usage

## ADS Service

```
usage: ads-service [-h] [-w WORKING_DIR] [-g GENESIS_URL] [-f]
                   {start,stop,restart,configure,status}

Maintenance service for the ADS network.

positional arguments:
  {start,stop,restart,configure,status}

optional arguments:
  -h, --help            show this help message and exit
  -w WORKING_DIR, --working-dir WORKING_DIR
                        working directory (default "~/.adsd")
  -g GENESIS_URL, --genesis-url GENESIS_URL
                        URL to genesis file (default official genesis)
  -f, --force
```

### Examples

To join the ADS network, start the node:

```bash
sudo ads-service start
sudo ads-service status
```

## ADS Monitor

```
ads-monitor [options] <command>

Commands
  status                   checks if the node is alive
  tps                      transactions per second
  txs                      the number of awaiting transactions
  peers                    the number of active peers
  conns                    the number of currently open connections

Options
  -w, --working-dir <DIR>  working directory
  -e, --stderr-path <FILE> path to STDERR
  -v, --verbose            verbose mode
  -c, --continuous         continuous monitoring
  -h, --help               display this help and exit
```

### Examples

Continuous checking transactions in block with more info:

```
ads-monitor -vc txs
```