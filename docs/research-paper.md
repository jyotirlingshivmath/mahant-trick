# Mahant Trick: A Practical Workflow-Orchestration Method Using GitHub Actions

**Author:** Dr. Rajesh Kumar Tiwari “Ranjan”  
**Affiliation:** Mahant Jyotirling Shivmath Lucknow

## Author Profile

Dr. Rajesh Kumar Tiwari “Ranjan” holds an MBA in Information Systems and an Honorary Doctorate in Psychology. He is also recognized as an **India Book of Records (IBR) Achiever**, with the recorded achievement period 1985–2024 and confirmation dated 23 September 2025.

## Abstract

Modern software automation frequently depends on multiple workflows that must execute in a coordinated sequence. A common challenge arises when a downstream workflow does not start reliably through an ordinary trigger or when two independent automation tasks need to be connected without rewriting their underlying processing logic.

This paper documents a practical workflow-orchestration pattern named **Mahant Trick**. The method uses GitHub Actions’ existing `workflow_run` event to initiate a downstream workflow when a specified upstream workflow starts or completes. The downstream workflow then performs its own independent task using its existing code, credentials, configuration, and processing logic.

The paper explains the concept, implementation, practical demonstration, limitations, and security considerations. It distinguishes the named practical method from the underlying GitHub feature, which already exists as part of GitHub Actions.

**Keywords:** Mahant Trick, GitHub Actions, Workflow Orchestration, Workflow Automation, workflow_run, CI/CD, Event-Driven Automation.

## 1. Introduction

Automation projects often contain multiple workflows responsible for different tasks. These workflows may need to run in a particular order. For example, one workflow may prepare or process content, while another may publish or distribute the processed output.

Directly connecting every task can make automation systems complicated. Modifying a working workflow to accommodate another workflow may also introduce unnecessary risks.

A practical alternative is to use an existing successful or active workflow as the event source for another workflow.

The method documented in this paper is named **Mahant Trick**, after its originator, Dr. Rajesh Kumar Tiwari “Ranjan”.

## 2. Technical Background

GitHub Actions provides an event named `workflow_run`. It allows a workflow to respond to the execution of another workflow in the same repository.

Depending on the configured activity type, a downstream workflow can respond when the upstream workflow:

- Starts running (`in_progress`).
- Completes execution (`completed`).

The downstream workflow can also inspect the upstream workflow's conclusion and proceed only when the required condition is satisfied.

The `workflow_run` event is an existing GitHub Actions capability. Mahant Trick does not claim to have invented this event. It identifies a practical way of applying this capability as a reusable workflow-orchestration pattern.

## 3. The Mahant Trick Principle

The central principle is:

**Use a working workflow as the event source for another workflow, while keeping the downstream workflow's actual processing independent.**

The method follows these steps:

1. Identify an upstream workflow that reliably starts.
2. Configure a downstream workflow to listen for the upstream workflow through `workflow_run`.
3. Select the appropriate activity type: `in_progress` or `completed`.
4. Apply the necessary branch and success conditions.
5. Let the downstream workflow execute its own existing processing logic.

The upstream workflow acts as the trigger source. It does not need to perform the downstream task itself.

## 4. Implementation Example

A basic downstream workflow can use the following configuration:

```yaml
name: Mahant Trick Downstream

on:
  workflow_run:
    workflows:
      - "Upstream Workflow"
    types:
      - completed

jobs:
  downstream-task:
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'main'

    runs-on: ubuntu-latest

    steps:
      - name: Confirm upstream completion
        run: echo "Upstream workflow completed successfully."

      - name: Execute downstream task
        run: echo "Run the existing downstream processing logic here."
```

The workflow name must match the actual upstream workflow name. Additional repository-specific steps, permissions, secrets, and conditions must be configured according to the task.

For workflows that need to begin as soon as the upstream workflow starts, the activity type can instead be configured as:

```yaml
types:
  - in_progress
```

The appropriate choice depends on whether the downstream task requires the upstream workflow to finish first.

## 5. Practical Demonstration

A public demonstration repository was prepared:

https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick

The demonstration contains separate upstream and downstream GitHub Actions workflows.

In the recorded successful demonstration:

- Upstream workflow run ID: `49767287807`
- Downstream workflow run ID: `49767317471`
- The downstream workflow was initiated through the `workflow_run` event.
- The downstream verification job completed successfully.

The recorded runs can be examined here:

- Upstream: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/actions/runs/49767287807
- Downstream: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/actions/runs/49767317471

These run records demonstrate the event-based connection in the example repository. They do not establish that every possible workflow configuration or external service integration will work without additional setup.

## 6. Practical Application

The method can be useful in multi-stage automation systems.

For example, a content automation system may have one workflow that processes short videos and another that schedules or publishes them to a separate platform.

Instead of unnecessarily combining both processing systems, the downstream workflow can listen for the upstream workflow and then execute its own existing code.

An Instagram-to-LinkedIn scheduling arrangement is one illustrative application. Its actual operation depends on the queue, credentials, platform permissions, and implementation of the two workflows.

## 7. Limitations and Security Considerations

Mahant Trick is not a universal solution to every automation failure.

Important limitations include:

1. `workflow_run` is intended to connect workflows within the same repository.
2. Cross-repository orchestration requires a separate mechanism, such as an appropriately authenticated API dispatch.
3. A downstream workflow may need to check the upstream conclusion before proceeding.
4. Permissions and secrets must be configured carefully.
5. Untrusted code or artifacts from an upstream workflow must not be treated as safe merely because a downstream workflow was triggered.
6. GitHub Actions restrictions, concurrency settings, repository permissions, and workflow configuration can affect execution.
7. A workflow trigger does not guarantee that an external publishing service will accept or complete the downstream operation.

The method should therefore be implemented with explicit conditions, least-privilege permissions, and appropriate logging.

## 8. Conclusion

Mahant Trick documents a practical approach to connecting independent automation workflows through an existing workflow event.

Its central contribution is the operational pattern: use a working workflow as the trigger source for another workflow while preserving the downstream workflow's existing processing system.

The underlying `workflow_run` event belongs to GitHub Actions. The name Mahant Trick identifies the practical method and its documented application, rather than claiming ownership of or invention of GitHub's built-in event.

The public demonstration repository provides example configurations and recorded execution evidence so that other developers can examine and reproduce the approach.

## 9. Reproducibility Resources

Public source repository:

https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick

Useful resources:

- README: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/blob/main/README.md
- Core principle: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/blob/main/docs/core-principle.md
- Case study: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/blob/main/docs/case-study.md
- Troubleshooting: https://github.com/lettermanagementorthosgpgi-coder/Mahant-Trick/blob/main/docs/troubleshooting.md

## 10. Author Declaration

The author presents Mahant Trick as a named practical workflow-orchestration method based on the application of GitHub Actions capabilities.

The author does not claim to have created the `workflow_run` event or the GitHub Actions platform.

**Author:** Dr. Rajesh Kumar Tiwari “Ranjan”  
**Affiliation:** Mahant Jyotirling Shivmath Lucknow  
**Academic Qualification:** MBA (Information Systems)  
**Honorary Recognition:** Honorary Doctorate in Psychology  
**Record Recognition:** India Book of Records (IBR) Achiever
