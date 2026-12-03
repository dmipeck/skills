# Kargo GitOps YAML

Placeholders: `<app>`, `<repo>` (https Git URL), `<image>` (cluster pull
repo, no tag), `<cluster-test>`, `<cluster-staging>`, `<cluster-production>`
(Argo CD cluster names from `argocd cluster list`).

## Hub: app-of-apps, namespace, identity

The hub app-of-apps syncs `argocd/<app>/`. Everything below goes in that
dir, listed from the hub `argocd/kustomization.yaml`:

```yaml
kind: Kustomization
resources:
  - namespace.yaml
  - serviceaccount.yaml
  - rbac.yaml
  - application.yaml
```

```yaml
# namespace.yaml — the app's own namespace, not argocd
apiVersion: v1
kind: Namespace
metadata:
  name: <app>
  labels:
    kargo.akuity.io/project: "true"
```

```yaml
# serviceaccount.yaml — identity the meta Application syncs as
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <app>-sync
  namespace: <app>
```

```yaml
# rbac.yaml — namespaced write access, cluster-scoped only where required
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: <app>-sync
  namespace: <app>
rules:
  - apiGroups: ["argoproj.io"]
    resources: ["applications", "applicationsets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["kargo.akuity.io"]
    resources: ["*"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: <app>-sync
  namespace: <app>
subjects:
  - kind: ServiceAccount
    name: <app>-sync
    namespace: <app>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: <app>-sync
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: <app>-sync
rules:
  # stage namespaces are created by the meta Application
  - apiGroups: [""]
    resources: ["namespaces"]
    verbs: ["get", "list", "watch", "create", "patch"]
  # RBAC writes cannot be name-scoped; this is the deliberate loosening
  - apiGroups: ["rbac.authorization.k8s.io"]
    resources: ["roles", "rolebindings"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: <app>-sync
subjects:
  - kind: ServiceAccount
    name: <app>-sync
    namespace: <app>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: <app>-sync
```

## Hub: meta Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <app>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <repo>
    targetRevision: main
    path: argocd/<app>
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

The meta Application runs as `<app>-sync` via impersonation, configured on
the hub project that owns it:

```yaml
# hub AppProject (e.g. default), destinationServiceAccounts added
spec:
  destinationServiceAccounts:
    - server: https://kubernetes.default.svc
      namespace: <app>
      defaultServiceAccount: <app>-sync
```

`appset.yaml` and the Kargo CRs set `metadata.namespace: <app>`, so this
Application lands its children outside its own `argocd` destination. The
hub project must allow destination namespace `<app>`. Impersonation covers
namespaced destinations, where the ApplicationSet and Kargo CRs land. For
cluster-scoped objects (the stage `Namespace`s) add a `namespace: ""`
entry for the same server, or leave the controller's namespace permission
in place.

## App repo: `argocd/<app>/kustomization.yaml`

```yaml
kind: Kustomization
resources:
  - kargo/
  - appproj.yaml
  - appset.yaml
  - rbac/
```

## AppProject

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: <app>
  namespace: argocd
spec:
  destinations:
    - namespace: <app>-test
      name: <cluster-test>
    - namespace: <app>-staging
      name: <cluster-staging>
    - namespace: <app>-production
      name: <cluster-production>
  # each generated Application syncs as its own stage account
  destinationServiceAccounts:
    - server: https://kubernetes.default.svc
      namespace: <app>-test
      defaultServiceAccount: <app>-test-sync
    - server: https://kubernetes.default.svc
      namespace: <app>-staging
      defaultServiceAccount: <app>-staging-sync
    - server: https://kubernetes.default.svc
      namespace: <app>-production
      defaultServiceAccount: <app>-production-sync
  sourceNamespaces:
    - <app>
  sourceRepos:
    - <repo>
  clusterResourceWhitelist:
    - group: "*"
      kind: "*"
  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
```

## ApplicationSet

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: <app>
  namespace: <app>
spec:
  generators:
    - list:
        elements:
          - stage: test
            bundleSlug: <app>-test
            appName: <app>-test
            namespace: <app>-test
            destination: <cluster-test>
          - stage: staging
            bundleSlug: <app>-staging
            appName: <app>-staging
            namespace: <app>-staging
            destination: <cluster-staging>
          - stage: production
            bundleSlug: <app>-production
            appName: <app>-production
            namespace: <app>-production
            destination: <cluster-production>
  template:
    metadata:
      name: "{{appName}}"
      namespace: <app>
      annotations:
        kargo.akuity.io/authorized-stage: <app>:{{stage}}
      labels:
        app.kubernetes.io/name: "{{appName}}"
        app.kubernetes.io/part-of: <app>
    spec:
      project: <app>
      source:
        repoURL: <repo>
        targetRevision: stage/{{bundleSlug}}
        path: "."
      destination:
        namespace: "{{namespace}}"
        name: "{{destination}}"
      syncPolicy:
        automated:
          enabled: true
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
          - ServerSideApply=true
```

## Stage namespaces and identities

Applied by the meta Application, one block per stage: the stage namespace,
its ServiceAccount, and a Role/RoleBinding scoped to that namespace.

