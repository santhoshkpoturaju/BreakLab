# BreakLab

> **Work in progress:** BreakLab is not ready to install or test yet.
> This notice will be removed when the initial version is ready for testing.

BreakLab aims to help engineers practice troubleshooting and fixing
Kubernetes issues in a local lab, before encountering them in live
environments.

Instead of waiting for an outage, users can work through repeatable drills
that introduce controlled failures into a disposable cluster. They can
investigate the symptoms, apply a fix using familiar tools such as `kubectl`,
and check whether the drill's objectives have been met.

BreakLab is intended for engineers learning Kubernetes troubleshooting and
teams looking to practice operational incidents.

## Objectives

- Practice diagnosing and resolving realistic Kubernetes issues.
- Run repeatable drills in a disposable local lab.
- Verify that a drill has been completed and explain what happened.
- Clean up lab resources when practice is finished.

## How a drill is intended to work

1. Create a disposable local lab.
2. Select a drill and let BreakLab set up the failure.
3. Investigate the symptoms and fix the issue using Kubernetes tools.
4. Ask BreakLab to validate the outcome.
5. Review the explanation and clean up the drill or lab.

For example, an initial drill could introduce a workload that is repeatedly
OOMKilled because its memory limit is too low. The user would investigate
the failure and restore a stable, working workload. Validation should focus
on the outcome, rather than requiring one specific command.

## Initial scope

The first version is planned for local Kubernetes clusters, starting with
[kind](https://kind.sigs.k8s.io/), and operational troubleshooting drills.
BreakLab will create and manage its own disposable lab rather than silently
using the current Kubernetes context. Users will be able to access the lab
with a dedicated kubeconfig.

Support for remote clusters and security or red-team drills is deferred.
BreakLab is not intended to inject failures into production environments in
the initial version.

## High-level design

BreakLab is planned around a CLI and a control plane:

- **CLI:** Lets users create labs, start drills, check results, and clean up.
- **BreakLab control plane:** Coordinates lab management, drills, and
  validation. This is separate from the Kubernetes control plane.
  - **Lab manager:** Creates and manages the local lab cluster.
  - **Drill engine:** Sets up and manages troubleshooting scenarios and
    provides their instructions.
  - **Validator:** Checks whether a drill's objectives have been met and
    reports the result.

The CLI and control plane are initially intended to run together, without
a REST server. A REST API may be considered later if additional clients are
needed. The proposed implementation uses Go, Cobra, and the Kubernetes Go
client.

## Safety

Drills are intended for disposable lab clusters, not live workloads.
BreakLab should verify the lab target before changing or deleting resources
and make cleanup explicit. A local cluster and namespace are not complete
security boundaries, so drills must also limit their resource consumption
and potential impact.

## Status

The project is in the design stage. The architecture and initial scope may
change as development progresses.

