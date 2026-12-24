Ansible Role: Prowlarr
======================

This role installs the [Prowlarr](https://prowlarr.com/) application on Debian 13 (Trixie).

The role can also help automate the configuration between different *arr suite apps by using a secret manager. I personally prefer OpenBao, so it is the one tested, but in theory HashiCorp Vault should also work.

After running the role, the `prowlarr` service will be available on the server. The application's web interface can be accessed at `http://{your-server-ip}:9696`.

Requirements
------------

- If `prowlarr_enable_secret_manager` is set to `true`, an active and reachable secret manager is required.
- Every application added in `prowlarr_apps_list` must have its API key stored in the secret manager.

Role Variables
--------------

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
prowlarr_install_dir: "/opt/Prowlarr"
```

Path to the folder where Prowlarr will be installed.

```yaml
prowlarr_version: "3.1.0.5799"
```

Prowlarr version to download and install.

```yaml
prowlarr_systemd_template: "prowlarr.service.j2"
```

Name of the systemd template used for Prowlarr.

```yaml
prowlarr_admin_username: "admin"
prowlarr_admin_password: "password"
```

`prowlarr_admin_username` sets the admin username, which can be in clear text. `prowlarr_admin_password` sets the admin password and should never be left in clear text. Using Ansible Vault to store sensitive information is recommended.

```yaml
prowlarr_auth_config:
  authenticationMethod: "forms"
  authenticationRequired: "enabled"
  username: "{{ prowlarr_admin_username }}"
  password: "{{ prowlarr_admin_password }}"
  passwordConfirmation: "{{ prowlarr_admin_password }}"
```

This block sets the admin username and password in Prowlarr from the previous variables. It also defines the authentication method, which is form-based by default.

>[!WARNING]
> If this variable is modified, any option you do not define will be omitted; only the defined ones will be used.

```yaml
prowlarr_enable_secret_manager: false
```

When set to `true`, the secret manager is used as the source of truth: Prowlarr uses the API key defined there instead of generating its own.

```yaml
prowlarr_secret_manager_addr: "{{ lookup('ansible.builtin.env', 'BAO_ADDR') | default('http://127.0.0.1:8200', true) }}"
prowlarr_secret_manager_token: "{{ lookup('ansible.builtin.env', 'BAO_TOKEN') }}"
```

Sets the secret manager address and the token required for read/write operations. Storing your token in clear text is not recommended; use an environment variable instead. By default, the role reads the ones used by OpenBao (`BAO_ADDR` and `BAO_TOKEN`).

```yaml
prowlarr_secret_manager_validate_certs: true
prowlarr_secret_manager_kv_mount: "secret"
prowlarr_secret_manager_secret_path: "prowlarr"
prowlarr_secret_manager_api_key_field: "api_key"
```

These variables define where secrets are read from: `prowlarr_secret_manager_kv_mount` sets the mount point, `prowlarr_secret_manager_secret_path` the path of the secret, and `prowlarr_secret_manager_api_key_field` the field containing the API key.

All secrets are expected to be under the same KV v2 mount.

```yaml
prowlarr_apps_list: []
```

List of applications to add. Each entry must follow the schema shown in the example below. It requires `prowlarr_enable_secret_manager: true`; otherwise the role does not touch the applications and they have to be configured manually in Prowlarr.

Applications in Prowlarr that are not in the list are removed. An empty list changes nothing. Prowlarr tests the connection before saving, so the application must be running and both URLs must be reachable. Otherwise the play fails.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: server
  vars_files:
    - vars/main.yml
    - /path/to/your/vault.yml
  roles:
    - prowlarr
```

Inside `vars/main.yml`:

```yaml
prowlarr_admin_username: username
prowlarr_admin_password: "{{ vault_prowlarr_admin_password }}"

prowlarr_enable_secret_manager: true

prowlarr_apps_list:
  - app: Radarr
    app_name: radarr
    secret_manager_path: radarr
    prowlarr_server: http://prowlarr.example.com:9696
    app_server: http://radarr.example.com:7878
  - app: Lidarr
    ...
```

License
-------

MIT

Author Information
------------------

This role was created in 2026 by [tonirp26](https://github.com/tonirp26)
