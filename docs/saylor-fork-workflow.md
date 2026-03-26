# Saylor Redash Fork Workflow

This repository is the Saylor-owned Redash application source. It stays separate from the deployment repository so application code, release images, and infrastructure changes can move independently.

## Repo Roles

- Source repo: `saylordotorg/redash`
- Local clone: `/Applications/MAMP/htdocs/n8n/redash-source`
- Deployment repo: `/Applications/MAMP/htdocs/n8n/modernization`

## Branch Strategy

- Base branch for the currently deployed line: `release/25.1.0-saylor`
- Feature branches: `feature/...` or `codex/...`
- Future upstream rebases: create a new branch such as `release/25.8.0-saylor` from the upstream tag, then port Saylor-specific changes forward

This keeps Saylor customizations separate from both course content and upstream `master`.

## Build Flow

Use the Jenkins pipeline in this repo to build a Redash image from your fork and push it to ECR.

- Jenkinsfile path: `Jenkinsfile`
- Default ECR repository: `redash-custom`
- Output artifact: `.image-ref`

Default image tags are generated as:

- `<package-version>-<branch>-<short-git-sha>`

Example:

- `25.1.0-release-25.1.0-saylor-a1b2c3d4e5f6`

## Deploy Flow

Deploy custom images from the deployment repo:

1. Run the Jenkins job for this source repo and collect the `.image-ref` artifact.
2. Run the deployment Jenkins job from `/Applications/MAMP/htdocs/n8n/modernization`.
3. Set:
   - `APP_NAME=redash`
   - `TARGET_ENV=dev`
   - `IMAGE_SOURCE=use_existing_ecr`
   - `IMAGE_REF=<value from .image-ref>`
4. Validate the image on `redash-dev` first.
5. Promote the same image ref to `prod` only after dev validation.

## Promotion Rule

Promote exact image refs, not rebuilt equivalents. That keeps dev and prod on the same bytes and makes rollback simpler.

## Upstream Sync Rule

When a newer upstream Redash version is ready:

1. Fetch upstream tags.
2. Create a new `release/<version>-saylor` branch from the upstream tag.
3. Merge or cherry-pick your Saylor-specific commits.
4. Build a new custom image from that new release branch.
5. Validate in `redash-dev` before touching prod.
