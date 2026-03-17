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

## YAML
People hate on yaml, I don't see the issue with it (yet) and think it's a wonderful format. I use it for config files all the time, and a few actions.

Add a # to insert a comment anywhere in a line.
* is a wildcard, need to quote all values with it

### Data types
yaml has data types?

#### Primitives
It's got primitives like int, float, bool, string, datetime
```yaml
integer: 42
float: 42.0
string: a text value
boolean: true
null value: null
datetime: 1999-12-31T23:59:43.1Zinteger: 42
float: 42.0
string: a text value
boolean: true
null value: null
datetime: 1999-12-31T23:59:43.1Z
```

everything follows the `key: value` format to denote a variable and value relationship. I wonder if this allows for some sort of mathematical logic as well.

more on types: https://yaml.org/type

quotes are not needed, and escaping them is similar to normal programming languages (\ for ", ' for ')

String variables can also span multiple lines using the pipe operator and a four spaces indentation. The multiline text block can also contain line breaks and empty lines and continues until the next element:

```yaml
literal_block: |
    Text blocks use four spaces as indentation. The entire
    block is assigned to the key 'literal_block' and keeps
    line breaks and empty lines.
  
    The block continuous until the next YAML element with the same
    indentation as the literal block.
```

#### Complex data types (collections)
Lists (ordered list of items) and maps (nested).

Map
```yaml
parent:
  key1: value1
  key2: value2
  child:
    key1: value1
```

List
```yaml
sequence:
  - item1
  - item2
  - item3
```

or
```yaml
sequence: [item1, item2, item3]
```

## Triggers
Triggers initiate workflows. These are based on some events, scheduled runs or manual dispatch.
reference: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows

### Webhook triggers
The most common kind. Based on an event in Github (push, pull_request, issue, release). There's a bunch of filters that can help tune the granularity of running with a particular event, eg - issue status as filter.

### Scheduled triggers
use the same syntax as cron jobs - five fields representing minute, hour, day of month, month, day of week.
reference: https://pubs.opengroup.org/onlinepubs/9699919799/utilities/crontab.html#tag_20_25_07
```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of the month (1 - 31)
│ │ │ ┌───────────── month (1 - 12 or JAN-DEC)
│ │ │ │ ┌───────────── day of the week (0 - 6 or SUN-SAT)
│ │ │ │ │
* * * * *
```

A single workflow can be triggered by multiple schedule events. Access the schedule event that triggered the workflow through the github.event.schedule context. This example triggers the workflow to run at 5:30 UTC every Monday-Thursday, and 17:30 UTC on Tuesdays and Thursdays, but skips the Not on Monday or Wednesday step on Monday and Wednesday.

```yaml
on:
  schedule:
    - cron: '30 5 * * 1,3'
    - cron: '30 5,17 * * 2,4'

jobs:
  test_schedule:
    runs-on: ubuntu-latest
    steps:
      - name: Not on Monday or Wednesday
        if: github.event.schedule != '30 5 * * 1,3'
        run: echo "This step will be skipped on Monday and Wednesday"
      - name: Every time
        run: echo "This step will always run"
```

### Manual triggers
Use the `on: workflow_dispatch` trigger to allow running when manually dispatched.

Custom inputs for this trigger:
```yaml
workflow_dispatch:
  inputs:
    homedrive:
      description: 'The home drive on the machine'
      required: true
    logLevel:
      description: 'Log level'
      default: 'warning' 
      type: choice
      options:
      - info
      - warning
      - debug 
    tag:
      description: 'Apply tag after successfull test run'
      required: true 
      type: boolean 
    environment:
      description: 'Environment to run tests against'
      type: environment
      required: true
```

Can also trigger this through gh cli.

