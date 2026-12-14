# KubernetesSubmissions configuration

The Kubernetes configuration of the course project in my
[DevOps with Kubernetes 2026](https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes-2026)
submissions. The code, the Dockerfiles and the GitHub Actions are in
[henrihgamache/KubernetesSubmissions](https://github.com/henrihgamache/KubernetesSubmissions) (exercise 4.10:
separate repositories for code and configuration).

ArgoCD follows this repository. The code repository's workflow commits new image tags here:
into `environments/staging` after every push to its main branch, and into
`environments/production` after every pushed tag.

## Folders

- `manifests/`: the project's manifests, one Kustomize piece per folder
  (`todo_app`, `todo_backend`, `todo_backend_backup`, `todo_reminder`, `todo_broadcaster`, `volumes`)
- `environments/base`: what both environments share
- `environments/staging`: namespace `staging`; the broadcaster only logs, no database backup
- `environments/production`: namespace `production`; messages go to the chat, daily backup
- `argocd/`: the ArgoCD Applications for both environments
- `namespaces/`: the namespaces `staging` and `production`

The Secrets (database password, chat webhook address, backup key) are not here: they are applied
by hand, outside ArgoCD.
