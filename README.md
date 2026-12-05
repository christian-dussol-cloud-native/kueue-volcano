# Kueue and Volcano Learning Resources

> Educational repository for learning gang scheduling and batch admission on Kubernetes with Kueue and Volcano

Part of **CNCF Project Focus** series, exploring cloud-native technologies in depth. Episode #9 closes the Cloud Native AI Infrastructure arc.

## About This Repository

This repository accompanies the episode on **gang scheduling**: starting a job's pods on an all-or-nothing basis, so that no half-started job holds GPUs it cannot use. Three components can enforce that rule, each in its own way:

- **Kueue**, a Kubernetes subproject owned by SIG Scheduling, decides when a job may start and on which resources. kube-scheduler still picks the node.
- **Volcano**, a CNCF Incubating project, is a separate scheduler that places a job's pods as one group.
- **kube-scheduler** can now place a group of pods in one decision, in beta and behind a feature gate.

**Labs.** This episode uses the official quick starts rather than a lab of my own: the Kueue Quick Start ([kueue.sigs.k8s.io](https://kueue.sigs.k8s.io)) and the Volcano Quick Start, Deploy a Volcano Job ([volcano.sh](https://volcano.sh)).

### [carousel/](./carousel)

The episode carousel: [CNCF Project Focus #9: Kueue and Volcano](./carousel/cncf-project-focus-09-kueue-volcano.pdf)

## Licenses

Code (manifests, scripts, configuration) is licensed under the [Apache License 2.0](./LICENSE). Documentation and the carousel are licensed under [CC BY-SA 4.0](./LICENSE-content).

## 👤 Author

[Christian Dussol](https://www.linkedin.com/in/christiandussol/)

---

**Part of CNCF Project Focus series**, Episode #9: Kueue and Volcano
