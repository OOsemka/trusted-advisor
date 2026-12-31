# Red Hat Advanced Cluster Management (ACM 101)

Files from the Trusted Advisor video **"Red Hat Advanced Cluster Management: from one cluster to a fleet"**.
Used with an OpenShift 5.0 hub running ACM 5.0 and OpenShift GitOps, managing clusters with OpenShift Virtualization.
Both samples assume a cluster set called `demo` that contains your managed clusters.

## gitops/: one app, every production cluster

A web front end **and a virtual machine**, deployed by an Argo CD ApplicationSet to every cluster in the `demo` set
that carries the label `environment=production`.

```bash
oc apply -f gitops/01-clusterset-binding.yaml   # Argo CD may use the "demo" cluster set
oc apply -f gitops/02-gitopscluster.yaml        # register those clusters with the hub's Argo CD
oc apply -f gitops/03-applicationset.yaml       # placement (environment=production) + the ApplicationSet
oc label managedcluster <cluster> environment=production   # ...and the app shows up there by itself
```

`gitops/app/` is what Argo CD deploys: `web.yaml` (nginx Deployment, Service, Route) and `vm.yaml` (a Fedora VirtualMachine;
the target clusters need OpenShift Virtualization).

## policies/: the same live-migration limits on every cluster

A configuration policy that keeps OpenShift Virtualization's live-migration limits (parallel migrations per cluster and per node)
identical on every OpenShift cluster in the `demo` set.

```bash
oc apply -f policies/cnv-live-migration-limits.yaml        # inform: shows which clusters don't match
oc patch policy cnv-live-migration-limits -n acm-policies --type merge -p '{"spec":{"remediationAction":"enforce"}}'   # enforce: ACM fixes them
```

Then try changing the setting by hand on one managed cluster: ACM puts it back.
The policy uses the OpenShift Virtualization 5.0 layout of the HyperConverged resource (`hco.kubevirt.io/v1`,
`spec.virtualization.liveMigrationConfig`).
