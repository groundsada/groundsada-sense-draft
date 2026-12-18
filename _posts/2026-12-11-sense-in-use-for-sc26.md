---
layout: article
title: "SENSE in use for SC26"
date: 2026-12-11 12:00:00 -0600
summary: "How SENSE provisioned nine wide-area circuits carrying 14.7 PB at SC26 in Chicago, from the SCinet NRP cluster and the 559.9 Gbps WC30 Data Tsunami to the NRE-106, NRE-107, NRE-108, and NRE-122 demonstrations."
description: "How SENSE provisioned nine wide-area circuits carrying 14.7 PB at SC26 in Chicago across the SCinet NRP cluster, the WC30 Data Tsunami, and NRE demonstrations."
author: SENSE team
category: guides
categories: [guides]
permalink: /blog/sense-in-use-for-sc26/
image:
  path: /assets/images/sc26/sense-in-use-sc26-cover.png
  width: 1280
  height: 720
  alt: Wide-area research network paths converging on Chicago for SC26
cover: /assets/images/sc26/sense-in-use-sc26-cover.png
cover_alt: "Wide-area research network paths converging on Chicago for SC26"
cover_width: 1280
cover_height: 720
video: /assets/videos/sense_sc26_narrated.mp4
video_poster: /assets/images/sc26/sense-sc26-poster.png
video_width: 2560
video_height: 1440
video_caption: "Narrated walkthrough of SENSE at SC26 (2 min 31 s): the SCinet NRP cluster, the WC30 Data Tsunami, NRE-122, NRE-106, NRE-107, NRE-108, and live circuit and host telemetry."
---
At [Supercomputing 2026 (SC26)](https://sc26.supercomputing.org/) in Chicago, [SCinet](https://sc26.supercomputing.org/scinet/), the conference's volunteer-built research network, carried 103.20 PB across 39 wide-area circuits during its capture window (October 29 – November 19, measured by [InMon](https://inmon.com/) telemetry). SENSE managed nine of those circuits, which carried about 14.7 PB while SCinet provisioned the rest.

This post covers how SENSE was used on the show floor, starting with the SCinet NRP cluster and the [Network Research Exhibition (NRE)](https://sc26.supercomputing.org/scinet/network-research-exhibition/) demonstrations that ran across it.

<!--more-->

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable diagram of SCinet NRP cluster and Caltech booth topology">
    <img src="{{ '/images/sc26/caltech_booth_5438_topology.png' | relative_url }}" alt="SCinet NRP cluster and Caltech booth 5438 topology showing the Cisco 8100 switch, two Cisco GPU blades, three Caltech servers, and SENSE Layer 2 paths" width="3420" height="1335" loading="lazy">
  </div>
  <figcaption>A Cisco 8100 switch and two Cisco GPU blades in the SCinet operations center, plus three Caltech servers in booth #5438, joined the <a href="https://nrp.ai/">National Research Platform (NRP)</a>. SENSE placed research VLANs on the switch and built the paths shown in green.</figcaption>
</figure>

## The SCinet NRP cluster and the Data Tsunami

The cluster was built and operated as a temporary extension of NRP's Kubernetes fabric: a Cisco 8100 Series 800G switch running open-source SONiC, two Cisco GPU blades in the NOC, and three Caltech servers in booth #5438. With the switch registered in SENSE as a site, SENSE placed VLANs on its ports automatically. Over the five conference days the blades' host interfaces carried 329 TB—including about 317 TB of CMS XRootD and Rucio traffic across two SENSE VLANs for [NRE-122]({{ '/blog/customized-end-to-end-services-sense-sc26/' | relative_url }})—and the booth's circuits carried about 43 PB.

The showpiece was the WC30 Data Tsunami: one SCinet circuit carrying eight SENSE paths from four Internet2 cities into a single Caltech server, which reached a simultaneous 559.9 Gbps across both directions in a test and carried 1.00 PB over the capture window.

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable chart of Caltech booth 5438 circuit volumes and WC30 simultaneous throughput">
    <img src="{{ '/images/sc26/fig_caltech_tsunami_and_wan_challenge.png' | relative_url }}" alt="Caltech booth 5438 circuit volumes from October 29 to November 19 alongside simultaneous WC30 throughput by Internet2 city" width="3079" height="1063" loading="lazy">
  </div>
  <figcaption>Caltech booth #5438 circuit volumes from October 29 to November 19 with SENSE-managed circuits marked (left), and simultaneous throughput on WC30 by Internet2 city (right).</figcaption>
</figure>

## NRE-106: one 501B model across two sites

NRE-106 tested where to split a language model too large for one site, running a 501-billion-parameter mixture-of-experts model between UC San Diego and Internet2 Ann Arbor over a 90 Gbps, 50.9 ms SENSE circuit. The table below compares median per-token latency for 8,000-token prompts at 16 concurrent requests, and behavior when the circuit's bandwidth is capped at the mean demand:

| Architecture | 8k-prompt token latency | 1× bandwidth cap |
|:--|--:|:--|
| One site (8× A100) | 212 ms | not applicable |
| Layers split across sites | stalled near 210 ms | 16 of 16 requests failed |
| Prompt processing and generation split across sites | 12 ms | 62% of throughput kept, no failures (single run) |

- **Splitting layers across the wide area stalls.** Token latency rose about 4 ms for every millisecond of round-trip time at 16 concurrent requests (a five-point fit), leaving over 99% of the 90 Gbps circuit idle.
- **Splitting prefill from decode works.** It matched single-site generation speed in repeated runs and smoothed long-prompt decoding by about 18× at 8,000 tokens. It does not prove the circuit itself mattered: the routed network matched SENSE within noise, and no isolation test was run.

## NRE-107 and NRE-108

NRE-107 turned circuits into Kubernetes objects: the `SensePath` operator holds 25 SENSE resources (24 active) and requests, modifies, and removes circuits from manifests. A development-orchestrator test raised one path from 1 to 10 Gbps in place, and a five-class P4 hardware testbed sustained rule updates at over 30,000 rules/s on BlueField-2 DPUs.

NRE-108 put the cluster behind [NRP's AI gateway](https://nrp.ai/llms/). Sixteen [Massed Compute](https://massedcompute.com/) Blackwell GPUs in North Carolina handled 836,596 routed requests—about half of NRP's Qwen and Gemma traffic from November 16—while the two Cisco blades on the show floor handled an estimated 53,600 requests over the conference week.

## Seeing it live

SENSE's [Real-Time Monitor (RTMon)]({{ '/architecture/' | relative_url }}#real-time-monitoring-rtmon) follows the circuits that SENSE builds. [InMon's sFlow](https://sflow.org/) telemetry adds the view from hosts and optics, and the two together follow a path from host to host.

## Operational lessons

- **Probe before trusting `READY`.** Two SENSE legs built for NRE-106 reported ready but passed no packets; active ping and ARP checks would have caught it before the pool fell back to NRP's routed network.
- **Tune the hosts.** On the 50.9 ms circuit, multi-queue interfaces and TCP BBR raised single-path throughput from 17 to 85.6 Gbps in a pre-conference benchmark; this was not re-verified in November.
- **Keep per-circuit monitoring after teardown,** so short-lived circuits can still be reviewed after an experiment ends.

These SC26 demonstrations brought together [ESnet](https://www.es.net/), SCinet, Caltech, UC San Diego / SDSC, Internet2, [NRP](https://nrp.ai/), FABRIC, Cisco Systems, Massed Compute, and InMon Corp., supported by U.S. Department of Energy Office of Science Contract DE-AC02-05CH11231 and National Science Foundation Awards OAC-2112167 and 1935966. For more on the ESnet theater talk and Rucio/CMS workflow demos at the conference, see [Customized End-to-End Services for Science Workflows via SENSE]({{ '/blog/customized-end-to-end-services-sense-sc26/' | relative_url }}).
