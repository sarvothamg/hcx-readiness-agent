# HCX-style Migration Readiness Agent

Standalone offline evidence and capacity preflight. Fictional inputs only; no HCX or vCenter connectivity. See [lab guide](migration_lab/HCX_READINESS.md).

```bash
python -m unittest discover -s tests -v
python -m migration_lab.hcx_preflight examples/fictional_hcx_evidence.json
```

Example intentionally exits 1 because some evidence is blocked or missing. Source: [VMware lab](https://github.com/sarvothamg/vmware-automation).
