ISO Command Line Interface:

To enter configuration mode:

First enter enable mode.

*Router>* `enable` or `en`

Then to enter configuration mode.

*Router#* `configure terminal` or `conf t`

-------------------------------------------

Useful commands:

Run inside config mode:

- `int G0/[interface number]` - Enters configuration for interface
  - `ip address 0.0.0.0 255.255.255.255` - Sets initial IP address
  - `no shut` - Opens the connection

- `router rip` - Routing Information Protocol
  - `version 2` - Set the version
  - `network 0.0.0.0` - Giving it the IP addresses (repeatable)
  - `exit`

- `ip dhcp pool [name]` 
  - `network [ip address.0] [subnet mask]`
  - `default-router [ip address.1]`

Run outside config mode:

`show run` - displays a list of information about the device including already set IP addresses


