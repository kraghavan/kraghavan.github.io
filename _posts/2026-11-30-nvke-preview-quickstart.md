---
layout: single
title: "NVKE Preview, Hands-On: Three Quickstart Runs, Fifteen Predictions, No GPUs"
date: 2026-11-30
categories: [llm-infrastructure, kubernetes]
tags: [nvke, nvkr, nvidia, kubernetes, mock-nico, cluster-api, tilt, kind, reproducible-builds, vultr, sre]
series: "NVKE Preview, Hands-On"
series_part: 1
toc: true
toc_label: "On this page"
toc_sticky: true
excerpt: >
  NVIDIA announced NVKE and NVKR in public preview on 2026-11-10. I ran the
  local quickstart three times on a rented CPU VM, exercised the day-2 API,
  and built NVKR twice, scoring 15 predictions I'd written down beforehand.
  Here's what happened, including the predictions I got wrong.
---

On 2026-11-10, NVIDIA announced two open-source projects in public preview under Apache 2.0: **NVKE** (NVIDIA Kubernetes Engine) and **NVKR** (NVIDIA Kubernetes Recipes). Most of the coverage since then has been announcement recaps. The one hands-on account I found is Rafay's [Unboxing NVKE](https://rafay.co/ai-and-cloud-native-blog/rafay-is-bringing-nvidia-kubernetes-engine-nvke-into-its-kubernetes-as-a-service-k8s-offering), published the day before the announcement (Rafay is integrating NVKE into its product): a single run of the same local quickstart, with timings and a node-pool scale-up. I wanted something different: repeated runs, the day-2 API tested against what the docs promise, NVKR's build checked for reproducibility, and predictions written down before I started, so I could be held to them.

> **Preview disclaimer.** NVIDIA's own docs say: *"NVKE is available as a preview. APIs, configuration and behavior can change between releases, and we do not recommend NVKE for production workloads."* Everything below is about a preview build at a pinned commit, and may not hold for later releases.

**One thing up front: there are no GPUs in this post.** I used NVKE's `quickstart-local` path, which replaces NVIDIA Infra Controller (NICo) with **mock-NICo**, a simulator that answers the NICo API and starts each workload-cluster "node" as a Docker container. That makes NVKE something you can evaluate on one Linux machine with no GPU hardware and no NVIDIA account. It also means that nothing here tells you anything about real hardware, GPUs, real NICo, performance, scale, or production behaviour. I'll come back to exactly what the mock path *can't* tell you near the end.

What it can tell you: whether the documented quickstart works as written, how the management plane's API behaves on day 2, and whether NVKR's local build does what its docs say. I wrote down 15 predictions before the first run, committed them, and never edited them. The results: **12 pass, 2 miss, 1 not testable**, with one of those passes on shaky ground (more in the scorecard). The misses are below too.

