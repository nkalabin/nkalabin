# Nikolai Kalabin

**Vulnerability management.** OVAL and NVD feeds, detection logic for installed
software, and the pipelines that turn vendor advisories into something a
scanner can act on. The Linux side is test stands: Ansible, Terraform,
OpenStack.

SecMemOps, if the word looks made up: security, memes, ops. Mostly the first
and the third.

## Currently

- Building a declarative pipeline that ingests vendor vulnerability feeds and
  emits normalized expertise data.
- Sending small fixes upstream when I find something reproducible.

## Upstream work

| Project | Change |
| --- | --- |
| [nano](https://github.com/madnight/nano/commit/7a3b2313ab6bd6c755547be44b3e12019238b2c5) | `display`: show the `</>` markers in inverse video also when the terminal has no colors. Sent as a patch, committed by the maintainer. |
| [ansible/ansible#88044](https://github.com/ansible/ansible/pull/88044) | `regex_replace`: report the real substitution count in the error |
| [PlakarKorp/plakar#2727](https://github.com/PlakarKorp/plakar/pull/2727) | man pages: spelling, grammar, and missing options |
| [endoflife.date#10037](https://github.com/endoflife-date/endoflife.date/pull/10037) | OpenSearch: bump to 2.19.5, which had shipped but had no GitHub release |
| [endoflife.date#9984](https://github.com/endoflife-date/endoflife.date/pull/9984), [#9983](https://github.com/endoflife-date/endoflife.date/pull/9983), [#9982](https://github.com/endoflife-date/endoflife.date/pull/9982), [#9949](https://github.com/endoflife-date/endoflife.date/pull/9949) | version commands for Prometheus, Grafana, Plesk, OpenSearch, so the site can read a version from a container |

Open:

| Project | Change |
| --- | --- |
| [netalertx/NetAlertX#1930](https://github.com/netalertx/NetAlertX/pull/1930) | GraphQL: `limit` was ignored when `page` was omitted |

Closed after a maintainer superseded it:

| Project | Change |
| --- | --- |
| [vim/vim#22189](https://github.com/vim/vim/pull/22189) | `getinfo()`: read defaults through `stropt_get_default_val()`. The maintainer opened [#22211](https://github.com/vim/vim/pull/22211) to widen the fix to all option types, so I closed mine. |

## What I run at home

One box, Proxmox underneath: an OPNsense VM doing routing and BGP, and a
five-node Kubernetes cluster for everything else. Cilium advertises pod
addresses over BGP through OPNsense, so services get routable LAN addresses
instead of port-forwards. Gateway API for ingress, Longhorn for storage with
two replicas per volume.

[boutique-gitops](https://github.com/nkalabin/boutique-gitops) is the
infrastructure for that cluster, laid out as kustomize overlays. The Online
Boutique manifests inside it are upstream; the networking, storage and routing
around them are mine.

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
