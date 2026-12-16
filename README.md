# Proxmox Golden Templates

An independent Ubuntu 26.04 template-preparation portfolio for a dedicated Proxmox
lab. Use it without installing or running a VM lifecycle tool. Python checks
manifests, local image bytes and supplied clone evidence; Ansible prepares and
explicitly seals an already bootable disposable builder guest.

**This is not an end-to-end image builder.** Download/import, builder creation,
graceful shutdown and Proxmox template conversion remain manual lab steps.
Guest preparation/sealing and real clone behavior have not been verified live.
Company code, credentials, inventory and history are not included.

## Flow

```mermaid
flowchart LR
  Image[Official image + trusted checksum] --> Verify[Offline image check]
  Verify --> Builder[Manual import + isolated builder boot]
  Builder --> Prepare[Guarded Ansible prepare]
  Prepare --> Review[Review access and secrets]
  Review --> Seal[Separately confirmed seal]
  Seal --> Convert[Manual shutdown + stopped-state check + conversion]
  Convert --> Clones[Boot and inspect two disposable clones]
  Clones --> Evidence[Check supplied identity/readiness evidence]
```

## Offline quick start

Python 3.10+ runs the dependency-free checks from this repository root:

```bash
python3 -m golden_templates plan --spec examples/template.json
python3 -m unittest discover -s tests -v
```

The example checksum is for `synthetic-cloud-image\n`, **not an Ubuntu image**.
Plain planning reports `image_bytes_verified=false`. To verify real bytes, copy
the manifest into ignored `local/`, pin a trusted build checksum, then run:

```bash
python3 -m golden_templates verify-image --spec local/template.json --image /path/to/cloud-image.img
python3 -m golden_templates verify-clones --evidence local/clone-evidence.json
```

The evidence command checks your supplied records only; it does not contact or
attest guests. See the [workflow](docs/workflow.md) for the evidence schema.

## Optional Ansible controller

Use Python 3.12+ for the pinned Ansible Core 2.21.7 controller:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-ansible.txt
.venv/bin/ansible-playbook playbooks/template-plan.yml
.venv/bin/ansible-playbook playbooks/template-plan.yml --check
.venv/bin/ansible-playbook -i tests/template-guard-inventory.ini playbooks/template-guest.yml --syntax-check
PATH="$PWD/.venv/bin:$PATH" .venv/bin/python -m unittest discover -s tests -v
```

`template-plan.yml` is offline with `changed=0`. `template-guest.yml` is disabled
by default and requires one selected builder, explicit opt-in, the expected guest
machine ID, and exact `PREPARE-host` or `SEAL-host` confirmation. It rejects check
mode before connecting. Sealing is destructive, separate and not atomic.
Read the [full workflow](docs/workflow.md) before any guest operation.

## Use the result independently

After manual conversion and real lab checks, use the resulting template with
Proxmox UI, `qm`, or any provisioning tool. No other portfolio repo is required.

For [proxmox-vm-lifecycle](https://github.com/hungtp-runner/proxmox-vm-lifecycle),
set `template_vmid` and `cloud_user` in a create request. Node, storage, cloud-init
drive, `scsi0`, network and SSH access must also satisfy that tool's prerequisites.
There is no cross-repository Python import, submodule or install dependency.

See [verification evidence](docs/verification.md) and [security boundaries](SECURITY.md).

## Author

Tran Phu Hung · [hungtp-runner](https://github.com/hungtp-runner)
