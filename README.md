# asana-integration-demo

A demonstration repository integrating GitHub Actions with Asana task automation.

## Overview

This repository uses the [Asana comment-on-task GitHub Action](https://github.com/Asana/comment-on-task-github-action) to automatically link pull requests to Asana tasks. When a PR is opened, edited, or closed, the action posts a comment on the associated Asana task.

## Setup

1. Add your Asana personal access token as an organization secret named `ASANA_TOKEN`.
2. Include an Asana task URL in your pull request description.
3. The workflow will automatically detect and comment on the linked task.
