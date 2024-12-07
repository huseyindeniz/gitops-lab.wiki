## Quick Intro

- **Workflow**: A workflow is a collection of jobs that run based on a specific trigger. Conceptually, a workflow is a CI pipeline. Workflows are defined in YAML files.
- **Runner**: A runner is a compute machine where workflows are executed. These can be GitHub-managed runners or custom runners.
- **Job**: A job is set of steps that executes in a single runner workspace
- **Step**: A step is the lowest unit of functionality for GitHub Actions. It can be a command, a script, a JavaScript file, a Dockerfile, or a community action.

Sample Workflow

```yaml
name: Build Application Code

on: [push]

jobs:

  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v2
      - name: Install libraries
        run: pip install -r requirements.txt -t .

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
    ...
```

Community Actions => [Github Marketplace](https://github.com/marketplace)

