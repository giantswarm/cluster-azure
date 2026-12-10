# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [10.7.1] - 2026-12-10

### Changed

- Chart: Pull the `cluster` dependency from `oci://gsoci.azurecr.io/charts/giantswarm` instead of the HTTP `cluster-catalog`.
- Reference control plane data disks by `/dev/disk/azure/data/by-lun/<lun>` instead of `/dev/disk/azure/scsi1/lun<lun>`, so that control plane nodes also find their etcd, containerd, and kubelet disks on VM sizes with an NVMe disk controller, such as the v6 sizes.

### Fixed

- Retry failed upgrades of the Azure `HelmRelease` objects indefinitely, consistent with other `cluster*` charts, so that one failed upgrade no longer leaves them stalled.

### Removed

- Remove the unused `internal.teleport.version` value. No template read it.

## [10.7.0] - 2026-11-17

### Changed

- Migrate to new location of deprecated `subnetName` field in `AzureMachineTemplate` by nesting it under `networkInterfaces`, and drop the always-true conditionals around it. Since the field is part of the hashed `AzureMachineTemplate` spec, the resource is renamed and control plane and worker nodes are rolled.
- Chart: Update `cluster` to v9.6.0.

## [10.6.0] - 2026-11-04

### Changed

- Chart: Update `cluster` to v9.5.0.

## [10.5.0] - 2026-10-26

### Changed

- Chart: Update `cluster` to v9.4.0.

## [10.4.0] - 2026-10-25

### Changed

- Chart: Update `cluster` to v9.3.0.

## [10.3.0] - 2026-10-19

### Changed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Chart: Update `cluster` to v9.2.0.

## [10.2.0] - 2026-10-14

### Changed

- Bump `OCIRepository` resources from the `source.toolkit.fluxcd.io/v1beta2` API to `source.toolkit.fluxcd.io/v1`.
- Refactored internal chart structure.
- Chart: Update `cluster` to v9.1.0.

### Removed

- Templates: Remove unused worker node helpers and the files only they referenced.

## [10.1.0] - 2026-10-05

### Added

- Promote Bring-Your-Own-Network to a dedicated network mode by setting `global.connectivity.network.mode` to `byo`.

### Changed

- Fix templating of user-specific private endpoints.
- Fix capitalization of `natIPConfigurations` key in `AzureCluster` template.
- Chart: Update `cluster` to v9.0.2.

## [10.0.0] - 2026-09-29

### Changed

- Chart: Update `cluster` to v9.0.0.

## [9.4.1] - 2026-10-05

### Changed

- Chart: Update `cluster` to v8.4.2.

## [9.4.0] - 2026-09-29

### Changed

- Chart: Update `cluster` to v8.4.0.

## [9.3.2] - 2026-09-25

### Changed

- Chart: Update `cluster` to v8.3.2.

## [9.3.1] - 2026-09-23

### Changed

- Chart: Update `cluster` to v8.3.1.

## [9.3.0] - 2026-09-15

### Changed

- Chart: Update `cluster` to v8.3.0.

## [9.2.0] - 2026-09-10

### Changed

- Chart: Update `cluster` to v8.2.0.

## [9.1.0] - 2026-09-08

### Added

- Add initial Bring-Your-Own-Network support.
- Add option to be able to disable the Private Link on private clusters (`.global.connectivity.network.enablePrivateLinkWithPrivateMode`). Useful for BYON scenarios.

### Changed

- Chart: Update `cluster` to v8.1.0.

## [9.0.0] - 2026-08-22

### Added

- Add `global.providerSpecific.failureDomains` to restrict the availability zones of the region the control plane nodes are allowed to run in.
- CI: Run the full set of E2E test suites automatically on release PRs, via `.github/release-pr-body.md`. Towards https://github.com/giantswarm/roadmap/issues/4334

### Changed

- Chart: Migrate Apps to HelmReleases.

## [8.0.0] - 2026-08-04

### Changed

- Chart: Update `cluster` to v7.0.0.

## [7.0.0] - 2026-07-22

### Fixed

- Bump `HelmRelease` resources from the removed `helm.toolkit.fluxcd.io/v2beta1` API to `helm.toolkit.fluxcd.io/v2` so cluster apps render on management clusters running current Flux.

### Removed

- coredns: Drop the provider-specific values override now covered by the shared `cluster` chart defaults.

## [6.8.1] - 2026-07-16

### Changed

- cert-manager: Fix version assignment.

## [6.8.0] - 2026-07-15

### Changed

- Set default for nodepool's `encryptionAtHost` parameter to `false`.
- Chart: Update `cluster` to v6.8.0.

## [6.7.0] - 2026-06-18

### Changed

- Enable cert-manager DNS challenges by default.
- Make: Fix application variable.
- Chart: Update `cluster` to v6.7.0.

### Removed

- Templates: Remove dead container registry cache schema.

## [6.6.0] - 2026-06-02

### Changed

- Chart: Update `cluster` to v6.6.0.

## [6.5.0] - 2026-05-20

### Changed

- Chart: Update `cluster` to v6.5.0.

## [6.4.0] - 2026-04-16

### Changed

- Move `network.giantswarm.io/wildcard-cname-target` annotation from `AzureCluster` CR to `Cluster` CR.
- Chart: Update `cluster` to v6.4.0.

### Removed

