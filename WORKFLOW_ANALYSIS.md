# Workflow Analysis

### 1. What triggers this workflow to run?
The workflow is triggered when code is **pushed to the `main` branch** or when a **pull request** targeting the main branch is opened or updated. This is specified under the `on:` section in the `deploy.yml` file, usually as:
```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
