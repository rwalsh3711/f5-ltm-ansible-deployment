Role Name
=========

This role will download a certificate from Venafi, extract variables and upload the cert and key file to F5(s). Any errors are exported as an artifact using the variable ***ERROR_MSG***.

Requirements
------------

N/A

Role Variables
--------------

The following variables are required:
| Variable | Example | Description |
| :------- | :------ | :---------- |
| CERT_NAME | webhost1.example.com | The reference name for the certificate in Venafi (only needed when ***CERT_LOCATION*** is Venafi) |
| VENAFI_USERNAME | _user_ | Username for certificate management |
| VENAFI_PASSWORD | _password_ | Password for certificate management |
| VENAFI_CLIENT_ID | _clientid_ | The client ID for your Venafi account |
| VENAFI_HOST | .example.com | Hostname of the Venafi instance |

Example Playbook
----------------
```yaml
---
- name: Fetch SSL certificate
  hosts: localhost
  connection: local
  gather_facts: false

  vars:
    VENAFI_HOST: venafi.example.com
    VENAFI_USERNAME: '{{ lookup("env", "VENAFI_USERNAME") }}'
    VENAFI_PASSWORD: '{{ lookup("env", "VENAFI_PASSWORD") }}'
    VENAFI_CLIENT_ID: '{{ lookup("env", "VENAFI_CLIENT_ID") }}'
    CERT_NAME: 'webhost1.example.com'

  roles:
    - role: download-ssl-cert
```
          

Outputs
-------

The following ouput variables are created:
| Variable | Example | Description |
| :------- | :------ | :---------- |
| FQDN | webhost.example.com | The FQDN or Common Name extracted from the certificate |
| CERT_EXP | 20221014192055Z | The expiration date (_not\_after_ output) of the certificate |
| ALIASES | webhost1.example.com | A list of subject alternative names associated with the certificate |
| ALIASES_STRIPPED | webhost1 | A list of subject alternative names associated with the certificate with the domain removed; commonly used for IP reservations in InfoBlox |

License
-------

BSD