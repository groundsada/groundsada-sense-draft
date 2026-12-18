---
layout: article
title: "SENSE in use for SC26"
date: 2026-12-11 12:00:00 -0600
summary: "How SENSE managed nine wide-area circuits carrying 14.71 PB at SC26 in Chicago across Caltech, StarLight, Ciena, and the SCinet NRP cluster, supporting Rucio/XRootD transfers, distributed LLM serving, and Kubernetes-native P4 networking."
description: "How SENSE managed nine wide-area circuits carrying 14.71 PB at SC26 across Caltech, StarLight, Ciena, the SCinet NRP cluster, and four NRE demonstrations."
author: SENSE team
blog_type: News
category: news
categories: [news]
permalink: /blog/sense-in-use-for-sc26/
image:
  path: /assets/images/sc26/sense-in-use-sc26-cover.png
  width: 1280
  height: 720
  alt: ESnet SENSE wide-area research network paths converging on SCinet in Chicago
cover: /assets/images/sc26/sense-in-use-sc26-cover.png
cover_alt: "ESnet SENSE wide-area research network paths converging on SCinet in Chicago"
cover_width: 1280
cover_height: 720
video: /assets/videos/sense_sc26_narrated.mp4
video_poster: /assets/images/sc26/sense-sc26-poster.png
video_width: 2560
video_height: 1440
video_caption: "Narrated walkthrough of SENSE at SC26 (2 min 31 s): the SCinet NRP cluster, the WC30 Data Tsunami, NRE-122, NRE-106, NRE-107, NRE-108, and live circuit monitoring."
---
At [Supercomputing 2026 (SC26)](https://sc26.supercomputing.org/) in Chicago, [SCinet](https://sc26.supercomputing.org/scinet/), the conference's volunteer-built research network, carried 103.20 PB across 39 wide-area circuits during its capture window (October 29 – November 19). SENSE managed nine of those circuits, carrying 14.71 PB (14.3% of the total): `WC09`, `WC15`, `WC26`, `WC30`, `WC31`, `WC34`, `WC35`, `WC36`, and `WC58`. Six terminated at Caltech booth #5438 (`WC26`, `WC30`, `WC31`, `WC34`, `WC35`, and `WC36`, carrying 6.11 PB between them), two served StarLight booth #3651 (`WC09` and `WC15`, which includes the StarLight end of the `WC30` Data Tsunami), and one (`WC58`) was a Ciena NRE-141 all-optical coherent-pluggable demonstration. The remaining 30 circuits were provisioned by SCinet directly.

This post covers those nine SENSE-managed circuits, the SCinet NRP cluster, and the [Network Research Exhibition (NRE)](https://sc26.supercomputing.org/scinet/network-research-exhibition/) demonstrations that ran across them.

<!--more-->

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable architecture diagram of SENSE at SC26 with SCinet">
    <img src="{{ '/images/sc26/sense-at-sc26-architecture.jpg' | relative_url }}" alt="SENSE at SC26 with SCinet architecture diagram showing the nine SENSE-managed circuits across Caltech booth 5438, StarLight booth 3651, Ciena booth 5035, and the SCinet NOC 3034 Cisco 8100 switch and UCS GPU blades" width="2720" height="1530" loading="lazy">
  </div>
  <figcaption>SENSE-managed wide-area circuits and show-floor endpoints across Caltech booth #5438, StarLight booth #3651, Ciena booth #5035, and the SCinet NOC #3034 <a href="https://nrp.ai/">National Research Platform (NRP)</a> cluster.</figcaption>
</figure>

## The nine SENSE-managed circuits and the SCinet NRP cluster

In SCinet NOC (#3034), a Cisco 8122-64EH-O (8100 Series) 800G switch running open-source SONiC and two Cisco UCS X210c M8 GPU blades (`2× NVIDIA L40S` in one, `2× NVIDIA H100 NVL` in the other, each with two 100G links), together with three 400G Caltech servers in booth #5438, joined NRP's Nautilus Kubernetes cluster across 129 sites and more than 80 institutions. Registered as a SENSE site (`NRM_SC26`), the switch accepted research VLANs automatically and reached a 3.18 Tbps five-minute peak in SENSE counters.

Across the show floor, the nine SENSE-managed circuits carried 14.71 PB:

| Circuit | Show-floor endpoint and VLANs | Speed | Volume | What it carried |
|:--|:--|--:|--:|:--|
| `WC26` | Caltech #5438 (`5438-M`, VLANs 2830–2834, 2900–2901) | 400G | 409.63 TB | AmLight and FABRIC paths (NRE-119, NRE-123) |
| `WC30` | Caltech #5438 (`5438-T`, VLANs 2400–2419) | 400G | 996.25 TB | Data Tsunami: eight paths from four Internet2 cities |
| `WC31` | Caltech #5438 (`5438-Q/U`, VLANs 3000–3029) | 800G | —¹ | NRP SENSE paths via the booth SENSE router |
| `WC34` | Caltech #5438 (`5438-C`, VLANs 1790–1799) | 400G | 1,404.08 TB | Caltech Supermicro node and booth DTN |
| `WC35` | Caltech #5438 (`5438-D`, VLANs 3600–3609) | 400G | 1,406.86 TB | `nrp-caltech-02` and `nrp-gpu-01/02` (NRE VLANs 3605, 3608, 3609) |
| `WC36` | Caltech #5438 (`5438-E`, VLANs 3120–3139) | 400G | 1,586.65 TB | NOC GPU-blade paths to UC San Diego (140.2 TB) and Ann Arbor (177.1 TB) |
| `WC09` | StarLight #3651 | — | ~8.60 PB² | StarLight international exchange traffic (one of 19 circuits; 56.12 PB booth total) |
| `WC15` | StarLight #3651 (`scn-sw-cena-4`) | — | (with `WC09`)² | StarLight exchange traffic, including the StarLight end of `WC30` |
| `WC58` | Ciena #5035 (NRE-141) | Layer 1 | optical³ | WaveLogic 6 Nano 135 Gbaud coherent pluggable all-optical path |

1. `WC31` carried 308.59 TB counted on the SCinet Nokia router port (`scn-rtr-noka-1 eth-1/25`) facing the Caltech SENSE router (`5438-Q`); no WAN-side port volume is reported for it.
2. Together `WC09` and `WC15` accounted for the remaining ~8.60 PB of SENSE-managed volume outside Caltech booth #5438 (whose six SENSE circuits totaled 6,112.06 TB, out of about 43.30 PB across all booth circuits).
3. `WC58` was an all-optical Layer 1 demonstration (Ciena NRE-141) recorded via Ciena's optical records rather than SCinet's Layer 2/Layer 3 circuit export.

Over the five conference days the two Cisco NOC blades carried 329 TB across their host interfaces, while two workflows stood out on the show-floor fabric:

- **WC30 Data Tsunami.** One SCinet circuit carried eight SENSE paths from four Internet2 cities—StarLight Chicago, Minneapolis, Dallas, and Denver—into a single Caltech server, reaching 559.9 Gbps simultaneously across both directions (`365.3 Gbps` inbound and `194.6 Gbps` outbound) and moving 996.25 TB (~1.00 PB) over the capture window.
- **NRE-122 workflow transfers.** On the two Cisco blades, 317.3 TB crossed dedicated SENSE VLANs (`140.2 TB` from `nrp-gpu-01` to UC San Diego and `177.1 TB` from `nrp-gpu-02` to Internet2 Ann Arbor) alongside verified CERN CMS XRootD and Rucio data-movement jobs, where Rucio and the Data Movement Manager (DMM) bind priority transfers to SENSE paths and fall back to default routing automatically. See [Customized End-to-End Services for Science Workflows via SENSE]({{ '/blog/customized-end-to-end-services-sense-sc26/' | relative_url }}) for the accompanying theater talk.

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable chart of Caltech booth 5438 circuit volumes and WC30 simultaneous throughput">
    <img src="{{ '/images/sc26/fig_caltech_tsunami_and_wan_challenge.png' | relative_url }}" alt="Caltech booth 5438 circuit volumes from October 29 to November 19 alongside simultaneous WC30 throughput by Internet2 city" width="3079" height="1063" loading="lazy">
  </div>
  <figcaption>Caltech booth #5438 circuit volumes from October 29 to November 19 with SENSE-managed circuits marked (left), and simultaneous throughput on WC30 by Internet2 city (right).</figcaption>
</figure>

## NRE-106: one 501B model across two sites

NRE-106 tested where to split a language model too large for one site. Using vLLM and NVIDIA NIXL over TCP, it served `Reflection Beam 1.0` (a 501.3-billion-parameter sparse mixture-of-experts model with 23.4B active parameters) across `8× A100-80GB` nodes at UC San Diego / SDSC and Internet2 MACC in Ann Arbor. SENSE connected the two sites with a 90 Gbps `guaranteedCapped`, 50.9 ms Layer 2 circuit across seven hops and four network operators (NRP SDSC, OASIS, FABRIC, and Internet2 AL2S), exposed into pods by SiteRM as Multus `macvlan` (`net1`) interfaces.

Across 58,236 requests, the study compared layer pipelining against prefill/decode disaggregation at 8,000-token prompts and 16 concurrent requests:

| Architecture | 8k-prompt token latency | 1× bandwidth cap |
|:--|--:|:--|
| One site (8× A100) | 212 ms | not applicable |
| Layers split across sites | stalled near 210 ms | 16 of 16 requests failed |
| Prompt processing and generation split across sites | 12 ms | 62% of throughput kept, no failures (single run) |

- **Splitting layers across the wide area stalls.** Token latency rose about 4 ms for every millisecond of round-trip time at 16 concurrent requests, peaking at 783 Mbps and leaving over 99% of the 90 Gbps circuit idle.
- **Splitting prefill from decode works.** Shipping the key-value cache once per request matched single-node decode speed (`1,313` vs. `1,279 tok/s` at concurrency 64), smoothed 8k-prompt decoding by about 18×, and followed a linear wire-cost rule of `40.4 KB` per prompt token plus `77.8 MB` per request—making bandwidth needs predictable from prompt length. A three-site run pooling the show-floor H100 NVL with UC San Diego also cut 8k-prompt first-token time from 15.9 s to 10.6 s over NRP's routed network.

## NRE-107: circuits as Kubernetes objects

Hosted with the SCinet Research Hotel (#3532), NRE-107 paired the Kubernetes-native `SensePath` operator with NRP's distributed P4 testbed—32 Xilinx Alveo U55C FPGAs, seven BlueField-2 DPUs across PacWave peering points, and an Arista Tofino2 switch—so users could request multi-domain Layer 2 circuits declaratively:

```yaml
apiVersion: sense.nrp-nautilus.io/v1
kind: SensePath
metadata:
  name: floor-to-sdsc
spec:
  endpoint1: <site A port URN>
  endpoint2: <site B port URN>
  bandwidth: 10000   # Mbps
  vlan: any
  autoCreateNAD: true
```

In production on NRP, the operator held 25 `SensePath` resources (24 active), automatically created Multus `NetworkAttachmentDefinition` objects so pods attached directly to the provisioned VLAN, and cleaned up both the NAD and the SENSE circuit on `kubectl delete`. A development-orchestrator test scaled a path from 1 to 10 Gbps in place, while the P4 data plane sustained batched rule updates at 30,084 rules/s on BlueField-2 DPUs.

## NRE-108: show-floor and remote GPUs behind one gateway

NRE-108 placed show-floor and remote bare-metal GPUs behind [NRP's AI gateway](https://nrp.ai/llms/), an OpenAI-compatible service used by research and classroom projects across NRP. Users called one endpoint while the gateway routed requests across available backends:

- **Show-floor Cisco blades (Chicago).** Serving `gpt-oss-120b` on the H100 NVL blade (`66 ms` median first-token latency) and `Gemma 4 12B` on the L40S blade, the two NOC blades handled an estimated 53,600 requests (~98% HTTP 200) and logged 125 GPU-hours with zero GPU XID errors.
- **Massed Compute cluster (Raleigh-Durham).** Two bare-metal servers with 16 NVIDIA RTX PRO 6000 Blackwell GPUs (`1,536 GB` VRAM) received 836,596 routed requests and completed 738,403—processing 10.89 billion prompt tokens (`80.9%` served from prefix cache) and generating 424.3 million tokens for more than 100 NRP projects. From November 16 they absorbed about half of NRP's Qwen and Gemma demand, freeing the Ann Arbor A100 node for NRE-106.

## Seeing it live

SENSE's [Real-Time Monitor (RTMon)]({{ '/architecture/' | relative_url }}#real-time-monitoring-rtmon) builds a dedicated Grafana dashboard for each provisioned service instance from its manifest, per-site Prometheus exporters, and the SiteRM frontends along the path, and can submit ping, traceroute, and throughput checks directly to participating sites. Alongside RTMon, the SENSE Integrated Operations Portal (IOP) and Data Movement Manager (DMM) bring Rucio transfer state, SiteRM health, and the live SENSE-O multi-domain topology together in a single operational view.

These SC26 demonstrations brought together [ESnet](https://www.es.net/), SCinet, Caltech, UC San Diego / SDSC, Internet2, [NRP](https://nrp.ai/), FABRIC, AmLight, StarLight, PacWave, Ciena, Cisco Systems, and [Massed Compute](https://massedcompute.com/), supported by U.S. Department of Energy Office of Science Contract DE-AC02-05CH11231 and National Science Foundation Awards OAC-2112167 and 1935966.