```yaml
# argocd/<app>/rbac/stage-rbac.yaml — repeat per stage
apiVersion: v1
kind: Namespace
metadata:
  name: <app>-test
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <app>-test-sync
  namespace: <app>-test
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: <app>-test-sync
  namespace: <app>-test
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets", "daemonsets", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["services", "configmaps", "secrets", "serviceaccounts", "persistentvolumeclaims", "pods"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses", "networkpolicies"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["batch"]
    resources: ["jobs", "cronjobs"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: <app>-test-sync
  namespace: <app>-test
subjects:
  - kind: ServiceAccount
    name: <app>-test-sync
    namespace: <app>-test
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: <app>-test-sync
```

Start from that list and add the API groups the workload actually uses
(CRDs, `policy`, `autoscaling`). The AppProject
`destinationServiceAccounts` entries point at these accounts, so an
over-broad Role is the only way a generated Application gains access.

## Kargo

### `kargo/kustomization.yaml`

No `namespace.yaml` here — the app-of-apps owns `<app>`.

```yaml
kind: Kustomization
resources:
  - project.yaml
  - warehouse.yaml
  - promotiontask-update-images.yaml
  - stage-test.yaml
  - stage-staging.yaml
  - stage-production.yaml
```

### Project + ProjectConfig

```yaml
apiVersion: kargo.akuity.io/v1alpha1
kind: Project
metadata:
  name: <app>
---
apiVersion: kargo.akuity.io/v1alpha1
kind: ProjectConfig
metadata:
  name: <app>
  namespace: <app>
spec:
  promotionPolicies:
    - stage: test
      autoPromotionEnabled: true
    - stage: staging
      autoPromotionEnabled: true
    - stage: production
      autoPromotionEnabled: false
```

### Warehouse

```yaml
apiVersion: kargo.akuity.io/v1alpha1
kind: Warehouse
metadata:
  name: <app>
  namespace: <app>
spec:
  interval: 5m
  freightCreationPolicy: Automatic
  subscriptions:
    - git:
        repoURL: <repo>
        commitSelectionStrategy: NewestFromBranch
        branch: main
    - image:
        repoURL: <image>
        imageSelectionStrategy: NewestBuild
        allowTagsRegexes:
          - "^sha-"
```

Add one `image:` subscription per promoted image.

### PromotionTask

```yaml
apiVersion: kargo.akuity.io/v1alpha1
kind: PromotionTask
metadata:
  name: update-images
  namespace: <app>
spec:
  vars:
    - name: path
  steps:
    - uses: kustomize-set-image
      as: set-images
      config:
        path: ${{ vars.path }}
    - uses: compose-output
      as: results
      config:
        setImagesCommitMessage: ${{ task.outputs['set-images'].commitMessage }}
```

### Stages

`stage-test.yaml`: `direct: true`, `bundleBranch: stage/<app>-test`,
`overlayPath: config/overlays/<app>-test`, argocd app `<app>-test`.

`stage-staging.yaml`: freight `stages: [test]`, branch/overlay/app
`*-staging`.

`stage-production.yaml`: freight `stages: [staging]`, branch/overlay/app
`*-production`.

```yaml
apiVersion: kargo.akuity.io/v1alpha1
kind: Stage
metadata:
  name: test
  namespace: <app>
spec:
  requestedFreight:
    - origin:
        kind: Warehouse
        name: <app>
      sources:
        direct: true
  promotionTemplate:
    spec:
      vars:
        - name: appRepo
          value: <repo>
        - name: bundleBranch
          value: stage/<app>-test
        - name: overlayPath
          value: config/overlays/<app>-test
      steps:
        - uses: git-clone
          config:
            repoURL: ${{ vars.appRepo }}
            checkout:
              - commit: ${{ commitFrom(vars.appRepo).ID }}
                path: ./src
              - branch: ${{ vars.bundleBranch }}
                create: true
                path: ./out
        - uses: git-clear
          config:
            path: ./out
        - task:
            name: update-images
          as: update-images
          vars:
            - name: path
              value: ./src/${{ vars.overlayPath }}
        - uses: kustomize-build
          config:
            path: ./src/${{ vars.overlayPath }}
            outPath: ./out
        - uses: git-commit
          as: commit
          config:
            path: ./out
            message: |
              build: promote Freight ${{ ctx.targetFreight.name }} to test

              ${{ outputs['update-images'].setImagesCommitMessage }}
        - uses: git-push
          config:
            path: ./out
        - uses: argocd-update
          config:
            apps:
              - name: <app>-test
                namespace: <app>
```

Staging/production: same template. Change `metadata.name`, freight
`sources.stages`, `bundleBranch`, `overlayPath`, commit "to …", and
`argocd-update` app name. Staging freight:

```yaml
sources:
  stages:
    - test
```

Production freight `stages: [staging]`.

## Overlay

```yaml
kind: Kustomization
namespace: <app>-<stage>
images:
  - name: <image>
    newTag: 0.0.0
resources:
  - ../../bases/default/
```

Each overlay sets its own stage namespace (`<app>-test`,
`<app>-production`); the base carries no namespace. `CreateNamespace=true`
on the generated Application makes the namespace on first sync.

Kargo overwrites `newTag` on promote. Seed `newTag` with the tag currently
running in that environment.

## CI config

```yaml
# .kustomize-ci.yaml
paths:
  - config/overlays/<app>-test
  - config/overlays/<app>-staging
  - config/overlays/<app>-production
```
