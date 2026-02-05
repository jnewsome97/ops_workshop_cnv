# OpenShift Days Ops Track Workshop Workloads (CNV Multi-Cluster)

Ansible collection containing custom workload roles for the OpenShift Days: Ops Track Workshop using CNV-based infrastructure with AWS SNO edge cluster for multi-cluster scenarios.

## Installation

```bash
ansible-galaxy collection install git+https://github.com/jnewsome97/ops_workshop_cnv.git
```

## Included Roles

| Role | Description |
|------|-------------|
| `ocp4_workload_days_ops_track` | Base workshop setup with demo applications |
| `ocp4_workload_kubernetes_image_puller` | Pre-pull container images for faster startup |
| `ocp4_workload_rhacm_cloud_credentials` | Configure ACM cloud credentials for KubeVirt |
| `ocp4_workload_acm_multicluster_observability` | ACM multi-cluster observability with ODF |
| `ocp4_days_workload_compliance_operator` | Compliance Operator with expected alerts handling |
| `ocp4_workload_hcp_kubevirt` | Hosted Control Planes on KubeVirt |
| `ocp4_workload_oadp` | OpenShift API for Data Protection (Backup/DR) |
| `ocp4_days_workload_rhdh` | Red Hat Developer Hub (simplified) |
| `ocp4_days_workload_ols` | OpenShift Lightspeed AI assistant |

## Usage

These roles are designed to be used with AgnosticD v2's `openshift_workload_deployer` pattern:

```yaml
workloads:
  - jnewsome97.ops_workshop_cnv.ocp4_workload_days_ops_track
  - jnewsome97.ops_workshop_cnv.ocp4_workload_oadp
  # ... etc
```

## Related Collections

- `agnosticd.core_workloads` - Core OpenShift workloads
- `rhpds.sovereign_cloud` - SNO registration and HCP preparation
- `agnosticd.showroom` - Workshop documentation interface

## License

Apache-2.0
