# AWS Neuron Operator Deployment

Three installation methods for deploying the AWS Neuron Operator with prerequisites (NFD, KMM) on OpenShift.

## Prerequisites

- Red Hat OpenShift Service on AWS (ROSA) with HCP 4.19+, or OpenShift Container Platform (OCP) 4.19+
- `oc` CLI with cluster-admin access (or the scoped grants described in [Admission policies](#admission-policies-cve-2026-155139))
- Cluster with Neuron instance nodes (inf1, inf2, trn1, trn1n)
- Helm 3.x (for install script and Helm options)

## Admission policies (CVE-2026-155139)

Recent KMM and NFD releases ship cluster-scoped `ValidatingAdmissionPolicy` objects that
restrict who may create/update their custom resources.

**KMM (v2.5.5 / v2.7.3 / v2.8.1+, `kmm-resource-access`)** — creating or updating a `Module` or
`BootModuleConfig` requires the custom verb `manage-kmm-modules` /
`manage-kmm-bootmoduleconfigs` on the target **Namespace** object. The Neuron operator
creates its `Module` at runtime from its own service account; this release adds
`manage-kmm-modules` to the operator's bundle RBAC, so OLM installs work out of the box.

**NFD (policy landed in the 4.18–5.2 release branches on 2026-12-20, `nfd-nodefeaturerule-access`)** — creating or updating a
`NodeFeatureRule` is allowed in `openshift-nfd` for anyone with normal RBAC, but requires
the custom verb `manage-nfd-nodefeaturerules` on the target **Namespace** object in every
other namespace. `cluster-admin` passes via `*`. This chart creates the `neuron-nfd-rule`
in the operator namespace, so whoever applies it needs that verb there or cluster-admin.

Per install method:

- **Helm / `install.sh`** — run as cluster-admin, or grant the applying user/group
  `manage-nfd-nodefeaturerules` on the target namespace (see
  [argocd/argocd-scoped-rbac.yaml](argocd/argocd-scoped-rbac.yaml) for an example scoped to the
  ArgoCD controller service account; adapt the subject and
  `resourceNames` for other identities).
- **ArgoCD** — the simplest supported option is granting the ArgoCD application controller
  cluster-admin (see the next section). To scope it down, apply
  [argocd/argocd-scoped-rbac.yaml](argocd/argocd-scoped-rbac.yaml) so the controller may
  create the `NodeFeatureRule` in the operator namespace, plus grant the ordinary
  permissions for the namespaces, subscriptions and OperatorGroups the chart creates.
- **OLM** — install as cluster-admin, and apply the `nfd-rule.yaml` from the kustomize
  overlays or this directory with an identity that passes the NFD policy (cluster-admin).

## Option 1: ArgoCD (OpenShift GitOps) — recommended

Uses sync waves to install operators in the correct order. Fully declarative and idempotent.

### Install OpenShift GitOps (if not already installed)

```bash
oc apply -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-gitops-operator
  namespace: openshift-operators
spec:
  channel: latest
  name: openshift-gitops-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

Grant the ArgoCD controller cluster-admin (required to create namespaces and operator subscriptions):

```bash
oc adm policy add-cluster-role-to-user cluster-admin \
  system:serviceaccount:openshift-gitops:openshift-gitops-argocd-application-controller
```

> **Simpler alternative:** [argocd/argocd-scoped-rbac.yaml](argocd/argocd-scoped-rbac.yaml)
> grants the controller only `manage-nfd-nodefeaturerules` on the operator namespace, the
> single admission-policy-gated permission this chart needs. You must still grant the
> controller the ordinary RBAC permissions listed in the cluster-admin command above's
> blast radius (namespaces, OperatorGroups, Subscriptions, etc.) if you do not just use
> cluster-admin. See [Admission policies](#admission-policies-cve-2026-155139).

### Deploy with defaults

```bash
oc apply -f https://raw.githubusercontent.com/awslabs/operator-for-ai-chips-on-aws/main/deploy/argocd/application.yaml
```

### Deploy with overrides

To skip prerequisites or override image versions, apply the Application with `helm.parameters`:

```bash
oc apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: aws-neuron-operator
  namespace: openshift-gitops
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/awslabs/operator-for-ai-chips-on-aws.git
    targetRevision: main
    path: deploy/helm/aws-neuron-operator
    helm:
      parameters:
        - name: nfd.enabled
          value: "false"
        - name: kmm.enabled
          value: "false"
  destination:
    server: https://kubernetes.default.svc
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 10
      backoff:
        duration: 30s
        factor: 2
        maxDuration: 5m
    syncOptions:
      - SkipDryRunOnMissingResource=true
EOF
```

Available parameters (see `deploy/helm/aws-neuron-operator/values.yaml` for defaults):

| Parameter | Description |
|---|---|
| `nfd.enabled` | Install Node Feature Discovery (default: `true`) |
| `kmm.enabled` | Install Kernel Module Management (default: `true`) |
| `deviceConfig.driversVersion` | Neuron kernel module version |
| `deviceConfig.devicePluginVersion` | Neuron device plugin version |
| `deviceConfig.schedulerVersion` | kube-scheduler version |
| `deviceConfig.schedulerExtensionVersion` | Neuron scheduler extension version |
| `deviceConfig.monitorVersion` | Neuron monitor version |

### Sync waves

- Wave 0: Namespace + NFD subscription
- Wave 1: KMM subscription
- Wave 2: NFD instance + NFD rule
- Wave 3: Neuron operator (CatalogSource + Subscription)
- Wave 4: DeviceConfig

## Option 2: Helm

```bash
helm install aws-neuron-operator deploy/helm/aws-neuron-operator/

# With overrides
helm install aws-neuron-operator deploy/helm/aws-neuron-operator/ \
  --set nfd.enabled=false \
  --set kmm.enabled=false \
  --set deviceConfig.devicePluginVersion=2.33.1.0
```

## Option 3: Install Script

For clusters without ArgoCD or Helm. Handles ordering via wait loops.

```bash
# Full install (includes NFD + KMM)
./deploy/install.sh

# Skip NFD if already installed
./deploy/install.sh --skip-nfd

# Skip both prereqs
./deploy/install.sh --skip-nfd --skip-kmm
```

## Verify

```bash
oc get csv -n aws-neuron-operator
oc get pods -n aws-neuron-operator
oc get nodes -l feature.node.kubernetes.io/aws-neuron=true
```
