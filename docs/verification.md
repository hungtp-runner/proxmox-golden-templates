# Verification evidence

## Offline scope

Local verification on 2026-12-16: all 22 tests passed with Python 3.12.3 and
Ansible Core 2.21.7. Both playbooks passed syntax checks; the offline plan ran
normally and under check mode with `changed=0`.

The extracted implementation has 16 Python checks for manifests, image bytes,
clone records and CLI boundaries, plus 6 real Ansible controller-only negative
guard checks. The latter require `ansible-playbook` on PATH and explicitly skip
when it is unavailable. CI installs the optional controller first.

Reproduce from the repository root:

```bash
PATH="$PWD/.venv/bin:$PATH" .venv/bin/python -m unittest discover -s tests -v
python3 -m golden_templates plan --spec examples/template.json
.venv/bin/ansible-playbook playbooks/template-plan.yml
.venv/bin/ansible-playbook playbooks/template-plan.yml --check
.venv/bin/ansible-playbook -i tests/template-guard-inventory.ini playbooks/template-guest.yml --syntax-check
```

The Python suite reads actual temporary synthetic files to verify checksums;
clone readiness records are synthetic. Guard checks reject disabled mode,
missing opt-in, multiple targets, wrong confirmation, missing expected identity
and check-mode sealing before guest fact gathering. They do not execute prepare
or seal tasks. Offline plans never construct a lifecycle client or run `qm`.

## Live scope: pending

No Proxmox host or real guest is contacted by these checks. Ubuntu 26.04 package,
sudo, guest-agent, cloud-init and identity-reset behavior remain unverified live.
Image import, shutdown, template conversion and two-clone inspection are manual
lab steps, not demonstrated deployments. No production or performance claim is made.

Record sanitized results and the exact image build/checksum only after actually
exercising the workflow in a dedicated lab.
