# asana-integration-demo

A demonstration repository integrating GitHub Actions with Asana task automation.

## Overview

This repository uses a direct Asana REST API call via GitHub Actions to automatically link pull requests to Asana tasks. When a PR is opened, edited, or closed, a comment is posted on the associated Asana task using a personal access token.

## Setup

1. Add your Asana personal access token as an organization secret named `ASANA_TOKEN`.
2. Include an Asana task URL in your pull request description.
3. The workflow will automatically detect and comment on the linked task.
