# Auto Increase / Decrease Tomcat 10

Ansible-based automation to create, configure, start, and optionally remove multiple Tomcat 10 instances on a single host.

This project uses:

- **shared `CATALINA_HOME`** for the Tomcat installation
- **per-instance `CATALINA_BASE`** directories under `/opt/tomcat`
- generated per-instance `server.xml`
- per-instance `setenv.sh`
- optional cleanup of extra instances when scaling down

## How it works

The playbook:

1. reads the base Tomcat configuration from `vars/main.yml`
2. discovers existing instance directories under `catalina_base_root`
3. computes which instances are:
   - already present
   - missing
   - extra
4. creates **only missing instances**
5. leaves existing instances **untouched**
6. optionally destroys extra instances if `destroy_enabled=true`

### Current behavior

- If `app1` already exists and you request `instance_count=5`, it creates:
  - `app2`
  - `app3`
  - `app4`
  - `app5`

It does **not** restart or redeploy `app1`.

- If you reduce the requested instance count and set `destroy_enabled=true`, extra instances are stopped and removed.

---

## Directory layout

Example for `app1`:

```text
/opt/products/tomcat/tomcat10        # shared Tomcat installation (CATALINA_HOME)
/opt/tomcat/app1                     # instance base (CATALINA_BASE)
├── bin
│   └── setenv.sh
├── conf
│   └── server.xml
├── logs
├── temp
├── webapps
└── work
```

## Important design choice

This project **does not copy** `startup.sh` or `shutdown.sh` into each instance.

Instead:

- `startup.sh` / `shutdown.sh` / `catalina.sh` are used from:
  - `{{ catalina_home }}/bin`
- instance-specific configuration is stored under:
  - `{{ catalina_base }}`

This is the correct Tomcat multi-instance model.

---

## Prerequisites

- Linux host
- Ansible installed
- Tomcat 10 installed under a shared `CATALINA_HOME`
- Java installed
- sudo access for deployment tasks
- a runtime service account such as `tomcat`

### Example paths

- `CATALINA_HOME`: `/opt/products/tomcat/tomcat10`
- `JAVA_HOME`: `/opt/products/jdk/jdk25`
- `CATALINA_BASE` root: `/opt/tomcat`

---

## Inventory

Example `hosts` file:

```ini
[Tomcat]
localhost ansible_connection=local
```

---


## Architecture

![Tomcat autoscaler architecture](docs/images/tomcat-autoscaler-architecture.svg)

## Example watcher output

![Tomcat autoscaler terminal output](docs/images/tomcat-autoscaler-output.png)


## Main configuration

File: `vars/main.yml`

Example:

```yaml
---
tomcat_defaults:
  catalina_base_root: "/opt/tomcat"
  catalina_base: "/opt/tomcat/app1"
  catalina_home: "/opt/products/tomcat/tomcat10"
  java_home: "/opt/products/jdk/jdk25"

  instance_count: 1
  instance_start_index: 1
  instance_name_prefix: "app"
  port_stride: 100
  destroy_enabled: false

  health_url: "http://127.0.0.1:8080/"
  catalina_opts: "-Xms2g -Xmx2g -XX:+UseG1GC -Djava.security.egd=file:/dev/./urandom"
  file_encoding: "UTF-8"

  server:
    shutdown_port: 8005
    shutdown_command: "SHUTDOWN"

  service:
    name: "Catalina"

  connectors:
    - port: 8080
      protocol: "HTTP/1.1"
      connectionTimeout: 20000
      redirectPort: 10003

  engine:
    name: "Catalina"
    defaultHost: "localhost"

  hosts:
    - name: "localhost"
      appBase: "webapps"
      unpackWARs: true
      autoDeploy: false

staging_root: "/opt/temp/config_build/tomcat"
validates_base: "/opt/temp/tomcat_base_validate"
```

### Important keys

- `instance_count`: total number of instances desired
- `instance_start_index`: starting number, usually `1`
- `instance_name_prefix`: instance name prefix, usually `app`
- `port_stride`: port gap between instances
- `destroy_enabled`: whether extra instances may be removed
- `catalina_base_root`: root folder containing all instance bases

---

## Deployment

### Create one instance

```bash
ansible-playbook -i hosts Deploy.yml
```

### Create up to 5 instances

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":5}}'
```

If `app1` already exists, the playbook creates only the missing instances.

### Keep only 2 instances and destroy the rest

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":2,"destroy_enabled":true}}'
```

