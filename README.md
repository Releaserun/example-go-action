# ReleaseRun Action Example: Go

This repo shows how to use [ReleaseRun's GitHub Action](https://github.com/marketplace/actions/releaserun-stack-health-check) on a Go project.

## What it does

The action scans your `go.mod` and `Dockerfile`, checks every runtime against [ReleaseRun](https://releaserun.com) for:

- **Version freshness**
- **EOL status**
- **Known CVEs**
- **Overall health grade** (A through F)

Results show up as a PR comment. If anything scores below your threshold, the check fails.

## Setup

Copy `.github/workflows/stack-health.yml` into your repo. No API keys needed.

## Links

- [GitHub Action Marketplace](https://github.com/marketplace/actions/releaserun-stack-health-check)
- [ReleaseRun Tools](https://releaserun.com/tools/)
- [Badge Service](https://releaserun.com/badges/docs/)
