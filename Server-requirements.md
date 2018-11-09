## Hardware

We recommend the following requirements for your hardware, regardless of whether you are running with a physical machine or a virtual machine

- 2 CPU cores
- 4GB of RAM (This will vary greatly based on your database size and how much email that you are processing)
- 20GB of SAS storage or SSD storage

## Software

- Debian 9 `Stretch` or CentOS 7
- Python 3.5 or newer
- Python `virtualenv`
- PostgreSQL 10.x or newer
- Postfix 3.10+ with `pgsql` driver
- Nginx 1.10+ or Apache 2.4+ with `HTTP/2` support
- `sudo` installed and configured on your system
- EPEL repository for CentOS
- Stretch Backports for Debian

## Optional requirements

- NodeJS, if you want to compile the assets from the sourcecode
- DataDumper library for `perl` for debugging (libdata-dumper-simple-perl)