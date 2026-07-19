# molecule_docker

An Ansible role for managing Docker containers with Molecule integration for testing and validation.

## Description

This role provides a framework for creating and destroying Docker containers as part of a Molecule testing workflow. It uses the `community.docker.docker_container` module to manage container lifecycle and integrates with Molecule's inventory system to enable testing against running containers.

## Requirements

- Ansible 2.2 or higher
- Docker daemon running and accessible
- `community.docker` collection installed (`ansible-galaxy collection install community.docker`)
- Python Docker SDK (`pip install docker`)

## Role Variables

This role uses variables defined in the Molecule configuration (`molecule.yml`) via the `platforms` section. Key variables include:

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `molecule_yml.platforms` | List of containers to manage | Yes | - |
| `item.name` | Container name | Yes | - |
| `item.image` | Docker image to use | Yes | - |
| `item.command` | Command to run in container | No | - |
| `item.environment` | Environment variables | No | - |
| `item.ports` | Port mappings | No | - |

### Example Platform Configuration

```yaml
platforms:
  - name: ubuntu24
    image: ubuntu:24.04
    command: sleep infinity
    environment:
      TEST_KEY: "test-value"
    ports:
      - "8080:80"
```

## Dependencies

This role has no external dependencies beyond the `community.docker` collection.

## Molecule Integration

This role is designed to work with Molecule for testing Ansible playbooks. The following Molecule scenarios are included:

- **default**: Basic container creation and verification
- **ubuntu24**: Ubuntu 24.04 container with custom environment

### Molecule Commands

```bash
# Create containers
molecule create

# Run the role (converge)
molecule converge

# Verify the state
molecule verify

# Destroy containers
molecule destroy

# Full test sequence
molecule test
```

## Example Playbook

```yaml
---
- name: Converge
  hosts: localhost
  connection: local
  gather_facts: true
  tasks:
    - name: Apply role under test
      ansible.builtin.include_role:
        name: molecule_docker
        tasks_from: create.yml

- name: Install Python
  hosts: all
  gather_facts: false
  become: false
  tasks:
    - name: Use raw to install Python
      ansible.builtin.raw: |
        apt-get update && apt-get install -y python3
```

## Tasks

### create.yml
- Creates Docker containers from the `molecule_yml.platforms` list
- Registers container state and outputs
- Adds containers to Molecule inventory for testing
- Handles container failures by logging errors

### destroy.yml
- Stops and removes containers
- Removes dynamic inventory file
- Cleans up Molecule inventory

## License

MIT-0

## Author Information

- **Author**: Benjamin Goetz
- **Company**: Fraunhofer IPA
- **Namespace**: eclipse_slm
