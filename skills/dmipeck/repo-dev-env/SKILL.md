---
name: repo-dev-env
description: >-
  Set up a new or existing repo so Cursor worktrees inherit .env, .envrc,
  .kube, and .direnv from the root checkout, and the Nix dev shell provides
  kubectl, helm, argocd, and kargo. Use when adding .cursor/worktrees.json,
  linking those paths into a worktree, or adding those CLIs to a flake.
---

# Repo dev env

Apply both pieces. Keep existing setup commands and dev-shell packages.

## 1. Worktree bootstrap

`$ROOT_WORKTREE_PATH` is the primary checkout. On Unix, `setup-worktree-unix`
wins over `setup-worktree`. Put the commands on whichever of those already
runs; if neither exists, create `setup-worktree` as an array. If the chosen
key is a script path, append the same lines to that script.

Symlink `.env`, `.envrc`, and `.kube` when present. Copy `.direnv` when
present. `|| true` so a missing path does not fail setup under `set -e`.
`rm` `.direnv` before the copy so a second run does not nest it.

```json
{
  "setup-worktree": [
    "[ -e \"$ROOT_WORKTREE_PATH/.env\" ] && ln -sfn \"$ROOT_WORKTREE_PATH/.env\" .env || true",
    "[ -e \"$ROOT_WORKTREE_PATH/.envrc\" ] && ln -sfn \"$ROOT_WORKTREE_PATH/.envrc\" .envrc || true",
    "[ -e \"$ROOT_WORKTREE_PATH/.kube\" ] && ln -sfn \"$ROOT_WORKTREE_PATH/.kube\" .kube || true",
    "[ -e \"$ROOT_WORKTREE_PATH/.direnv\" ] && rm -rf .direnv && cp -a \"$ROOT_WORKTREE_PATH/.direnv\" .direnv || true"
  ]
}
```

Skip a command whose path is already linked or copied. Do not symlink
dependency trees.

## 2. Cluster CLIs

Add these nixpkgs attributes to `devShells.default` packages. Skip any
already present. The `helm` binary is the attribute `kubernetes-helm`.

- `kubectl`
- `kubernetes-helm`
- `argocd`
- `kargo`

No `flake.nix`: add this flake and run `nix flake lock`. Do not replace an
existing flake.

```nix
{
  description = "<project>";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-parts.url = "github:hercules-ci/flake-parts";
  };

  outputs =
    inputs@{ self, flake-parts, ... }:
    flake-parts.lib.mkFlake { inherit inputs; } {
      systems = [
        "x86_64-linux"
        "aarch64-linux"
        "x86_64-darwin"
        "aarch64-darwin"
      ];

      perSystem =
        { pkgs, ... }:
        {
          devShells.default = pkgs.mkShell {
            packages = with pkgs; [
              kubectl
              kubernetes-helm
              argocd
              kargo
            ];
          };
        };
    };
}
```

An existing `tools` or `packages` list gets the missing attributes appended.
Use that flake's nixpkgs input.

## 3. Check

Parse `.cursor/worktrees.json`. `nixfmt` the flake. From the repo root:

```bash
nix eval --impure --expr '
  let
    flake = builtins.getFlake (toString ./.);
    pkgs = flake.inputs.nixpkgs.legacyPackages.x86_64-linux;
  in map (n: "${n}:${pkgs.${n}.meta.mainProgram or "MISSING"}")
    [ "kubectl" "kubernetes-helm" "argocd" "kargo" ]
'
```

Expect `kubectl:kubectl`, `kubernetes-helm:helm`, `argocd:argocd`,
`kargo:kargo`. Do not build the CLIs. If the nixpkgs input is not named
`nixpkgs`, use that input instead.