All scripts, run data and the full results are in [gpu-labs/nvke-preview-quickstart](https://github.com/kraghavan/gpu-labs/tree/main/nvke-preview-quickstart).

---

## What NVKE and NVKR Are (and Aren't)

**NVKE is a management plane.** You run it in a management cluster, and it provisions isolated bare-metal GPU Kubernetes clusters (NVIDIA calls them workload clusters). Each one gets its own control plane, its own etcd and its own node pools. You request clusters through a REST API or the `nvkectl` CLI; NVKE asks for machines through CAPNICo (a Cluster API provider for NICo), NICo provisions the machines, and they join as nodes running `nvke-agent`. Nodes attest through SPIFFE/SPIRE using their TPM before they get join credentials. In the preview, NICo is the default infrastructure provider; the preview-status page says LaunchLayer is also supported once a deployment enables it (in my runs, `nvkectl get providers` listed it as `NOT-INSTALLED`).

**NVKE is not a GPU operator or a device plugin.** I've seen it described that way, but NVIDIA's README and docs are clear: the accelerated runtime inside each workload cluster (GPU Operator, Network Operator, DRA and friends) comes from a separate project, **AICR** (NVIDIA AI Cluster Runtime). GPU fault detection is another separate project, **NVSentinel**, which detects faults on a node and asks NVKE to remediate.

**NVKR builds things.** It builds node images and NVKE components from pinned inputs, and owns their build and release evidence. NVKE deploys those artifacts but has no runtime dependency on NVKR.

<figure style="max-width:900px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/llm-infrastructure/nvke-preview-quickstart-layer-stack.jpeg" alt="NVKE architecture layers: NVKE management plane and CAPNICo in the management cluster, workload clusters with their own control plane and nodes, NICo provisioning bare-metal machines underneath, NVKR building artifacts, AICR and NVSentinel as separate projects; mock-NICo replaces NICo in quickstart-local" style="width:100%;">
  <figcaption style="font-size:0.9rem;color:#888;">A management plane, not a GPU operator.</figcaption>
</figure>

---

## The Environment

| | |
|---|---|
| **VM** | Vultr `vx1-g-8c-32g`: 8 dedicated vCPU (AMD EPYC), 32 GB RAM, 256 GB block storage |
| **OS** | Ubuntu 24.04.5 (in-place upgrade; see below) |
| **Tools** | Go 1.27.4, kind v0.32.0, kubectl v1.36.0, Helm v4.2.4, Tilt v0.37.9, Docker 29.10.1 |
| **NVKE** | commit `9b78436` (2026-11-26) |
| **NVKR** | commit `30c7e9e` (2026-11-24) |
| **Path** | `quickstart-local` (mock-NICo, Tilt, kind) |

One environment oddity before the NVKE part even started: after I used Vultr's console *Change OS* to switch to 24.04, the console reported 24.04 but the VM still booted 22.04 (the cloud-init log said `26.1-0ubuntu1~22.04.1`). I can't tell whether the reinstall never ran or something else happened, so I upgraded in place.

Each experiment is a script. The quickstart script follows the docs step by step, times each stage, and **stops at the first failure without auto-fixing anything**. Any manual fix goes into a `fixes.tsv` log so it can be counted.

<figure style="max-width:900px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/llm-infrastructure/nvke-preview-quickstart-topology.jpeg" alt="quickstart-local topology on one VM: kind management cluster with nvke-controller and CAPNICo, Tilt, mock-NICo on the host at port 18080, workload node containers, and a local BGP peer; the host ufw firewall drops the probe from the kind pod to mock-NICo until a rule allows 172.16.0.0/12" style="width:100%;">
  <figcaption style="font-size:0.9rem;color:#888;">One VM, and one firewall rule the docs never mention.</figcaption>
</figure>

---

## Experiment 1 — The Quickstart, End to End

I ran [`02-e1-quickstart.sh`](https://github.com/kraghavan/gpu-labs/blob/main/nvke-preview-quickstart/scripts/02-e1-quickstart.sh), which follows `docs/get-started/quickstart-local.md`, three times. Run 1 was cold. For runs 2 and 3 I kept Docker images, the BuildKit cache and the Go module cache from the previous run, but ran the documented clean-up in between.

| Stage (seconds) | Run 1 (cold) | Run 2 (warm) | Run 3 (warm) |
|---|---|---|---|
| clone + inotify + host-up | 3 | 2 | 2 |
| build `nvkectl` | 24 | 7 | 1 |
| CAPNICo source | 1 | 1 | 0 |
| `make -C controller capd-up` | 288 | 147 | 138 |
| `tilt up` → all resources ready | 1,313 | 185 | 180 |
| `nvkectl create cluster` → `Provisioned` | 226 | 221 | 221 |
| `Provisioned` → all nodes `Ready` | 31 | 25 | 26 |
| **start → all nodes `Ready`** | **1,886** | **588** | **568** |
| documented clean-up | 78 | 79 | (kept for E2) |

These are wall-clock times on one VM, for one mock cluster (one control-plane node, one worker). They're not a benchmark.

The row I find most interesting is **create → `Provisioned`: 226, 221, 221 s.** NVKE's own provisioning time barely moved between runs. The whole cold/warm gap came from setup (image pulls and builds), not from NVKE.

As a sanity check, [Rafay's single run](https://rafay.co/ai-and-cloud-native-blog/rafay-is-bringing-nvidia-kubernetes-engine-nvke-into-its-kubernetes-as-a-service-k8s-offering) reports about 21 minutes from a fresh VM to a `Ready` cluster with two workers, including one-time image builds, and about three minutes to `Provisioned` for a second cluster once caches were warm. That's the same ballpark as my 221 s, on a different VM (16 GB RAM) with a different worker count, so I'd read it as "consistent" rather than as a comparison.

### What broke: a host firewall, not NVKE

Run 1 stalled at the Tilt stage. The `capnico-credentials` Tilt resource probes mock-NICo from a pod inside the kind cluster at `http://172.18.0.1:18080/healthz`. The probe timed out after 10 s, Tilt marked the resource failed, and `nvke-controller` sat in `waiting-for-dep`.

mock-NICo itself was fine: from the host, the same endpoint returned `{"status":"ok"}`. The cause was that **Vultr's Ubuntu image ships `ufw` active with `Default: deny (incoming)` and only 22/tcp allowed.** Traffic from pods to the host was being dropped silently.

The fix, logged in `fixes.tsv`:

```bash
ufw allow in from 172.16.0.0/12   # what I ran: broad, see below
tilt trigger capnico-credentials
```

The controller went green 46 seconds later. Runs 2 and 3 needed no fixes.

That rule is broader than it needs to be, and I should be precise about it. `172.16.0.0/12` is the whole 172.16–172.31 private range, not just the Docker and kind bridges, and it opens every port. It exposes nothing to the public internet, but on a cloud VM attached to a private network it would also admit other hosts in that range. A tighter rule would allow only the kind network (probably kind's default `172.18.0.0/16`, given the probe went to the gateway `172.18.0.1`; I didn't record the subnet) on mock-NICo's port, for example `ufw allow in from 172.18.0.0/16 to any port 18080 proto tcp`. **I didn't test that narrower rule**, and other host-side services in the quickstart (the BGP peer, the registry mirrors) may need their own rules, so check `docker network inspect kind` and the quickstart's port list before relying on it.

To be clear: **this is an environment issue, not an NVKE bug.** The quickstart's prerequisites cover free ports, the `tpm_vtpm_proxy` kernel module, inotify limits and outbound internet access, but they don't mention host firewalls. If your cloud image ships a default-deny firewall, you'll probably hit the same thing. Rafay's write-up hints at it too: its setup adds firewall rules accepting traffic from the Docker bridges (`docker0`, `br-+`) up front, without calling it out as a problem. A one-line note in the quickstart's prerequisites would save the next person some time.

### Smaller things worth knowing

- The documented clean-up leaves a BuildKit container (`buildx_buildkit_nvke-oci-archive0`) running.
- `nvkectl get providers` reports `nico CONFIGURED` with `NO-IDENTITY … create one to observe credential health`. The quickstart doesn't mention it, and nothing I did depended on it.
- `nvkectl create cluster` prints a trace ID with each request, which suggests request tracing is wired through. I didn't check where the traces go; that's Post 2's job.
- Run 3's first start was aborted about 30 s in. That was my mistake, not NVKE's. I cleaned up and restarted, so its `capd-up` may have been slightly warmer as a result.

<figure style="max-width:900px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/llm-infrastructure/nvke-preview-quickstart-e1-timeline.jpeg" alt="Stacked bar chart of the three quickstart runs: run 1 cold 1886 seconds dominated by a 1313-second Tilt stage that includes the firewall stall, runs 2 and 3 warm at 588 and 568 seconds; create-to-Provisioned is 226, 221 and 221 seconds in every run" style="width:100%;">
  <figcaption style="font-size:0.9rem;color:#888;">NVKE's part barely moved. Everything else was setup.</figcaption>
</figure>

---

## Experiment 2 — Day-2 Behaviours

[`03-e2-day2.sh`](https://github.com/kraghavan/gpu-labs/blob/main/nvke-preview-quickstart/scripts/03-e2-day2.sh) ran against run 3's cluster (one control-plane node, a `worker` pool with one node). For status codes I used raw `curl` calls to the API and also ran the matching `nvkectl` command. Every response body is saved in the repo.

**Every testable E2 prediction passed.** The interesting part is the detail.

### Validation: 400s that name the field (P1.3b)

Each invalid spec was a renamed copy of the working example, so no error could come from a name clash. My prediction listed four invalid cases; I tested the VIP one twice (inside the pod CIDR and inside the service CIDR), which makes five. All five returned 400, and the cluster count was 1 before and after. These are the messages verbatim:

| Spec | HTTP | Message |
|---|---|---|
| duplicate name | 400 | `A cluster already exists with the name "my-cluster"` |
| `controlPlaneConfig.maxSurge: 2` | 400 | `maxSurge should be max 1 for cluster-level control plane config` |
| `podCIDR` containing the VIP | 400 | `controlPlaneVIP "172.31.2.1" overlaps network.podCIDR "172.31.0.0/16"` |
| `serviceCIDR` containing the VIP | 400 | `controlPlaneVIP "172.31.2.1" overlaps network.serviceCIDR "172.31.0.0/16"` |
| `/23` pod CIDR, 3 workers | 400 | `network.podCIDR "10.200.0.0/23" provides 2 /24 node blocks, but 5 are required for 4 desired nodes plus 1 surge/headroom; choose a larger pod CIDR` |

These are good error messages. Each one names the field and the conflicting value, and the last one tells you what to do.

One small thing I noticed in the last message: the API docs describe the requirement as a /24 per desired node plus surge, but the message counts "plus 1 surge/headroom" for a spec that didn't set any surge. (The "4 desired nodes" is 3 workers plus the control-plane node.) So the check seems to reserve one block of headroom regardless. That's a reasonable choice, but the docs could say so.

### Concurrent updates: 409 that names the operation (P1.3)

I patched `enableEtcdEncryption: true` (200, status `Updating`), then immediately patched `enableCPNodeRecycling: true`:

```
HTTP 409
cluster update rejected: etcd_encryption in progress since 2026-11-29T23:57:54Z (enabling etcd encryption)
```

This is the response you'd hope for. It tells you *which* operation holds the lock and since when.

### PodDisruptionBudget drain: the 100-second rule, measured at 99 (P1.4)

The node-pool docs say NVKE deletes all pods on the node with no grace period if *"a pod that NVKE must evict is still on the node 100 seconds after the evictions start."* To check this, I put a pod behind a PDB that can't be satisfied (`minAvailable: 1`, one replica) and then deleted its node:

- `DELETE /api/nodes/<id>` → **202**
- node cordoned at +4 s
- pod gone at +103 s

That's **99 s from cordon to delete**, with ±2 s of polling resolution. My script starts the clock at cordon, which comes just before evictions begin, so the true eviction-to-delete time is a little under 99 s. Either way, it's within a second or two of the documented 100 s. The pool was back at its desired count, so no replacement node was created (still one worker 120 s later).

If you run workloads with strict PDBs on NVKE, this is the behaviour to plan around. The docs say it plainly ("Schedule the delete when the customer's disruption policy allows it"), and the implementation matched.

<figure style="max-width:760px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/llm-infrastructure/nvke-preview-quickstart-e2-pdb-drain.jpeg" alt="Timeline: DELETE node returns 202 at 0 seconds, node cordoned at 4 seconds, PDB-protected pod force-deleted at 103 seconds, 99 seconds after cordon, next to the documented 100-second rule" style="width:100%;">
  <figcaption style="font-size:0.9rem;color:#888;">Documented 100 seconds, measured 99.</figcaption>
</figure>

### The rest of E2

| ID | Test | Result |
|---|---|---|
| P1.5d | `nvkectl patch nodepool` accepts only `desiredNodeCount` | **Pass.** `maxSurge`, `recycleBudget`, `kubernetesVersion` all rejected with `validating patch: json: unknown field …`. The CLI rejects these before sending any request. |
| P1.5 | Auto mode marks nodes but never drains or deletes them | **Pass.** With `recycleBudget: 1` and pool `kubernetesVersion: 1.36.3` (both 200), the node got `markedForRecycling=True` and the condition `nvke.nvidia.com/NeedsRecycle=True` within 10 s. It was the same node, not cordoned and not deleted, 15 min later. Setting the pool to 1.36.3 was deliberate, to make the 1.36.4 node outdated. Note that the API accepted a pool version *below* both the node's and the control plane's. |
| P1.5b | A hand-removed node label is not re-applied | **Pass.** I removed `tier=compute` at 23:32:48; it was still absent at 23:42:53. |
| P1.5c | Lowering `desiredNodeCount` removes only pending nodes | **Pass, but only half tested.** Scaling 1→2 brought up a second worker (`Ready` in 55 s). Scaling back to 1 left both workers in place 300 s later, so running nodes are not removed. I could *not* test the other half, that pending nodes *are* removed, because mock nodes become `Ready` too fast to catch one pending. |
| P1.3c | An unknown release name is accepted, then fails later | **Not testable.** The mock-NICo spec passes machine templates through `infra` and has no `release` field. |

---

## Experiment 3 — Building NVKR Twice

[`05-e3-nvkr-build.sh`](https://github.com/kraghavan/gpu-labs/blob/main/nvke-preview-quickstart/scripts/05-e3-nvkr-build.sh) ran NVKR's documented `bash scripts/nvkr-quickstart.sh --install-go` twice from commit `30c7e9e`, each time in a fresh clone. Before build B, I cleared the Docker build cache (12.26 GB → 0 B), unused volumes, the Go build cache and NVKR's caches. I did **not** remove pulled base images.

| | Build A | Build B (caches cleared) |
|---|---|---|
| wall time | 204 s | 191 s |
| result | `status: complete`, `observed outputs: 3` | same |
| `nvkectl` binary | `0d433602…` | **identical** |
| source chart `nvke-controller-0.23.0.tgz` | `141622cb…` | **identical** |
| controller image `oci.tar` | `162edd40…` | **different** (`44b05757…`) |

The CycloneDX SBOMs list 168 components for the controller, 94 for `nvkectl` and 1 for the chart.

### Why the controller image differs (P1.6)

I went through the image layer by layer. The first 13 layers (the base image) are identical. The last 5 differ, at the same sizes (one is 4,336 vs 4,337 bytes). Every layer that differs carries **build-time timestamps on the directories it creates** (`usr/local/bin/`, `opt/spiffe/bin/`, `licenses/`, `profiles/`); for example, `licenses/` is `00:17:57` in A and `00:21:57` in B. The `controller` binary also keeps its build-time mtime (`00:17:54` in A). Every other file in those five layers is clamped to `1970-01-01` (I listed them in build A), and the image config's `created` field is pinned to the same value in both builds.

The extracted `controller` binary is **byte-identical** across the two builds, as are the `LICENSE`/`NOTICE` files in the smallest differing layer. So the payloads I compared reproduce, and the digest difference traces to archive metadata, principally directory timestamps. I didn't compare every file in every layer, so this isn't proof that the whole image is identical apart from timestamps. The image-bound chart differs as a knock-on effect, because it embeds the image digest.

<figure style="max-width:900px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/llm-infrastructure/nvke-preview-quickstart-e3-image-layers.jpeg" alt="Layer-by-layer comparison of two controller image builds: 13 identical base layers and 5 final layers that differ only by build-time directory and binary timestamps; the controller binary, nvkectl and the source chart are byte-identical" style="width:100%;">
  <figcaption style="font-size:0.9rem;color:#888;">Same binary, different timestamps.</figcaption>
</figure>

**This is an observation, not a defect.** NVKR doesn't claim reproducible builds. Its README says: *"Supported verification does not establish exact-byte reproduction."* For anyone who does want bit-for-bit images, the usual fix for this pattern is BuildKit's `rewrite-timestamp=true` with `SOURCE_DATE_EPOCH`. I haven't tested that here.

The local build output is also **unsigned**, as documented (P1.6b). There were 3 observed outputs, none of them a signature, and no signing fields in `lifecycle.json`. `sign/release` appears only in the printed graph of the hosted pipeline. My script flagged 12 "signature-like" filenames, but on inspection they were NVKE source files with "attestation" in their names (TPM tests, a DB migration), not signatures.

---

## The Scorecard

| | Pass | Miss | Not testable |
|---|---|---|---|
| E1 | P1.1 `Provisioned` before `Ready`<br>P1.2 first run needs a fix (caveat)<br>P1.8 cold ≥ 2× warm (caveat) | P1.1b gap ≥ 2 min<br>P1.2b cause is tool versions | |
| E2 | P1.3 409 on concurrent PATCH<br>P1.3b 400 on invalid specs<br>P1.4 PDB pod force-deleted ~100 s<br>P1.5 auto mode marks, never acts<br>P1.5b removed label not re-applied<br>P1.5c running nodes not removed (half tested)<br>P1.5d `patch nodepool` limits | | P1.3c unknown release |
| E3 | P1.6 image digests differ (narrowly)<br>P1.6b local build unsigned | | |
| **Total** | **12** | **2** | **1** |

These score my predictions, not NVKE: a miss means my mental model was wrong, not that the platform failed. That's 12 passes, but several of them come with caveats, and I'd rather spell those out than let the number do the talking. If you count P1.8 as inconclusive instead (see below), the tally is 11 pass, 2 miss, 1 inconclusive, 1 not testable.

**The two misses:**

- **P1.1b: "the `Provisioned` → all nodes `Ready` gap is at least 2 minutes."** The median was 26 s. P1.1 (that `Provisioned` comes *before* all nodes are `Ready`) passed in all three runs, but the gap was much shorter than I expected. The docs say this step *"usually takes a few minutes"*. On mock-NICo, where nodes are containers, it was well under one. I'd expect real hardware to look more like the docs, but I didn't measure that.
- **P1.2b: "if the first run needs a fix, the cause is tooling versions."** It wasn't. It was the host firewall.

**The caveats:**

- **P1.2 ("the first run needs a fix not in the doc") passes only on a technicality.** The fix was for Vultr's default firewall, not for anything in NVKE. By the rule I pre-registered, any manual fix not in the quickstart counts, so it counts. But it shouldn't be read as "the NVKE quickstart is broken".
- **P1.8 ("cold is at least 2× slower than warm") passes on raw numbers but isn't really settled.** On raw numbers it's 1,886 s vs a warm median of 578 s, which is 3.3×. But run 1's Tilt stage includes the firewall stall, and I didn't record when the probe first failed. I applied the fix 21 minutes after Tilt started, and the controller was ready 46 s later. If a stall-free cold Tilt stage were as fast as a warm one (~183 s), run 1 would have been about 758 s, or **1.3×**. If none of the 1,313 s was stall, it's **3.3×**. The true stall-free ratio is somewhere between those bounds.
- **P1.5c is half tested**, as described above.
- **P1.6 passes narrowly.** Two images differ, but `nvkectl` and the source chart are byte-identical, and the binary inside the differing image is identical too.

Both misses are in E1, and both are about the environment rather than NVKE.

---

## Where the Docs and the Code Disagree

Nothing here blocks anything, but a reader comparing pages will notice these. All of them are against the pinned commits (NVKE `9b78436`, NVKR `30c7e9e`); preview docs change quickly, so check current `main` before quoting them:

1. **Kubernetes 1.36.3 vs 1.36.4.** `supported-platforms.md` pins supported Kubernetes at 1.36.3. The quickstart builds and runs 1.36.4, and the nodes report `v1.36.4`. This is deliberate, and NVIDIA explains why in `cli/examples/nico-mock-cluster.yaml`: the version *"Matches the node image `make capd-up` builds … not the version the real-site examples use. Change this value and CAPD_KINDEST_NODE_TAG together."* It's still worth a line on the supported-platforms page.
2. **Go 1.27.2 vs 1.27.4.** NVKE's `supported-platforms.md` says NVKR pins Go 1.27.2 in `.go-version`. At NVKR commit `30c7e9e`, NVKR's `.go-version` says 1.27.4.
3. **"Forge".** The old name is still in the code path: the quickstart's CAPNICo credentials secret sets `apiName="forge"`.

None of these are surprising for a project a few weeks into a public preview.

---

## Two Things I Didn't Plan to Test

These weren't pre-registered, so treat them as notes rather than results.

**The etcd-encryption rollout didn't progress in 10 minutes.** After the `enableEtcdEncryption: true` patch from the 409 test, the cluster sat at `Updating` with `etcdEncrypted: false` and the same single control-plane node from 23:57:54 until at least 00:08:03. This cluster had one control-plane node, `maxSurge: 0` and `enableCPNodeRecycling: false`. The docs say that with recycling off, *"nodes that need replacement are reported as pending and wait for you"*, so this looks like documented behaviour, not a hang. I didn't test it further. If you try encryption on a single-control-plane cluster and nothing happens, this is probably why.

**DELETE isn't blocked by an in-progress update.** A second PATCH got a 409 during that `Updating` state, but `nvkectl delete cluster` was accepted, and the cluster was gone within one 10-second poll. That's arguably the right call (you usually want to be able to delete a stuck cluster), but it's an asymmetry worth knowing about.

---

## What These Results Mean for an Operator

If you're evaluating NVKE to run a managed GPU Kubernetes service, this is what I'd take from the runs above. Each point is scoped to what I measured or to what the docs say at the pinned commit.

1. **Budget setup separately from provisioning.** Cold start was dominated by image pulls, builds and (in run 1) the firewall stall. Once those were warm, create → `Provisioned` was 221–226 s in every run. If you're timing NVKE, time those two things separately.
2. **The disruption contract is finite.** A PodDisruptionBudget that can never be satisfied does not block a node deletion forever: the pod was force-deleted 99 s after cordon, against a documented 100 s. If you run NVKE for tenants, that window is part of what you're promising them, and it belongs in your maintenance policy, not just in the code.
3. **Auto mode marks; something else has to act.** The outdated worker got the `NeedsRecycle` condition within 10 s and was then left alone for 15 minutes, as documented. You need a process or a break-fix system (NVSentinel, or your own) that watches that condition and replaces nodes.
4. **Some control-plane changes may wait for a human.** In one unplanned observation, an etcd-encryption rollout on a single-control-plane cluster with recycling off sat in `Updating` for over 10 minutes; the docs say such replacements "wait for you". I didn't test this further, but it's worth knowing before you put security changes into a maintenance window.
5. **Artifact identity isn't binary identity.** Two clean NVKR builds produced the same `nvkectl` and the same controller binary, but different controller image digests. If your promotion or verification policy pins image digests, a local rebuild won't match; that's what the hosted pipeline's signed releases are for (not tested here).
6. **The management plane is its own dependency.** It's a Kubernetes cluster that provisions and operates the others. At the pinned commit, NVIDIA's preview-status page says it doesn't manage itself (no self-upgrade, scaling or node replacement), and that there's no management-plane upgrade procedure and no backup or restore procedure; the advice is to keep the bootstrap kubeconfig and etcd encryption key in secure storage. In the quickstart it's a single kind cluster, so I didn't test its availability or recovery at all. That deserves its own evaluation, separate from workload-cluster behaviour.

**One pattern, with a caveat.** Several of these behaviours lean the same way: NVKE surfaces state and waits rather than acting on its own. Auto mode marks outdated nodes but doesn't replace them, and the etcd-encryption rollout sat in `Updating` rather than replacing the only control-plane node. That would be a reasonable stance for expensive bare-metal fleets, but from the outside I can't tell design from preview incompleteness: NVIDIA's preview-status page lists "does not replace its running nodes" as a known limitation. There are also two clear exceptions: a PDB that can't be satisfied is overridden after 100 s, and a DELETE is accepted mid-update. What is consistent is the API's error reporting: 400s name the field (and usually the conflicting value), and 409s name the operation holding the lock and when it started.

---

## What Mock-NICo Cannot Tell You

This is the most important section for scoping everything above. The mock path tested the management plane's API, its validation and its orchestration logic against simulated machines. It did not test:

- **GPUs, or anything that runs on them.** No AICR runtime, no GPU Operator, no NVSentinel fault detection or remediation.
- **Real NICo or real bare-metal provisioning.** The `Provisioned` → `Ready` gap of ~26 s is a property of containers, not machines. The docs' "a few minutes" is probably closer to what real hardware does, but I haven't measured it.
- **Release and node-image handling.** The mock spec has no `release` field, so I couldn't test how NVKE handles an unknown release (P1.3c).
- **Pending-node behaviour.** Mock nodes are `Ready` too fast to observe the pending state that P1.5c's other half depends on.
- **Hardware node attestation.** Per the quickstart, the simulated nodes use the `tpm_vtpm_proxy` kernel module for their TPMs. SPIFFE/SPIRE attestation against a physical TPM on real machines is not something this setup can show.
- **Real networking.** The control-plane VIP was routed by a local BGP peer that Tilt started on the same host, not by a data-centre fabric.
- **Signing and release verification.** The local NVKR build is unsigned by design. The hosted pipeline that signs releases wasn't part of this test.
- **Performance, scale, or production readiness.** This was one VM and one tiny mock cluster, running a preview that NVIDIA explicitly says not to use in production.

So read the results as "the preview's API and orchestration logic behaved as documented on the mock path", not as "NVKE works on GPU clusters".

---

## Final Assessment

NVKE's local preview is a good way to evaluate its management-plane API, validation and workload-cluster orchestration without GPU hardware. Across three runs the quickstart was repeatable once a host-firewall issue (environmental, not NVKE's) was fixed, and every day-2 behaviour I tested matched the documentation wherever the docs make a claim (two details, the pod-CIDR headroom and an accepted version downgrade, go beyond what the docs say).

The interesting findings are in the operational details: a finite PDB window, auto mode that marks but never acts, a control-plane change that sat in `Updating` for over 10 minutes, and image digests that differ even when the binaries don't. None of that says anything about real bare-metal provisioning, attestation, networking or GPU workloads, and NVIDIA itself says the preview isn't for production.

My conclusion: NVKE is worth evaluating as a management-plane architecture, and the preview behaves the way its docs say it does. Before anyone builds a production service on it, the questions that matter most are the ones this setup can't answer, starting with how the management plane itself is upgraded and recovered.

---

## Next: Observability (Post 2)

Post 2 is about telemetry. NVKE's observability docs describe metrics and traces from the management plane (the trace ID that `nvkectl create cluster` prints is a hint), and the next question is how to get them into a vendor-neutral OpenTelemetry pipeline you control, and what you can and can't correlate once they're there. That's a separate run with its own pre-registered predictions, and I'll report the misses there too.

---

## The Scripts

Everything here, including the preflight and bootstrap scripts, the three
experiment runners, the predictions file and the per-run timing data, is in
[gpu-labs](https://github.com/kraghavan/gpu-labs/tree/main/nvke-preview-quickstart):

- [`predictions.md`](https://github.com/kraghavan/gpu-labs/blob/main/nvke-preview-quickstart/predictions.md): the 15 predictions, frozen before the first run
- [`RESULTS.md`](https://github.com/kraghavan/gpu-labs/blob/main/nvke-preview-quickstart/RESULTS.md): full results, including every miss
- [`scripts/`](https://github.com/kraghavan/gpu-labs/tree/main/nvke-preview-quickstart/scripts): preflight, bootstrap, E1–E3, teardown
- [`runs/`](https://github.com/kraghavan/gpu-labs/tree/main/nvke-preview-quickstart/runs): per-stage timings, timelines, fix logs, API response bodies and specs

If you run the quickstart on a different cloud or OS and get different
results, especially a different first-run failure, I'd like to hear about it.

---

## Sources

**Measured by me, this session:** every timing, status code, error message,
digest and verdict above. Vultr `vx1-g-8c-32g`, NVKE `9b78436`, NVKR
`30c7e9e`, `quickstart-local` with mock-NICo, 2026-11-29/30.

**Other hands-on account, cited not reproduced:** [Rafay, Unboxing NVKE](https://rafay.co/ai-and-cloud-native-blog/rafay-is-bringing-nvidia-kubernetes-engine-nvke-into-its-kubernetes-as-a-service-k8s-offering) (vendor post, 2026-11-09), single run of the same quickstart.

**Quoted from NVIDIA, not reproduced:** the preview disclaimer, the
documented 100 s drain rule, the auto-mode and node-pool behaviour I tested
against, and the supported-platforms pins.

**Primary sources:**
[NVKE repository](https://github.com/dsx-ai-factory/nvke) ·
[Quickstart: evaluate locally with mock-NICo](https://github.com/dsx-ai-factory/nvke/blob/9b78436703480fc0de09705a0bcb99e8cc4040ce/docs/get-started/quickstart-local.md) ·
[Preview status and known limitations](https://github.com/dsx-ai-factory/nvke/blob/9b78436703480fc0de09705a0bcb99e8cc4040ce/docs/overview/preview-status.md) ·
[Supported platforms](https://github.com/dsx-ai-factory/nvke/blob/9b78436703480fc0de09705a0bcb99e8cc4040ce/docs/overview/supported-platforms.md) ·
[Manage node pools](https://github.com/dsx-ai-factory/nvke/blob/9b78436703480fc0de09705a0bcb99e8cc4040ce/docs/workload-clusters/node-pools.md) ·
[NVKR repository](https://github.com/dsx-ai-factory/nvkr) ·
[NVKR quickstart](https://github.com/dsx-ai-factory/nvkr/blob/30c7e9eff4c6af5924fd401552bb86f1f394ff47/docs/quickstart.md)

---

*Experiments run on Vultr, vx1-g-8c-32g CPU VM (no GPUs), NVKE `9b78436`,
NVKR `30c7e9e`, `quickstart-local` with mock-NICo. NVKE and NVKR are in
public preview and not recommended by NVIDIA for production use. Platform
engineer with 11+ years in distributed systems going deep on LLM serving
infrastructure.*

*[GitHub](https://github.com/kraghavan) · [LinkedIn](https://linkedin.com/in/karthikaraghavan)*
