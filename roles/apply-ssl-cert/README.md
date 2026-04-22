Role Name
=========

This role will upload the cert and key file to F5(s). Any errors are exported as an artifact using the variable ***ERROR_MSG***.

Requirements
------------

Use in conjunction with the ***download-ssl-cert*** role

Role Variables
--------------

The following variables are required:
| Variable | Example | Description |
| :------- | :------ | :---------- |
| f5_provider | _[Review Module Documentation](https://docs.ansible.com/ansible/latest/collections/f5networks/f5_modules/bigip_ssl_certificate_module.html)_ | Hostname and credentials block for LTM (check defaults) |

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
    - role: apply-ssl-cert
```

Outputs
-------

N/A

License
-------

BSD
