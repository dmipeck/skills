---
name: kargo-gitops
description: >-
  Use when setting up or changing Argo CD and Kargo GitOps: layout,
  meta Application, ApplicationSet, stages, promotions.
---

# Kargo GitOps

In-repo GitOps for an application. Workloads live under `config/`. Argo CD
and Kargo CRs live under `argocd/<app>/`. A hub repo runs an
**app-of-apps** that creates the app namespace, a sync ServiceAccount, and
the RBAC for it, then a **meta Application** that runs as that account and
syncs `argocd/<app>/`. The ApplicationSet then syncs **rendered** manifests
from `stage/<overlay>` branches that Kargo writes, each generated
Application running as its own stage ServiceAccount.

Canonical promotion: **automatic test and staging, manual prod**.

Copy YAML from [reference.md](reference.md). Replace `<app>`, `<repo>`,
`<image>`, and Argo CD cluster names.

## Dir layout

App repo:

```
config/
  bases/
    default/                 # workload bases; no namespace (overlay sets it)
    <workload>/              # Deployment, Service, … — image tag 0.0.0
  overlays/
    <app>-test/              # namespace: <app>-test
    <app>-staging/           # namespace: <app>-staging
    <app>-production/        # namespace: <app>-production; images.newTag
argocd/
  <app>/                     # synced by the meta Application
    kustomization.yaml       # kargo/, appproj.yaml, appset.yaml, rbac/
    appproj.yaml             # namespace: argocd
    appset.yaml              # metadata.namespace: <app>
    rbac/
      stage-rbac.yaml        # per stage: Namespace + SA + Role + RoleBinding
    kargo/                   # every CR: namespace <app>
      kustomization.yaml
      project.yaml           # Project + ProjectConfig
      warehouse.yaml
      promotiontask-update-images.yaml
      stage-test.yaml
      stage-staging.yaml
      stage-production.yaml
```

Hub repo (app-of-apps source, e.g. `*/kustomize`):

```
argocd/<app>/
  kustomization.yaml         # namespace, serviceaccount, rbac, application
  namespace.yaml             # ns <app>, kargo.akuity.io/project: "true"
  serviceaccount.yaml        # <app>-sync
  rbac.yaml                  # Role/RoleBinding in <app> + cluster-scoped bits
  application.yaml           # meta Application → app repo argocd/<app>
```

The app-of-apps owns the `<app>` namespace, its ServiceAccount, and that
account's RBAC. Those must exist before the meta Application syncs, so
keep `namespace.yaml` out of the app repo and out of `kargo/`.

Rules:

1. One overlay per stage. Overlay sets `namespace` and `images:` (the pin
   Kargo rewrites). Bases use placeholder tag `0.0.0`.
2. Do not change live workload **selectors** when porting manifests.
3. `.kustomize-ci.yaml` lists overlay paths (and optionally `argocd/<app>`).
4. Omit a stage that has no cluster. Do not invent a fake environment.
5. Namespaces, three tiers: the meta Application and AppProject live in
   `argocd`; the ApplicationSet and Kargo CRs live in `<app>`; workloads
   live in `<app>-<stage>` (`myapp-test`, `myapp-production`). Never sync
   a stage into `argocd`, `<app>`, or a shared namespace.
6. No Application runs as the controller's cluster-admin account. Each
   namespace carries its own sync ServiceAccount and Role/RoleBinding:
   `<app>-sync` in `<app>`, `<app>-<stage>-sync` in `<app>-<stage>`.

## App-of-apps and least privilege

A hub app-of-apps owns the meta Application's namespace and identity. Its
sync creates, before the meta Application exists:

1. `Namespace <app>` with `kargo.akuity.io/project: "true"`
2. `ServiceAccount <app>-sync` in `<app>`
3. `Role` + `RoleBinding` giving `<app>-sync` write access to Applications,
   ApplicationSets, and Kargo CRs **in `<app>` only**
4. A `ClusterRole` + `ClusterRoleBinding` for the two cluster-scoped
   needs: creating/patching `namespaces`, and writing the per-stage
   `roles`/`rolebindings` the meta Application plants