### Remove all managed instances

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":0,"destroy_enabled":true}}'
```

---

## Port allocation

Each instance gets ports derived from the base values in `vars/main.yml`.

With:

- base HTTP port = `8080`
- base redirect port = `10003`
- base shutdown port = `8005`
- `port_stride = 100`

Instances will be assigned like:

| Instance | HTTP | Redirect | Shutdown |
|---|---:|---:|---:|
| app1 | 8080 | 10003 | 8005 |
| app2 | 8180 | 10103 | 8105 |
| app3 | 8280 | 10203 | 8205 |
| app4 | 8380 | 10303 | 8305 |
| app5 | 8480 | 10403 | 8405 |

---

## Ownership and permissions

Tomcat should **not** run as `root`.

Recommended model:

- deployment tasks may use `become: true`
- Tomcat runtime should run as a dedicated user such as `tomcat`

Make sure instance directories are owned by the Tomcat runtime user:

```bash
sudo chown -R tomcat:tomcat /opt/tomcat/app*
sudo chmod -R u+rwX /opt/tomcat/app*
```

If you see errors like:

```text
Permission denied: /opt/tomcat/app1/logs/catalina.out
```

then directory ownership is incorrect.

---

## Start and stop behavior

The project uses the shared Tomcat scripts from `CATALINA_HOME/bin`:

- start:
  - `{{ catalina_home }}/bin/catalina.sh start`
- stop:
  - `{{ catalina_home }}/bin/catalina.sh stop`

with environment variables:

- `CATALINA_HOME`
- `CATALINA_BASE`
- `JAVA_HOME`

This avoids duplicating Tomcat vendor scripts into each instance.

---

## Destroy behavior

When scaling down with `destroy_enabled=true`, the destroy flow should:

1. stop the Tomcat instance
2. wait briefly
3. kill the process if still running
4. remove the instance directory
5. remove the staging directory

Deleting files alone does **not** stop a running Java process.

---

## Autoscaler

A metrics-based autoscaler script can be used with this project.

Example script:
- `tomcat_autoscaler.py`

It can:

- inspect current instance count
- sample CPU and memory
- probe Tomcat endpoints
- decide a new target instance count
- call:

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":N}}'
```

for scale up, or:

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":N,"destroy_enabled":true}}'
```

for scale down.

### Recommended approach

Use:

- **metrics/rules** for automatic scaling
- **LLM or voice tools** only for advisory or manual control

Do **not** let a voice assistant or LLM directly make unsupervised production scaling decisions.

---

## Project structure

```text
.
├── Deploy.yml
├── hosts
├── vars/
│   └── main.yml
├── tasks/
│   ├── deploy_instance.yml
│   └── destroy_instance.yml
├── docs/
│   └── images/
│       ├── tomcat-autoscaler-architecture.svg
│       └── tomcat-autoscaler-output.png
└── roles/
    ├── create_setenv_script/
    ├── validate_setenv_script/
    ├── create_server_xml/
    ├── copy_config_files/
    ├── startup/
    └── shutdown/
```

---

## Troubleshooting

### 1. `sudo: a password is required`

Run Ansible with privilege escalation prompt:

```bash
ansible-playbook -K -i hosts Deploy.yml
```

Or configure sudoers appropriately.

### 2. `Permission denied (publickey)` while pushing repo

That is a Git SSH issue, not an Ansible issue. Use a proper personal SSH key rather than a deploy key for normal development pushes.

### 3. `Destination directory ... does not exist`

Make sure instance subdirectories are created before copying files:

- `bin`
- `conf`
- `logs`
- `temp`
- `webapps`
- `work`

### 4. Tomcat starts as root

Update startup and shutdown roles to use a dedicated runtime user with `become_user`.

### 5. Process still running after destroy

Stopping Tomcat and deleting files are different actions. A running JVM must be explicitly stopped or killed before cleanup.

### 6. Existing instances should not be restarted

This is supported. The current `Deploy.yml` creates **only missing instances** and leaves existing ones untouched.

---

## Typical workflow

### Initial deployment

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":1}}'
```

### Scale up later

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":5}}'
```

### Scale down later

```bash
ansible-playbook -i hosts Deploy.yml -e '{"tomcat":{"instance_count":2,"destroy_enabled":true}}'
```

---

## AI-advised mode: choosing the model provider

`tomcat_autoscaler.py --use-llm` asks a language model for one recommendation
per cycle (`llm_policy.py`) and then applies the guardrails (minimum and
maximum instances, one step at a time, cooldown, no scale-down while an
instance is unhealthy). Two providers are supported. The prompt, the decision
schema and the guardrails are identical for both.

| Provider | Install | Environment |
|---|---|---|
| OpenAI (default) | `pip install openai pydantic` | `OPENAI_API_KEY`, optional `OPENAI_MODEL` (default `gpt-5.4`) |
| Anthropic Claude | `pip install anthropic pydantic` | `LLM_PROVIDER=anthropic`, `ANTHROPIC_API_KEY`, optional `ANTHROPIC_MODEL` (default `claude-sonnet-5-6`) |

```bash
export LLM_PROVIDER=anthropic
export ANTHROPIC_API_KEY=...
python3 tomcat_autoscaler.py --use-llm --dry-run --once
```

## Notes

- Existing instances are discovered from the filesystem under `catalina_base_root`
- The playbook is optimized for a single host with multiple Tomcat bases
- The playbook currently focuses on local filesystem-managed instances, not containers or Kubernetes

---

## License

This project is licensed under the Apache License 2.0. See the `LICENSE` file for details.

## Install

Clone the repository and run it from the project folder:

```bash
git clone https://github.com/pramodmuppala/Tomcat10-Autoscaler-OpenAI.git
cd Tomcat10-Autoscaler-OpenAI
ansible-playbook -i hosts Deploy.yml -e '{"tomcat": {"instance_count": 3}}'
```

To use the roles from your own playbooks, install them as an Ansible
collection straight from GitHub:

```bash
ansible-galaxy collection install git+https://github.com/pramodmuppala/Tomcat10-Autoscaler-OpenAI.git
```

The roles are then available as `pramodmuppala.tomcat10_autoscaler.<role_name>`.

## Using this project?

If you run this in your own environment, please add yourself to
[ADOPTERS.md](ADOPTERS.md) with a pull request. Questions and reports of
how it went are welcome in [Discussions](https://github.com/pramodmuppala/Tomcat10-Autoscaler-OpenAI/discussions)
or as an [issue](https://github.com/pramodmuppala/Tomcat10-Autoscaler-OpenAI/issues).