- Chart: Remove unused `cluster-shared` library chart dependency.

## [6.3.0] - 2026-04-09

### Changed

- Chart: Update `cluster` to v6.3.0.

## [6.2.0] - 2026-04-01

### Added

- Node pools: Add `minSize` and `maxSize` fields to enable per-node-pool autoscaling configuration.
- Autoscaling: Deploy cluster-autoscaler to the management cluster org-namespace using in-cluster credentials to scale MachineDeployments.
- Add support for `network.giantswarm.io/wildcard-cname-target` annotation on `AzureCluster` via `global.connectivity.dns.wildcardCnameTarget`.

### Changed

- Add proxy values to azuredisk-csi-driver and azurefile-csi-driver HelmRelease default values.
- Add `_clusterautoscaler_app_config.yaml` to provide Azure `subscriptionID` to cluster-autoscaler.
- Migrate `external-dns-private` from App CR to HelmRelease, removing cluster-values ConfigMap reference.
- Add proxy env vars and ciliumNetworkPolicy to external-dns-private default values.

## [6.1.0] - 2026-03-18

### Changed

- Chart: Update `cluster` to v6.1.0.

## [6.0.0] - 2026-03-09

### Changed

- Chart: Update `cluster` to v6.0.0.

## [5.4.1] - 2026-03-05

### Changed

- Chart: Update `cluster` to v5.3.1.

## [5.4.0] - 2026-02-27

### Changed

- Chart: Update `cluster` to v5.3.0.
- Apps: Enable `rbac-bootstrap` as a default HelmRelease app.

## [5.3.0] - 2026-02-22

### Changed

- Values: Update default instance size to `D4as_v5`.

## [5.2.1] - 2026-02-18

### Changed

- Values: Use container registries from `cluster` chart.

## [5.2.0] - 2026-02-06

### Changed

- Allow CertManager to use DNS challenges on non-private clusters.

## [5.1.2] - 2026-01-21

### Changed

- Chart: Update `cluster` to v5.1.2.

## [5.1.1] - 2025-12-17

### Changed

- Chart: Update `cluster` to v5.1.1.

## [5.1.0] - 2025-12-10

### Changed

- Chart: Update `cluster` to v5.1.0.

## [5.0.0] - 2025-12-09

### Added

- Add the `priority-classes` default app, enabled by default. This app provides standardised `PriorityClass` resources like `giantswarm-critical` and `giantswarm-high`, which should replace the previous inconsistent per-app priority classes.
- Add `"helm.sh/resource-policy": keep` annotation to `AzureCluster` CR so that it doesn't get removed by Helm when uninstalling this chart. The CAPI controllers will take care of removing it, following the expected deletion order.

### Changed

- Chart: Update `cluster` to v5.0.0.

## [4.4.0] - 2025-10-29

### Changed

- Make `global.baseDomain` and `global.managementCluster` required values. These values will be passed to the chart when deploying it from the `cluster-app-installation-values` ConfigMap in the default namespace.
- Extract required values to its own central file to avoid repeating the `required` keyword and error messages. This is normally done automatically by a Kyverno policy.
- Chart: Update `cluster` to v4.4.0.

## [4.3.0] - 2025-10-24

### Changed

- Install External DNS CRDs and watch default sources.
- Chart: Update `cluster` to v4.3.0.

## [4.2.0] - 2025-10-15

### Changed

- Chart: Update `cluster` to v4.2.0.

## [4.1.0] - 2025-10-14

### Changed

- Chart: Update `cluster` to v4.1.0.

## [4.0.2] - 2025-10-10

### Changed

- Chart: Update `cluster` to v4.0.3.

## [4.0.1] - 2025-10-08

### Changed

- Chart: Update `cluster` to v4.0.2.

## [4.0.0] - 2025-09-24

### Changed

- Chart: Update `cluster` to v4.0.1.

## [3.0.0] - 2025-09-12

### Changed

- Chart: Update `cluster` to v3.0.1.
  - **BREAKING CHANGE:** Cgroups v1 is not supported anymore. The `.internal.advancedConfiguration.cgroupsv1` and `.global.nodePools.().cgroupsv1` flags have been removed.
  - Chart: Simplify containerd configuration by using a single config file for both control-plane and worker nodes.

## [2.4.1] - 2025-09-02

### Changed

- Chart: Update `cluster` to v2.6.2.
- Remove custom cilium configuration overrides

## [2.3.1] - 2025-09-02

### Changed

- Chart: Update `cluster` to v2.5.2.
- Chart: Update Cilium configuration.

## [2.3.0] - 2025-07-31

### Changed

- Chart: Update `cluster` to v2.5.0.

## [2.2.0] - 2025-06-03

### Changed

- Chart: Update `cluster` to v2.4.0.

## [2.1.1] - 2025-05-21

### Changed

- Chart: Update `cluster` to v2.2.1.

## [2.1.0] - 2025-03-19

### Changed

- Chart: Update `cluster` to v2.2.0.

## [2.0.0] - 2025-03-19

### Changed

- Chart: Update `cluster` to v2.1.1.

## [1.6.0] - 2025-01-27

### Changed

- Chart: Reduce default etcd volume size to 50 GB.

## [1.5.0] - 2024-12-11

### Changed

