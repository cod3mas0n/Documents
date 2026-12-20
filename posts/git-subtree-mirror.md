---
title: Mirror a Repository into a Subdirectory with Git Subtree
published: true
description: Git Subtree can keep one repository synchronized inside a subdirectory of another repository.
tags: git
---

Git Subtree can keep one repository synchronized inside a subdirectory of another repository while preserving the source repository's commit history. This is useful when a project needs to be published as part of a larger repository without creating a separate destination repository.

In this example, `source` is the upstream repository, `destination` is the repository that contains the mirror, and `path/to/project` is the destination subdirectory.

### Initial setup

Git Subtree is included with current Git installations.

```bash
git subtree --version
# In Fedora install it
dnf install git-subtree
```

Clone the destination repository, add the source as a remote, and import its history:

```bash
git clone https://github.com/USER/DESTINATION.git
cd DESTINATION

git remote add source https://gitlab.example.com/GROUP/SOURCE.git
git fetch source main
git subtree add --prefix=path/to/project source main
git push origin main
```

> Don't use `--squash` when the source commit history must remain available in the destination repository.

Destination repository layout:

```tree
DESTINATION/
├── Ansible-Inventories
├── Custom-Dockerfiles
├── gitlab-configs
├── Jfrog
├── rancher
├── README.md
├── Shell-Scripts
└── SOURCE # The Source repository as a directory
```

### Synchronize later changes

Whenever the source changes invoke:

> The destination working tree should be clean before running the pull. Resolve any conflicts locally, then push the result.

```bash
git fetch source main
git subtree pull --prefix=path/to/project source main
git push origin main
```

To automate procedure, save the commands as a script such as `sync-subtree.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

subtrees=(
  "source|projects/app|main"
  "source|projects/tools|main"
  "another-source|vendor/library|main"
)

for entry in "${subtrees[@]}"; do
  IFS='|' read -r remote prefix branch <<< "$entry"

  git fetch "$remote" "$branch"
  git subtree pull \
    --prefix="$prefix" \
    "$remote" "$branch"
done
```

```bash
chmod +x sync-subtree.sh
./sync-subtree.sh

git push origin main
```

The source repository remains the source of truth. Treat the mirrored directory as a one-way sync, while the rest of the destination repository can continue to be maintained independently.
