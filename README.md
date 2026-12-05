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

## How BreakLab is different

Tools such as Litmus and Chaos Mesh inject failures to test whether a
*system* survives them. BreakLab injects failures to train whether the
*engineer* can diagnose and repair them. The system under test is the
person, not the cluster.

That difference drives the design:

- **Practice, not chaos.** Drills are repeatable and deterministic: the
  same drill sets up the same broken state every time, so a skill can be
  practiced deliberately instead of observed once during a random
  experiment.
- **Verified outcomes.** BreakLab checks the state of the cluster to
  decide whether a drill is complete. It does not grade which commands
  were run, and it does not rely on self-assessment or a solutions page.
- **Local and disposable.** Drills run in a local lab cluster that
  BreakLab creates and cleans up. There is no production blast radius,
  no cloud account, and no staging environment to borrow.
- **Familiar tools.** The fix is applied with the same tools used in a
  real incident, such as `kubectl`. BreakLab sets up the failure and
  validates the result; the troubleshooting in between is the user's.

Tutorial platforms and exam simulators cover related ground, but they
typically run in a hosted environment and check answers, not cluster
state. BreakLab runs entirely on the user's machine and verifies the
repaired system itself.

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

![BreakLab high-level architecture](./BreakLab%20Architecture.svg)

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

