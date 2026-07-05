# MOS Helm

mos-helm provides a **MOS plugin** that integrates the `helm` (the package
manager for Kubernetes) into the MOS ecosystem.

---

## Overview

This repository contains the **MOS plugin implementation**, optional helper
functions and configuration files (such as `settings.json`).

The plugin downloads the `helm` binary and keeps it up to date. It relies on the
Kubernetes (k3s) plugin for cluster access: the k3s kubeconfig
(`/etc/rancher/k3s/k3s.yaml`) is symlinked to `/root/.kube/config` so that
`helm` (and `kubectl`) can find it automatically.

### Binary Source

- helm: [https://github.com/helm/helm](https://github.com/helm/helm)
- Binaries: [https://get.helm.sh](https://get.helm.sh)

---

## Build & Automation

This repository includes a **GitHub Actions workflow** used to build and package
the plugin and its associated components for MOS.

The build process is fully automated and produces artifacts that can be
installed through the MOS Hub.

---

## Licensing

The contents of this repository (plugin code, build scripts, configuration,
and automation) are licensed under **GPL-3.0**.

`helm` itself is licensed under its respective upstream license.

---

## Third-Party Software

This repository builds and packages third-party open-source software.
Packaged components remain licensed under their original upstream licenses.

Refer to `THIRD_PARTY.md` for details.
