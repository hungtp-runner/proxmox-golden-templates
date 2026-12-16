# Security boundaries

Use a disposable builder in a dedicated lab with trusted SSH host keys and
out-of-band console access. Never commit private keys, API tokens, passwords,
company inventory, image files, credentials or live guest evidence containing
sensitive data. Local lab configuration belongs under ignored `local/`.

The Python CLI checks local inputs only: no API client, process execution or
network connection is needed. Image SHA256 comparison does not authenticate a
publisher; verify the publisher's signed checksum manifest independently.
Recheck the exact node-staged bytes before importing them.

The optional Ansible guest playbook requires root-capable SSH/sudo access. It
guards exact confirmation and single-target selection on the controller, then
checks guest machine ID, Ubuntu version and virtualization before writes. These
are operator guardrails, not authorization or Proxmox VM identity attestation.
Do not bypass guards using task-start/tag tricks or untrusted extra variables.

Seal removes selected identity/access state and cloud-init logs; it is destructive
and not atomic. Failures can require console recovery. No automatic rollback,
reboot, shutdown, force-stop, template conversion or VM deletion occurs here.
Never apply this playbook to an application server or deployed clone.

The workflow is not a complete secret scrubber or security compliance baseline.
Review all baked-in accounts, keys, credentials, logs and network configuration.
Check real clone identity and effective SSH policy before promoting a template.
Passing supplied JSON evidence does not establish real guest readiness.
