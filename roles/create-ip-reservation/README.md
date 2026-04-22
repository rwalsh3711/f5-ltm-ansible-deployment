Role Name
=========

This role creates an IP reservation in InfoBlox and sets the resulting IP reservation to the variable ***VIP***. It will grab the first available IP address in the CIDR range after X.X.X.19 (IP addresses 1 - 20 are reserved). Any errors are exported as an artifact using the variable ***ERROR_MSG***.

Requirements
------------

This role requires the ***infoblox-client*** module

Role Variables
--------------

The following variables are required:
| Variable | Example | Description |
| :------- | :------ | :---------- |
| FQDN | hostname.example.com | An FQDN that will be used for naming the reservation |
| CIDR | 10.0.0.0/25 | The CIDR range to reserver the IP address in |
| infoblox_provider | _[Review Module Documentation](https://docs.ansible.com/ansible/latest/collections/community/general/nios_host_record_module.html)_ | Hostname and credentials block for InfoBlox |

Example Playbook
----------------

    - hosts: servers
      vars:
        infoblox_provider:
          host: '{{ lookup("env", "INFOBLOX_HOST") }}'
          username: '{{ lookup("env", "INFOBLOX_USERNAME") }}'
          password: '{{ lookup("env", "INFOBLOX_PASSWORD") }}'
      roles:
        - role: ip_reservation
          CIDR: 10.0.0.0/25
          FQDN_IB: myhost1.example.com

Outputs
-------
The following ouput variables are created:
| Variable | Example | Description |
| :------- | :------ | :---------- |
| VIP | 10.0.0.21 | The IP address associated with the reservation |


License
-------

BSD
