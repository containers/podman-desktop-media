# podman-desktop-media

Media assets (such as screenshots and videos) for Podman Desktop release notes, extensions, and related projects.

## Branch-Based Workflow

This repository organizes assets by branch rather than storing all project media on a single branch. Keeping assets separated per branch helps keep checkouts focused and makes it easier to discover media for a specific extension or feature:

- **`main`** holds general Podman Desktop assets, including screenshots and videos for release notes.
- **Topic/project branches** hold media assets scoped to a specific extension, integration, or workflow.

## Branches

| Branch | Description |
| --- | --- |
| [`main`](../../tree/main) | Default branch for general Podman Desktop media assets (e.g., release notes screenshots and videos). |
| [`ai-lab`](../../tree/ai-lab) | Media assets for AI Lab. |
| [`bootc-extension`](../../tree/bootc-extension) | Media assets for the Bootc extension. |
| [`design-assets`](../../tree/design-assets) | Design-related media assets. |
| [`developer-sandbox`](../../tree/developer-sandbox) | Media assets for Developer Sandbox. |
| [`kind`](../../tree/kind) | Media assets for Kind. |
| [`minikube`](../../tree/minikube) | Media assets for Minikube. |
| [`openshift-local`](../../tree/openshift-local) | Media assets for OpenShift Local. |
| [`openshift-local-davillan`](../../tree/openshift-local-davillan) | Personal branch (`davillan`) for OpenShift Local media assets. |
| [`postgresql`](../../tree/postgresql) | Media assets for PostgreSQL. |
| [`rhel-vms`](../../tree/rhel-vms) | Media assets for RHEL VMs. |
| [`thanks-workflow`](../../tree/thanks-workflow) | Media assets for the thanks workflow. |

## Which Branch to Use and Contribute To

- **General Podman Desktop & release notes assets:** Browse or open a pull request against `main`.
- **Extension- or project-specific assets:** Browse or open a pull request against the matching topic branch from the table above (avoid contributing shared assets to personal branches such as `openshift-local-davillan`).
- **New extension or project without a branch:** Coordinate with the maintainers to create a dedicated branch, and update this `README.md` on `main` so the new branch remains discoverable.

