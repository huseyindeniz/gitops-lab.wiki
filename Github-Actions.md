## Quick Intro

- **Workflow**: A workflow is a collection of jobs that run based on a specific trigger. Conceptually, a workflow is a CI pipeline. Workflows are defined in YAML files.
- **Runner**: A runner is a compute machine where workflows are executed. These can be GitHub-managed runners or custom runners.
- **Job**: A job is set of steps that executes in a single runner workspace
- **Step**: A step is the lowest unit of functionality for GitHub Actions. It can be a command, a script, a JavaScript file, a Dockerfile, or a community action.

Sample Workflow

```yaml
name: Build Application Code # name of the workflow

on: [push] # trigger of the workflow

jobs:

  build: # job name
    runs-on: ubuntu-latest # runner
    steps: # job steps
      - name: Check out code
        uses: actions/checkout@v2 # community action
      - name: Install libraries
        run: pip install -r requirements.txt -t . # command 

  test: # job name
    runs-on: ubuntu-latest # runner
    needs: build # depends on the previous job
    steps:
    ...
```

Community Actions => [Github Marketplace](https://github.com/marketplace)

### Custom Runners

You can use your runner by adding it to your repo. Instructions are under Settings>Actions/Runners

When you start your runner, it listens your repo for triggers. When relevant event triggered it runs like other runners.


---

### Links

- [Github Actions Documentation](https://docs.github.com/en/actions)