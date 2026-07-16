# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the course material repository for "Kubernetes Temelleri" ("Kubernetes Fundamentals"), a Turkish-language Kubernetes training produced by ayti.tech. It is not a software project — there is no application code, build system, package manifest, linter, or test suite. The repository is a collection of:

- Topic folders, each with a `README.md` (in Turkish) explaining a concept or a set of `kubectl` commands, paired with example Kubernetes YAML manifests demonstrating that topic.
- `setup/README.md` — cluster bootstrap instructions (kubeadm, containerd, Calico CNI).
- `proje/` — a capstone exercise: `proje/README.md` states the assignment (build a 5-node RBAC'd cluster running WordPress+MySQL across `test`/`production` namespaces with ingress, affinity, taints, service accounts, etc.), and `proje/cozum/` contains the reference solution's YAML manifests.
- `monitoring/` — EFK (Elasticsearch/Fluentd/Kibana) and kube-prometheus-stack write-ups plus supporting manifests/images.
- `öğrenci ders notları/` ("student lecture notes") — supplementary notes contributed by course participants; treat as reference material, not canonical content.
- `toolbox.md` — curated list of external Kubernetes ecosystem tools (GUIs, distros, CLI helpers).

There are no commands to build, lint, or test this repository. "Running" the content means applying YAML manifests to a real or local Kubernetes cluster (e.g. via `kubectl apply -f <file>`) and observing the result — there is no CI pipeline here.

## Repository structure

Each top-level topic directory (e.g. `pod/`, `deployment/`, `service/`, `ingress/`, `rbac/`, `statefulset/`, `daemonset/`, `jobcronjob/`, `pvpvc/`, `storageclass/`, `secretconfigmap/`, `serviceaccount/`, `networkpolicy/`, `affinity/`, `tainttoleration/`, `requestlimit/`, `liveready/`, `imagesecret/`, `volume/`, `labelselector/`, `authetication/`, `servicemesh/`, `kubectl/`) corresponds to one lecture topic and generally follows this shape:

- `README.md` — starts with `# <Topic>` and a one-line "you can find files related to **topic** here" sentence, then a series of explanations separated by `***` horizontal rules. Each block is: a short Turkish explanation sentence, a fenced code block with the generic command template using `"placeholder"` quoting, then an `Ör:` (example) line with a concrete, runnable invocation. Some topics (`servicemesh/`, `rbac/`) are theory-only or stubbed and have little/no accompanying YAML.
- One or more `*.yaml` manifests illustrating the concept, named descriptively (e.g. `podlife1.yaml`, `serviceClusterIP.yaml`, `deployrolling.yaml`) rather than generically (`deployment.yaml`). Related variants are numbered or suffixed to show progression (e.g. `pod/podlife1.yaml` → `podlife4.yaml` for lifecycle hook stages, `deployment/deployrecreate.yaml` vs `deployment/deployrolling.yaml` for strategy comparisons).

Conventions to follow when adding or editing content:

- **Language**: All prose (README bodies, comments, explanations) is in Turkish. Keep new content in Turkish to match the rest of the course; only Kubernetes/YAML keywords and `kubectl` syntax stay in English.
- **README format**: Match the existing pattern — `# Title`, a one-line intro sentence, then `***`-separated sections each with prose + fenced command block + `Ör:` example(s). Don't switch to a different documentation style within a topic folder.
- **YAML style**: 2-space indentation, no trailing document markers, minimal/illustrative resource definitions (no unnecessary fields). Manifests are teaching examples, not production-hardened templates — don't add unrelated production concerns (resource limits, probes, etc.) to a manifest whose lecture topic is something else.
- **File naming**: lowercase, no separators, descriptive of the specific variant being shown (see examples above) — follow the existing naming style within a folder rather than introducing a new scheme.
- **Secrets in examples**: Some folders (e.g. `secretconfigmap/`) intentionally include plaintext example secrets/passwords (`password.txt`, `stringData` in `secret.yaml`) purely for teaching Kubernetes Secret objects. These are fake/sample values for a training exercise, not live credentials — do not "fix" them by removing the example, but don't introduce new real-looking secrets elsewhere.
- **New topics**: If adding a new lecture topic, create a new top-level folder mirroring the structure above (`README.md` + example manifests) rather than nesting it inside an existing topic.
