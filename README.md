<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/banner-phone-dark.svg"><source media="(max-width: 640px)" srcset="assets/banner-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" alt="Task Platform deployment files. Argo CD copies the files from GitHub to a cluster. The boxes in the cluster are dashed because the app images are placeholders." width="100%"></picture>

Kubernetes and Argo CD files for [Task Platform](https://github.com/Tamore/ai-task-app), a small app that sends jobs to background workers.

**This is a draft, and it doesn't run the app yet.** The page, API and worker still use a placeholder image (`nginx:alpine`). I made it for a technical assessment, to practise this kind of setup, with AI coding assistance.

To try the real app, use Docker Compose in [ai-task-app](https://github.com/Tamore/ai-task-app#run-it).

## How it is meant to work

```mermaid
flowchart TB
    A[Change a file on GitHub] --> B[Argo CD notices the change]
    B --> C[Argo CD updates the cluster]
```

## What's here

| File | What it sets up |
|:--|:--|
| `argocd-app.yaml` | Tells Argo CD to follow the `k8s/` folder |
| `k8s/frontend.yaml` | The page, 1 copy (placeholder image) |
| `k8s/backend.yaml` | The API, 2 to 10 copies (placeholder image) |
| `k8s/worker.yaml` | The worker, 2 to 10 copies (placeholder image) |
| `k8s/mongo.yaml`, `k8s/redis.yaml` | The database and the queue, 1 copy each |
| `k8s/configmap.yaml`, `k8s/secret.yaml` | Settings and a sample secret |

## Known problems

- **Placeholder images:** the build in ai-task-app is supposed to fill in the real images, but it looks for image names that aren't in these files.
- **Storage:** MongoDB uses temporary storage, and Redis has none set up. If their pods are replaced, the data and waiting jobs are lost.
- **Scaling:** the number of workers depends on CPU use, not on how many jobs are waiting. A worker that is mostly waiting uses little CPU, so a long queue may not add more workers.
- **Secret:** the value in `secret.yaml` is a public sample. Don't use it for anything real.
- **Load:** I haven't tested how many jobs it can handle.

## Next steps

1. Use the real app images.
2. Give MongoDB and Redis permanent storage.
3. Add workers based on the length of the queue.
4. Stop a worker pod in the middle of a job and record what happens.
