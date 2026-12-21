# Nikolai Kalabin

**Security engineer, vulnerability management.** I build the pipelines that
turn OVAL and NVD feeds into detection logic a scanner can act on. The Linux
side is test stands: Ansible, Terraform, OpenStack.

The bio says SecMemOps and nothing else: security, memes, ops. Mostly the
first and the third.

## Currently

- Building a declarative pipeline that ingests vendor vulnerability feeds and
  emits normalized expertise data.
- Following [rclone #10642](https://github.com/rclone/rclone/issues/10642),
  where `--max-depth 0` means "unlimited" for `ls` and "top level only" for
  `copy`. A fix is up as [PR #10684](https://github.com/rclone/rclone/pull/10684)
  and is still being worked through.

## Upstream work

| Project | Change |
| --- | --- |
| [nano](https://github.com/madnight/nano/commit/7a3b2313ab6bd6c755547be44b3e12019238b2c5) | `display`: show the `</>` markers in inverse video also when the terminal has no colors. Sent as a patch, committed by the maintainer. |
| [ansible/ansible#88044](https://github.com/ansible/ansible/pull/88044) | `regex_replace`: report the real substitution count in the error |
| [PlakarKorp/plakar#2727](https://github.com/PlakarKorp/plakar/pull/2727) | man pages: spelling, grammar, and missing options |
| [netalertx/NetAlertX#1930](https://github.com/netalertx/NetAlertX/pull/1930) | GraphQL: `limit` was ignored when `page` was omitted |
| [endoflife.date](https://github.com/endoflife-date/endoflife.date/pulls?q=is%3Apr+author%3Ankalabin) | version commands for Prometheus, Grafana, Plesk and OpenSearch, so the site can read a version from a container |

[My vim #22189](https://github.com/vim/vim/pull/22189) I closed myself: the
maintainer opened [#22211](https://github.com/vim/vim/pull/22211) with the same
approach and wider coverage, and that is the right fix.

## What I run at home

One box, Proxmox underneath: an OPNsense VM doing routing and BGP, and a
five-node Kubernetes cluster for everything else. Cilium advertises pod
addresses over BGP through OPNsense, so services get routable LAN addresses
instead of port-forwards. Gateway API for ingress, Longhorn for storage with
two replicas per volume.

Two repositories hold the config:

- **[boutique-gitops](https://github.com/nkalabin/boutique-gitops)**: kustomize
  overlays for Online Boutique on that cluster. The manifests are upstream; the
  Cilium BGP, Gateway API and Longhorn wiring around them are mine.
- **[packer-cloud-image-builder](https://github.com/nkalabin/packer-cloud-image-builder)**:
  Packer templates for cloud images, with cloud-init and kickstart examples for
  Ubuntu, Debian and CentOS.

## How I work

I reproduce a defect before touching it, and fix the cause rather than the
symptom. When the change allows a test, I add one that fails without the patch.
Some fixes don't: documentation and terminal display often can't have one. If I
cannot verify something locally, I say so instead of guessing.

## AI use

I use AI tooling in my workflow and I say so. In practice that means: I pick
the defect, I verify the reproduction, and I run the tests before anything
goes upstream. If a change looks off, ask and I'll explain my reasoning.

## Contact

- Email: nkalabin@proton.me
- Issues and review comments on GitHub are fine.
