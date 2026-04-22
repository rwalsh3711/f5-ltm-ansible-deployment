GTM WideIP Deployment
=========

This role creates GTM WideIP deployments. Will clean up all created resources upon error. Any errors are exported as an artifact using the variable ***ERROR_MSG***.

Requirements
------------

N/A

Role Variables
--------------

The following variables need to be passed to this role
| Variable | Example | Description |
| :------- | :------ | :---------- |
| gtm_provider | _[Review Module Documentation](https://docs.ansible.com/ansible/latest/collections/f5networks/f5_modules/bigip_gtm_wide_ip_module.html)_ | Hostname and credentials block for GTM (check_defaults) |
| FQDN | nis-testing.example.com | The FQDN or Common Name extracted from the certificate |
| ENV | it, dev, uat, prod | The environment that this deployment is using |
| {SITE_A/SITE_B}_SERVER_NAME | LTM01-02 | The data center server name to create the pools under  |
| {SITE_A/SITE_B}_LTM_VIP | 10.0.0.21 | The virtual IP associated with the LTM Virtual Servers that will be used for creating the GTM Virtual Servers |
| TENANT_ID | 9999 | The TENANT ID of the application. This is injected into the resource descriptions |
| IRULES | _my_custom_irule_ | Optional. Name of an F5 iRule to attach to the GTM WideIP record. Omit for no iRule. |
| EMAIL | user.name@example.com | Optional email to send notification to when complete |

Example Playbook
----------------

    - hosts: servers

      roles:
        - role: download-ssl-cert
          FQDN: webtest.example.com
          EMAIL: user@example.com
          SITE_A_LTM_VIP: 10.0.0.22
          SITE_A_SERVER_NAME: LTM01-02
          SITE_B_LTM_VIP: 10.0.10.30
          SITE_B_SERVER_NAME: LTM03-04
          TENANT_ID: 9999
          ENV: prod

Outputs
-------

N/A

License
-------

BSD