- Chart: Update `cluster` to [v1.7.0](https://github.com/giantswarm/cluster/releases/tag/v1.7.0).
  - Add `teleport-init` systemd unit to handle initial token setup before `teleport` service starts
  - Improve `teleport` service reliability by adding proper file and service dependencies and pre-start checks

## [1.4.0] - 2024-11-13

### Changed

- Make `external-dns-private` app depend on the `prometheus-operator-crd` app, because it uses `ServiceMonitors`.

## [1.3.0] - 2024-09-24

### Changed

- Chart: Update `cluster` to [v1.4.1](https://github.com/giantswarm/cluster/releases/tag/v1.4.1)
  - Allow to enable auditd service through `global.components.auditd.enabled`.
  - Allow configuring `kube-controller-manager` `--node-cidr-mask-size` flag.

### Removed

- Remove Cilium deprecated values.

## [1.2.0] - 2024-09-05

### Changed

- Chart: Update `cluster` to [v1.2.2](https://github.com/giantswarm/cluster/releases/tag/v1.2.2)
  - Set `MachineDeployment` Kubernetes version from release

### Removed

- Remove unused `internal` values from `values.schema.json`.

## [1.1.0] - 2024-08-29

### Changed

- Apps: Use `catalog` from Release CR.

## [1.0.0] - 2024-08-12

> [!IMPORTANT]
>
> Releases that include this `cluster-azure` version have to define `os-tooling` in the their `.spec.components`.
>
> See image changes below for more details and Azure (CAPZ) release v27.0.0 for a Release resource example.

### Changed

- Chart: Update `cluster` to v1.1.0. ([#325](https://github.com/giantswarm/cluster-azure/pull/325))
  - Machine Template: Adapt new image format.
  - Apps: Enable `observability-policies`.

## [0.18.0] - 2024-07-25

### Changed

- Update cluster chart version to v1.0.0. This update adds MC Zot deployment as a registry mirror for `gsoci.azurecr.io` registry. This is the new default behavior.

## [0.17.0] - 2024-07-23

### :warning: **Breaking change** :warning:

- Support for Release CR's.

<details>
<summary>How to migrate to cluster-azure</summary>

* In ConfigMap `<cluster name>-userconfig` set `.Values.global.release` to the release version, e.g. `25.0.0`.
* In App `<cluster name>` set the `version` to an empty string.
</details>

## [0.16.1] - 2024-07-16

### Changed

- Respect `global.apps.externalDnsPrivate` to overwrite configuration of `external-dns-private` app.

## [0.16.0] - 2024-07-10

### **Breaking change**

- Append cluster name to `natgateway` resource to differentiate CR names for `azure-service-operator`.
- Set `routeTable` for control plane nodes by default.

## [0.15.0] - 2024-07-08

### Changed

- Add `allowedSubscriptions` parameter for multi-subscription use case.

### Fixed

- Use correct context at `MachineDeployment` helper.

### Changed

- Use `.Values.global.managementCluster` for teleport node labels.

## [0.14.2] - 2024-06-25

### Changed

* Update `azurefile-csi-driver-app` to `1.30.2-gs1`

## [0.14.1] - 2024-06-21

### Added

- Add `global.metadata.preventDeletion` to add the [deletion prevention label](https://docs.giantswarm.io/advanced/deletion-prevention/) to cluster resources

### Fixed

- Render external-dns for Azure private clusters correctly.
- Render cert-manager configuration for Azure private clusters correctly.


## [0.14.0] - 2024-06-21

### **Breaking change**

- Move apps from `default-apps-azure` to `cluster-azure`.

<details>
<summary>How to migrate to cluster-azure v0.14.0</summary>

* Update `<cluster name>` to the latest version of `default-apps-azure` (v0.14.0).
* In ConfigMap `<cluster name>-default-apps-userconfig` set `.Values.deleteOptions.moveAppsHelmOwnershipToClusterAzure` to `true`.
* Delete `<cluster name>-default-apps` App.
* Update `<cluster name>` to the latest version of `cluster-azure` (v0.14.0).

</details>

## [0.13.0] - 2024-06-19

### Changed

- Update `cluster` chart to v0.32.0. More details in [cluster chart v0.32.0 release notes](https://github.com/giantswarm/cluster/releases/tag/v0.32.0).
- Use MachineHealth resource from `cluster` chart.

## [0.12.0] - 2024-05-30

## [0.11.0] - 2024-05-28

### Changed

- Use MachineDeployment resource from `cluster` chart.
- Update cluster chart to v0.27.0. More details in [cluster chart v0.27.0 release notes](https://github.com/giantswarm/cluster/releases/tag/v0.27.0).

## [0.10.0] - 2024-05-16

### Added

- Enable network-policies-app from `cluster` chart with DNS policies enabled. This makes `kube-system` and `giantswarm` namespaces to be `deny` by default.

### Changed

- Disable and remove permissive policies from cilium-app.
- Import HelmRepositories from `cluster` chart and delete the HelmRepositories from this chart. This adds the `cluster-catalog`.
- Bump `cluster` chart from `0.21.0` to `0.26.0`.

### Fixed

- Add missing hack for manipulating /etc/hosts for private clusters.

## [0.9.0] - 2024-05-08

### Changed

- Use KubeadmControlPlane resource from `cluster` chart.

## [0.8.0] - 2024-04-25

### Changed

- Bump flatcar to `3815.2.0`.

## [0.7.0] - 2024-04-23

### **Breaking change**

<details>
<summary>How to migrate to v0.7.0</summary>

Please ensure you did install [yq](https://mikefarah.gitbook.io/yq/) first.

To migrate values from cluster-azure `v0.7.0`, we provide below a bash script which writes an `app.yaml` file which you need to apply.
This will move the existing user config values into `global` and it also increases the `version` field of `cluster-azure` app to `v0.7.0`.

* Login to the management cluster and run the script (e.g: `./migrate.sh organization my-cluster`)
* Verify the `app.yaml` file and apply it to the management cluster (e.g: `kubectl apply -f app.yaml`)

```bash
#!/bin/bash

# Check if two arguments are provided
if [ $# -ne 2 ]
  then
    echo "Incorrect number of arguments supplied. Please provide the organization name and the cluster name."
    exit 1
fi

# Use the first argument as the organization name and the second as the cluster name
org=$1
cluster=$2

# Fetch the ConfigMap YAML
kubectl get cm -n org-$org ${cluster}-userconfig -o yaml > ${cluster}_cm.yaml

# Extract the ConfigMap values into a temporary file
yq eval '.data.values' ${cluster}_cm.yaml > tmp_cm_values.yaml

##### OPTIONAL START

# Fetch AppCatalog YAML
kubectl get helmreleases.helm.toolkit.fluxcd.io -n flux-giantswarm appcatalog-cluster -o yaml > catalog.yaml

# Extract the AppCatalog values into a temporary file
yq eval '.spec.values.appCatalog.config.configMap.values' catalog.yaml >> tmp_cm_values.yaml

###### OPTIONAL END

# Modify the values in tmp_cm_values.yaml as needed
yq eval --inplace 'with(select(.metadata != null);    .global.metadata = .metadata) |
  with(select(.connectivity != null);                 .global.connectivity = .connectivity) |
  with(select(.controlPlane != null);                 .global.controlPlane = .controlPlane) |
  with(select(.nodePools != null);                    .global.nodePools = .nodePools) |
  with(select(.managementCluster != null);            .global.managementCluster = .managementCluster ) |

  with(select(.providerSpecific != null);                   .global.providerSpecific = .providerSpecific) |

  with(select(.baseDomain != null);                   .global.connectivity.baseDomain = .baseDomain) |
  with(select(.managementCluster != null);                 .global.managementCluster = .managementCluster) |

  del(.metadata) |
  del(.connectivity) |
  del(.controlPlane) |
  del(.nodePools) |
  del(.managementCluster) |
  del(.baseDomain) |
  del(.provider) |
  del(.providerSpecific)' tmp_cm_values.yaml


# Merge the modified values back into the ConfigMap YAML
yq eval-all 'select(fileIndex==0).data.values = select(fileIndex==1) | select(fileIndex==0)' ${cluster}_cm.yaml tmp_cm_values.yaml > app.yaml

## Multi-line
sed -i '' 's/values:/values: \|/g' app.yaml

# Fetch the App YAML
kubectl get app -n org-$org $cluster -o yaml > ${cluster}_app.yaml

## Update the version of the App YAML
yq eval --inplace 'with(select(.spec.version != null); .spec.version = "0.50.0")' ${cluster}_app.yaml

# Merge the App YAML and ConfigMap YAML
echo "---" >> app.yaml

cat ${cluster}_app.yaml >> app.yaml

# Clean up
rm ${cluster}_cm.yaml
rm tmp_cm_values.yaml
rm ${cluster}_app.yaml
rm catalog.yaml
```

</details>


- Move Helm values property `.Values.metadata` to `.Values.global.metadata`.
- Move Helm values property `.Values.global.connectivity` to `.Values.global.connectivity`.
- Move Helm values property `.Values.baseDomain` to `.Values.global.connectivity.baseDomain`.
- Move Helm values property `.Values.controlPlane` to `.Values.global.controlPlane`.
- Move Helm values property `.Values.nodePools` to `.Values.global.nodePools`.
- Move Helm values property `.Values.providerSpecific` to `.Values.global.providerSpecific`.
- Move Helm values property `.Values.managementCluster` to `.Values.global.managementCluster`.
- Move Helm values property `.Values.global.connectivity.containerRegistries` to `.Values.global.containerd`.
- Add Helm values property `.Values.global.components`.
- Move Helm values property `.Values.global.connectivity.network.podCidr` to `.Values.global.global.connectivity.network.pods.cidrBlocks`.
- Move Helm values property `.Values.global.connectivity.network.serviceCidr` to `.Values.global.global.connectivity.network.services.cidrBlocks`.
- Change Helm values property `.Values.global.nodePools` from Array to Object.

### Changed

- Add `cluster` chart as subchart.
- Render Cluster resource from the `cluster` chart.
- Delete Cluster resource template.
- Bump `azurefile-csi-driver-app` to `1.26.0-gs5`.

### Removed

- Drop duplicated workflow "compare_rendering.yaml" file.

## [0.6.0] - 2024-04-03

### Changed

- Update teleport node labels - add `ins=` label and remove `cluster=` label condition check, such that MC nodes have this label.

## [0.5.0] - 2024-03-26

### Added

- Add default tag `giantswarm-cluster` to all resources.

## [0.4.0] - 2024-03-26

### Added

- Allow adding custom tags to resources using `providerSpecific.additionalResourceTags` value.

## [0.3.0] - 2024-03-07

### Changed

- Allow additional fields for `privateEndpoints`.

## [0.2.0] - 2024-02-21

### Changed

- Allow adding `privateEndpoints` to subnets.

## [0.1.1] - 2024-02-16

## [0.1.0] - 2024-02-14

### Changed

- Use `Standard_D4s_v5` for control plane and worker nodes.
- Use 2 replicas for workers by default.
- Upgrade K8S version to `1.25.16`.
- Upgrade kubectl version to `1.25.15`.
- Disable PSPs by default.

## [0.0.35] - 2024-02-07

### Removed

- SSH inbound SG rule from VPN

## [0.0.34] - 2024-02-05

### Removed

- Bastion and ssh configuration on nodes.

## [0.0.33] - 2024-01-23

### Changed

- Enable Host Encryption for workers and control plane virtual machines.
- Use `gsoci.azurecr.io` for `kubeadm` container images.
- Use `gsoci.azurecr.io` for sandbox container image (pause container).
- Update `coredns` to `1.21.0` to use `gsoci.azurecr.io`.
- Update `cillium` to `0.19.2` to use `gsoci.azurecr.io`.
- Update `azure-cloud-controller-manager-app` to `1.24.18-gs6` to use `gsoci.azurecr.io`.
- Update `azure-cloud-node-manager-app` to `1.24.18-gs6` to use `gsoci.azurecr.io`.
- Update `azuredisk-csi-driver-app` to `1.26.2-gs6` to use `gsoci.azurecr.io`.
- Update `azurefile-csi-driver-app` to `1.26.0-gs4` to use `gsoci.azurecr.io`.

## [0.0.32] - 2023-12-20

### Changed

- Enable teleport by default.
- Upgrade Flatcar image to [3510.2.5](https://www.flatcar.org/releases#release-3510.2.5)
- Upgrade K8S version to `1.24.17`
- Fix left-over azurefile-csi-driver helmreleases during cleanup.
- Adapt cleanup hook for cluster policies.

## [0.0.31] - 2023-12-14

### Added

- Add `azurefile-csi-driver` app as helmrelease.

## [0.0.30] - 2023-12-13

### Added

- Add validation of machineDeployment name using Schema Regex
- Add flags to disable PSPs.

### Fixed

- Fix containerd config that was breaking in newer flatcar versions.

## [0.0.29] - 2023-08-03

### Changed

- :boom: Migrate CNI / CPI / CSI and VPA CRD apps to helmreleases in cluster-azure - requires `default-apps-azure` 0.0.24

## [0.0.28] - 2023-07-31

### Changed

- Use multiple volumes for `containerd`,`kubelet`,`root` and `etcd` mounts for **control plane** nodes

## [0.0.27] - 2023-07-13

### Added

- Render `containerd` configuration at cluster creation time
  - add support for containerd registry mirrors
  - add support for containerd registry credentials


### Added

- Set value for `controller-manager` `terminated-pod-gc-threshold` to `125` ( consistent with vintage )

## [0.0.26] - 2023-06-28

### Changed

- Restricted `.providerSpecific.location` value to a set of defined region names.
- Disallow additional properties on the `.metadata.labels` object.

### Added

- Deploy private links for private clusters.

## [0.0.25] - 2023-06-14

### Changed

- Value `.providerSpecific.subscriptionId` marked as required, constrained to UUID format.
- `Enabled Admission Plugins` is now handled dynamically based on the kubernetes version of the cluster that is being installed
- `Feature Gates` is now handled dynamically based on the kubernetes version of the cluster that is being installed

### Removed

- Remove CSIMigration feature flag (enabled by default with k8s 1.23).

## [0.0.24] - 2023-06-07

### Changed

- Add support for configurable labels to Cluster CR

## [0.0.23] - 2023-06-01

### Changed

- Upgrade `cluster-shared` dependency to `0.6.5`
- Add value schema constraints to all numeric types, using `exclusiveMinimum` or `minimum` of zero.

## [0.0.22] - 2023-05-17

### Changed

- Upgrade Flatcar image to [3510.2.1](https://www.flatcar.org/releases#release-3510.2.1)
- Upgrade K8S version to `1.24.13`

### Added

- Add full configuration values documentation.

## [0.0.21] - 2023-05-15

### Changed
- :boom: Breaking - Skip `kube-proxy` during kubeadm init/join to replace with cilium-proxy
  - This change requies default-apps >= 0.0.17

## [0.0.20] - 2023-04-26

### Changed

- Add `identity spec` to hash calculation for bastion node

## [0.0.19] - 2023-04-18

### Changed
- Add `connectivity.allowedCIDRs` to define a list of network addresses to connect to the API server.
- Support defining custom vnet settings ( in the /internal section  of the schema )
  - VNET name and ResourceGroup
  - precreated subnet names
- Allow defining the scope of the SystemAssigned Identity on WC nodes

## [0.0.18] - 2023-04-05

### Changed

- Rename JSON schema makefile commands to `normalize-schema`, `validate-schema`, `generate-values`.
- Add replacement of pause image for kubelet and containerd to use `quay.io/giantswarm/pause`
- Revert `cilium kube-proxy` replacement - do not skip kube-proxy
  - Requires default-apps => 0.0.15

## [0.0.17] - 2023-04-04

### Added

- Add support for private clusters.

### Changed

- :boom: Breaking - Skip `kube-proxy` during kubeadm init/join to replace with cilium-proxy
  - This change requies default-apps >= 0.0.14

## [0.0.16] - 2023-03-27

### Added

- Add support for failuredomains field to MachineDeployments

### Changed

- Remove machinepool code , this code is currently not used and it will confused the team that picks up this APP

## [0.0.15] - 2023-03-13

### Changed

- Add support for creating WC with SystemAssigned Identities and make it the default - `Contributor` Role in the `resourceGroup` where the cluster Lives

## [0.0.14] - 2023-03-08

### Changed

- Switch Cluster Images from Ubuntu to Flatcar
- Port hardening and tuning settings from Vintage to CAPZ Flatcar
- Fix `schema-normalize` Make target to actually do the normalize

## [0.0.13] - 2023-02-28

### Added

- Generate SAN entries for `api.<clusterName>.<baseDomain>` (e.g. `api.glippy.azuretest.gigantic.io`)

## [0.0.12] - 2023-02-27

### Changed

- **Breaking change** to values schema - make sure to update your values before updating to this releaseValues schema:
  - Rename /machineDeployments to /nodePools
  - Remove /machinePools from schema
- Values schema: Use draft 2020-12 and update default value encoding based on latest `schemalint normalize` output.
- Cluster Example: Update to match release 0.0.12 changes

## [0.0.11] - 2023-02-15

### Changed

- Add `managementCluster`, `baseDomain` and `provider` properties to the schema because they are added by the AppOperator and the schema has `additionalProperties: false`

## [0.0.10] - 2023-02-15

### Changed

- Re-Add selector to Bastion machineDeployment , this is a required field and the webhook validation fail without it ( only in our kind mc-bootstrap)

## [0.0.9] - 2023-02-15

### Changed

- Update example manifests to create cluster
- Re-Add selector to machineDeployment , this is a required field and the webhook validation fail without it ( only in our kind mc-bootstrap)

## [0.0.8] - 2023-02-15

### Changed

- Disallow additional properties on the values scherma root level.
- Reduce default network range from 10.0.0.0/8 (default CAPZ) to 10.0.0.0/16.

### Removed

- Removed `baseDomain` from CI values.

## [0.0.7] - 2023-02-14

### Added

- Add option to specify the `giantswarm.io/service-priority` cluster label.
- Add icon property to Chart metadata.
- Pre-Create /var/lib/kubelet with `0750` if it does not exist already to address issue with node-exporter
- Add example manifests to create cluster

### Changed

- **Breaking change** to values schema - make sure to update your values before updating to this releaseValues schema:
  - Renamed /azure to /providerSpecific
  - Moved /bastion to /connectivity/bastion
  - Moved /oidc to /controlPlane/oidc
  - Moved /defaults to /internal/defaults
  - Moved /attachCapzControllerIdentity into /internal/identy
  - Moved /enablePerClusterIdentity into /internal/identy
  - Moved /sshSSOPublicKey to /connectivity/sshSSOPublicKey
  - Moved /kubernetesVersion to /internal/kubernetesVersion

### Removed

- Values schema
  - Removed redundant and unused /clusterName and /clusterDescription properties.
  - Removed unused /includeClusterResourceSet

## [0.0.6] - 2023-02-08

### Added

- Add support for Bastion host as a MachineDeployment

## [0.0.5] - 2023-02-08

**Breaking Change** - make sure to update your values before updating to this release

- Values schema:
  - Moved /clusterName to /metadata/name
  - Moved /clusterDescription to /metadata/description
  - Moved /organization to /metadata/organization

## [0.0.4] - 2023-02-01

### Added

- Add support for MachineDeployments
- Add MachineDeployments to Values.yaml
- Add MachineHealthChecks for Worker Nodes in MachineDeployments. Enabled by default

### Changed

- Move common templates between MachineDeployments and MachinePools into an helper file ( \_machine_helpers.tpl )

## [0.0.3] - 2023-01-19

### Added

- Enable PodSecurityPolicy admission plugin when version is `lt` 1.25.0
- Add helm chart dependency for `cluster-shared` , required by the PSP admission controller
- Default to 3 replicas for control plane
- add giantswam user to the KCP and Machinepool configuration
- Add support for custom taints and labels on machinepools
  - also add hardcoded `role=worker` and `giantswarm.io/machine-pool` labels
- Add support for custom taints on control plane nodes
- Set EvictionThresholds soft and hard on all nodes
- Add a script to calculate the `kube-reserved` settings for nodes based on the available CPU and Memory using the formulas defined by [GKE](https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-architecture#memory_cpu)
  - The memory reservation is slighly less aggressive than what GKE suggests

## [0.0.2] - 2023-01-03

### Added

- Initial support to create a workload cluster via CAPI/CAPZ.
- Add support for creating cluster with `UserAssigned Identity` for `VM Identity`
- Add `cluster.x-k8s.io/watch-filter: capi` to common labels.


### Changed

- replace version with `0.0.0-dev` in Chart.yaml since we use App Build Suite
- Allow customizing the `identityRef` in the `AzureCluster`
- Fix MachinePool naming by removing the hashed name from all resources. This is not needed for MachinePools , like it is for MachineDeployments
- Skip `coredns` installation phase in `kubeadmbootstrapconfiguration` , we install it as an App
- Do not consider the `labels` in the ControlPlane AzureMachineTemplate when calculating name hash to avoid rolling control plane nodes unecessarily
- Change default values ssh key to RSA one ( since azure does not support ed25519 )
- Update schema json

## [0.0.1] - 2022-11-22

### Added

- Added github automation

## [0.0.1] - 2022-11-22

[Unreleased]: https://github.com/giantswarm/cluster-azure/compare/v10.7.1...HEAD
[10.7.1]: https://github.com/giantswarm/cluster-azure/compare/v10.7.0...v10.7.1
[10.7.0]: https://github.com/giantswarm/cluster-azure/compare/v10.6.0...v10.7.0
[10.6.0]: https://github.com/giantswarm/cluster-azure/compare/v10.5.0...v10.6.0
[10.5.0]: https://github.com/giantswarm/cluster-azure/compare/v10.4.0...v10.5.0
[10.4.0]: https://github.com/giantswarm/cluster-azure/compare/v10.3.0...v10.4.0
[10.3.0]: https://github.com/giantswarm/cluster-azure/compare/v10.2.0...v10.3.0
[10.2.0]: https://github.com/giantswarm/cluster-azure/compare/v10.1.0...v10.2.0
[10.1.0]: https://github.com/giantswarm/cluster-azure/compare/v10.0.0...v10.1.0
[10.0.0]: https://github.com/giantswarm/cluster-azure/compare/v9.4.1...v10.0.0
[9.4.1]: https://github.com/giantswarm/cluster-azure/compare/v9.4.0...v9.4.1
[9.4.0]: https://github.com/giantswarm/cluster-azure/compare/v9.3.2...v9.4.0
[9.3.2]: https://github.com/giantswarm/cluster-azure/compare/v9.3.1...v9.3.2
[9.3.1]: https://github.com/giantswarm/cluster-azure/compare/v9.3.0...v9.3.1
[9.3.0]: https://github.com/giantswarm/cluster-azure/compare/v9.2.0...v9.3.0
[9.2.0]: https://github.com/giantswarm/cluster-azure/compare/v9.1.0...v9.2.0
[9.1.0]: https://github.com/giantswarm/cluster-azure/compare/v9.0.0...v9.1.0
[9.0.0]: https://github.com/giantswarm/cluster-azure/compare/v8.0.0...v9.0.0
[8.0.0]: https://github.com/giantswarm/cluster-azure/compare/v7.0.0...v8.0.0
[7.0.0]: https://github.com/giantswarm/cluster-azure/compare/v6.8.1...v7.0.0
[6.8.1]: https://github.com/giantswarm/cluster-azure/compare/v6.8.0...v6.8.1
[6.8.0]: https://github.com/giantswarm/cluster-azure/compare/v6.7.0...v6.8.0
[6.7.0]: https://github.com/giantswarm/cluster-azure/compare/v6.6.0...v6.7.0
[6.6.0]: https://github.com/giantswarm/cluster-azure/compare/v6.5.0...v6.6.0
[6.5.0]: https://github.com/giantswarm/cluster-azure/compare/v6.4.0...v6.5.0
[6.4.0]: https://github.com/giantswarm/cluster-azure/compare/v6.3.0...v6.4.0
[6.3.0]: https://github.com/giantswarm/cluster-azure/compare/v6.2.0...v6.3.0
[6.2.0]: https://github.com/giantswarm/cluster-azure/compare/v6.1.0...v6.2.0
[6.1.0]: https://github.com/giantswarm/cluster-azure/compare/v6.0.0...v6.1.0
[6.0.0]: https://github.com/giantswarm/cluster-azure/compare/v5.4.1...v6.0.0
[5.4.1]: https://github.com/giantswarm/cluster-azure/compare/v5.4.0...v5.4.1
[5.4.0]: https://github.com/giantswarm/cluster-azure/compare/v5.3.0...v5.4.0
[5.3.0]: https://github.com/giantswarm/cluster-azure/compare/v5.2.1...v5.3.0
[5.2.1]: https://github.com/giantswarm/cluster-azure/compare/v5.2.0...v5.2.1
[5.2.0]: https://github.com/giantswarm/cluster-azure/compare/v5.1.2...v5.2.0
[5.1.2]: https://github.com/giantswarm/cluster-azure/compare/v5.1.1...v5.1.2
[5.1.1]: https://github.com/giantswarm/cluster-azure/compare/v5.1.0...v5.1.1
[5.1.0]: https://github.com/giantswarm/cluster-azure/compare/v5.0.0...v5.1.0
[5.0.0]: https://github.com/giantswarm/cluster-azure/compare/v4.4.0...v5.0.0
[4.4.0]: https://github.com/giantswarm/cluster-azure/compare/v4.3.0...v4.4.0
[4.3.0]: https://github.com/giantswarm/cluster-azure/compare/v4.2.0...v4.3.0
[4.2.0]: https://github.com/giantswarm/cluster-azure/compare/v4.1.0...v4.2.0
[4.1.0]: https://github.com/giantswarm/cluster-azure/compare/v4.0.2...v4.1.0
[4.0.2]: https://github.com/giantswarm/cluster-azure/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/giantswarm/cluster-azure/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/giantswarm/cluster-azure/compare/v3.0.0...v4.0.0
[3.0.0]: https://github.com/giantswarm/cluster-azure/compare/v2.4.1...v3.0.0
[2.4.1]: https://github.com/giantswarm/cluster-azure/compare/v2.3.1...v2.4.1
[2.3.1]: https://github.com/giantswarm/cluster-azure/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/cluster-azure/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/cluster-azure/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/giantswarm/cluster-azure/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/cluster-azure/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/giantswarm/cluster-azure/compare/v1.6.0...v2.0.0
[1.6.0]: https://github.com/giantswarm/cluster-azure/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/cluster-azure/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/giantswarm/cluster-azure/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/cluster-azure/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/cluster-azure/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/cluster-azure/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/cluster-azure/compare/v0.18.0...v1.0.0
[0.18.0]: https://github.com/giantswarm/cluster-azure/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/giantswarm/cluster-azure/compare/v0.16.1...v0.17.0
[0.16.1]: https://github.com/giantswarm/cluster-azure/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/giantswarm/cluster-azure/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/giantswarm/cluster-azure/compare/v0.14.2...v0.15.0
[0.14.2]: https://github.com/giantswarm/cluster-azure/compare/v0.14.1...v0.14.2
[0.14.1]: https://github.com/giantswarm/cluster-azure/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/giantswarm/cluster-azure/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/giantswarm/cluster-azure/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/giantswarm/cluster-azure/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/giantswarm/cluster-azure/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/giantswarm/cluster-azure/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/giantswarm/cluster-azure/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/giantswarm/cluster-azure/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/cluster-azure/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/cluster-azure/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/cluster-azure/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/cluster-azure/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/cluster-azure/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/cluster-azure/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/cluster-azure/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/cluster-azure/compare/v0.0.35...v0.1.0
[0.0.35]: https://github.com/giantswarm/cluster-azure/compare/v0.0.34...v0.0.35
[0.0.34]: https://github.com/giantswarm/cluster-azure/compare/v0.0.33...v0.0.34
[0.0.33]: https://github.com/giantswarm/cluster-azure/compare/v0.0.32...v0.0.33
[0.0.32]: https://github.com/giantswarm/cluster-azure/compare/v0.0.31...v0.0.32
[0.0.31]: https://github.com/giantswarm/cluster-azure/compare/v0.0.30...v0.0.31
[0.0.30]: https://github.com/giantswarm/cluster-azure/compare/v0.0.29...v0.0.30
[0.0.29]: https://github.com/giantswarm/cluster-azure/compare/v0.0.28...v0.0.29
[0.0.28]: https://github.com/giantswarm/cluster-azure/compare/v0.0.27...v0.0.28
[0.0.27]: https://github.com/giantswarm/cluster-azure/compare/v0.0.26...v0.0.27
[0.0.26]: https://github.com/giantswarm/cluster-azure/compare/v0.0.25...v0.0.26
[0.0.25]: https://github.com/giantswarm/cluster-azure/compare/v0.0.24...v0.0.25
[0.0.24]: https://github.com/giantswarm/cluster-azure/compare/v0.0.23...v0.0.24
[0.0.23]: https://github.com/giantswarm/cluster-azure/compare/v0.0.22...v0.0.23
[0.0.22]: https://github.com/giantswarm/cluster-azure/compare/v0.0.21...v0.0.22
[0.0.21]: https://github.com/giantswarm/cluster-azure/compare/v0.0.20...v0.0.21
[0.0.20]: https://github.com/giantswarm/cluster-azure/compare/v0.0.19...v0.0.20
[0.0.19]: https://github.com/giantswarm/cluster-azure/compare/v0.0.18...v0.0.19
[0.0.18]: https://github.com/giantswarm/cluster-azure/compare/v0.0.17...v0.0.18
[0.0.17]: https://github.com/giantswarm/cluster-azure/compare/v0.0.17...v0.0.17
[0.0.17]: https://github.com/giantswarm/cluster-azure/compare/v0.0.16...v0.0.17
[0.0.16]: https://github.com/giantswarm/cluster-azure/compare/v0.0.15...v0.0.16
[0.0.15]: https://github.com/giantswarm/cluster-azure/compare/v0.0.14...v0.0.15
[0.0.14]: https://github.com/giantswarm/cluster-azure/compare/v0.0.13...v0.0.14
[0.0.13]: https://github.com/giantswarm/cluster-azure/compare/v0.0.12...v0.0.13
[0.0.12]: https://github.com/giantswarm/cluster-azure/compare/v0.0.11...v0.0.12
[0.0.11]: https://github.com/giantswarm/cluster-azure/compare/v0.0.10...v0.0.11
[0.0.10]: https://github.com/giantswarm/cluster-azure/compare/v0.0.9...v0.0.10
[0.0.9]: https://github.com/giantswarm/cluster-azure/compare/v0.0.8...v0.0.9
[0.0.8]: https://github.com/giantswarm/cluster-azure/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/giantswarm/cluster-azure/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/giantswarm/cluster-azure/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/giantswarm/cluster-azure/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/giantswarm/cluster-azure/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/giantswarm/cluster-azure/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/giantswarm/cluster-azure/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/giantswarm/cluster-azure/compare/v0.0.1...v0.0.1
[0.0.1]: https://github.com/giantswarm/cluster-azure/releases/tag/v0.0.1