The meta Application then runs as `<app>-sync` (impersonation via the
AppProject's `destinationServiceAccounts` for `<app>`), so a compromise of
the app repo cannot touch anything outside its own namespaces. Because
RBAC writes cannot be name-scoped, the ClusterRole is the one deliberate
loosening — narrow it to the stage namespaces if you'd rather have the hub
create them.

The meta Application repeats the pattern downwards: alongside the Kargo
CRs it applies `rbac/stage-rbac.yaml`, creating for each stage namespace
`<app>-<stage>`, ServiceAccount `<app>-<stage>-sync`, and a Role/
RoleBinding scoped to that namespace. AppProject `<app>` maps each stage
destination to its account, so every Application the ApplicationSet
generates also syncs least-privilege.

Ordering matters on a fresh install: namespace + SA + RBAC first (hub),
then the meta Application, then the stage namespaces. A meta Application
whose `<app>` ServiceAccount is missing fails to sync instead of silently
degrading to the controller account.

## Meta Application

Hub repo (the cluster's app-of-apps tree, e.g. `*/kustomize`) holds a
plain Application. It is the only object that points at the **app** repo's
control-plane path. It does **not** sync workloads.

```
source:
  repoURL: <repo>
  targetRevision: main
  path: argocd/<app>
destination:
  server: https://kubernetes.default.svc
  namespace: argocd
```

The meta Application stays in `argocd` alongside the hub app-of-apps. Its
AppProject must allow destination namespace `<app>`, because `appset.yaml`
and every Kargo CR set `metadata.namespace: <app>` so they land in the
app's own namespace instead of `argocd`. That AppProject also lists
`destinationServiceAccounts` for `<app>` → `<app>-sync`.

Automated prune + selfHeal. `project: default` (or whatever owns hub
apps). Register it in the hub `argocd/kustomization.yaml`.

That sync creates: AppProject, ApplicationSet, Kargo Project / Warehouse /
Stages / PromotionTask, the stage namespaces, and their sync accounts.
It does **not** create the `<app>` namespace — the app-of-apps owns it.

SCM ApplicationSets that match `*-kustomize` will **not** discover a
normal app repo. App repos need this static meta Application.

## ApplicationSet

Lives in namespace `<app>`, not `argocd` (set `metadata.namespace`;
Applications-in-any-namespace). One list element per stage. Each generated
Application syncs a **rendered** tree into a stage-suffixed namespace:

```
source:
  repoURL: <repo>
  targetRevision: stage/{{bundleSlug}}
  path: "."
destination:
  namespace: "{{namespace}}"
  name: "{{destination}}"          # Argo CD cluster name as registered
```

`bundleSlug` = overlay dir name (`<app>-test`, …). The `namespace` template
variable should resolve to `<app>-<stage>` (e.g., `myapp-test`, `myapp-production`).

Annotate

`kargo.akuity.io/authorized-stage: <app>:{{stage}}`

AppProject (namespace `argocd`): `sourceRepos: [<repo>]`, destinations
for every `{namespace, cluster}` pair, `sourceNamespaces: [<app>]`, and
one `destinationServiceAccounts` entry per stage namespace pointing at
`<app>-<stage>-sync`.

## Kargo promotions

```
Warehouse (git main + image tags ^sha-)
  │  auto
  ▼
test          overlay config/overlays/<app>-test
  │  auto     branch  stage/<app>-test
  ▼
staging       overlay config/overlays/<app>-staging
  │  manual   branch  stage/<app>-staging
  ▼
production    overlay config/overlays/<app>-production
              branch  stage/<app>-production
```

**ProjectConfig**

| Stage | `autoPromotionEnabled` | Freight source |
| --- | --- | --- |
| test | `true` | warehouse `direct: true` |
| staging | `true` | previous stage `test` |
| production | `false` | previous stage `staging` |

Warehouse subscriptions: git `NewestFromBranch` on `main`, plus one
`image` entry per promoted image (`NewestBuild`, `allowTagsRegexes: ["^sha-"]`).
Registry URL is the cluster pull URL (e.g. `cr.…`), not CI's push URL, if
those differ.

**Each Stage promotion** (same steps, different vars):

1. `git-clone` freight commit → `./src`; stage branch → `./out` (`create: true`)
2. `git-clear` `./out`
3. task `update-images` → `kustomize-set-image` on `./src/<overlayPath>`
4. `kustomize-build` that overlay → `./out`
5. `git-commit` / `git-push` the rendered YAML
6. `argocd-update` Application `<app>-<stage>` in namespace `<app>`

Shared PromotionTask `update-images` takes `vars.path`. Commit message:

`build: promote Freight ${{ ctx.targetFreight.name }} to <stage>`

Kargo and Argo need git credentials for `<repo>`. That is cluster config,
not files in the app repo.

## Cutover

Meta Application + ApplicationSet do nothing useful until the first
promote creates `stage/<app>-test` (auto) and so on.

Order the first rollout: app-of-apps (namespace, `<app>-sync`, RBAC) →
meta Application (ApplicationSet, Kargo CRs, stage namespaces, stage
accounts) → first promote. A meta Application syncing before `<app>-sync`
exists fails outright; that is the intended failure, not a reason to fall
back to the controller account.

Do **not** delete the old hub Application/ApplicationSet that still syncs
live workloads until:

1. Meta Application is healthy (Kargo CRs exist).
2. At least the first auto promote has created the stage branch the new
   ApplicationSet syncs.
3. The new Application owns the same resource names.

Deleting an ApplicationSet whose children have `prune: true` deletes
production. Preserve-or-disable prune on the old app first, or leave it
until the new app is syncing.

## Production-only

No test/staging cluster: one overlay, one Stage, warehouse `direct: true`,
`autoPromotionEnabled: false`. ApplicationSet has one list element.
Same dir layout; drop the extra overlay/stage files.

## Validate

```bash
kustomize build config/overlays/<app>-production
kustomize build argocd/<app>
```

Both must succeed before commit.
