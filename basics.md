# Basics of GH Actions

The main unit of execution is a workflow, which is defined in a yaml file under the .github/workflows dir. Each workflow consists of multiple tasks (jobs) which in turn are composed of the smallest unit of execution (step).

Triggers initiate the workflow, in a manual or automated (based on some cron or action taken on the repo) manner. Jobs are executed on a workflow runner, which can be a machine or container with an installed runner service. GH Actions provides some runners, with an amount of actions minutes each month being free. Runners can also be self hosted, which provides greater flexibility on what environment we want the workflows to run in.

A job is composed of one or more steps that are executed sequentially. A step can take the form of a command line, script, or reusable step that is easily shareable, known as a GitHub Action.

GitHub workflows are intended to automate various tasks. In addition to pushing code, there are numerous triggers available. A workflow can be activated when a label is added to an issue, when a pull request is opened, or when a repository is starred. The following listing provides an example workflow that applies labels to opened or edited issues based on the content of the body of the issue.

```yaml
name: Issue triage
on:
  issues:
    types: [opened, edited]
 
jobs:
  triage:
    runs-on: ubuntu-latest
    steps:
      - name: Label issue
        run: |
          if (contains(github.event.issue.body, 'bug')) {
            echo '::add-labels: bug';
          } else if (contains(github.event.issue.body, 'feature')) {
            echo '::add-labels: feature';
          } else {
            echo 'Labeling issue as needs-triage';
            echo '::add-labels: needs-triage';
          }
```

Actions do not automatically checkout the code of your repo, as you might not need to know the code for some actions. Therefore, when you do need to use your code, use the checkout action to do so. This brings us to an important part - an action is essentially a composition of other actions, scripts and commands.

