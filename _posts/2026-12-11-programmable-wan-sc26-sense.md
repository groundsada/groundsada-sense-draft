---
layout: article
title: "Programmable wide-area networking at SC26 with ESnet SENSE"
date: 2026-12-11 12:00:00 -0600
summary: "How ESnet SENSE managed nine wide-area circuits carrying 14.7 PB at SC26 in Chicago, including the SCinet NRP cluster, the 559.9 Gbps WC30 Data Tsunami, and the NRE-106, NRE-107, and NRE-108 demonstrations."
description: "How ESnet SENSE managed nine wide-area circuits carrying 14.7 PB at SC26, from the SCinet NRP cluster and 559.9 Gbps Data Tsunami to NRE-106, NRE-107, and NRE-108."
author: "Mohammad Firas Sada · Pilots and Prototypes Group, Energy Sciences Network (ESnet), Lawrence Berkeley National Laboratory"
event: "SC26"
category: guides
categories: [guides]
permalink: /blog/programmable-wan-sc26-sense/
image:
  path: /assets/images/sc26/sense-sc26-poster.png
  width: 1280
  height: 720
  alt: ESnet SENSE at SC26 title frame showing ESnet, Berkeley Lab, SCinet, and SC26 logos
cover: /assets/images/blog/programmable-wan-sc26-sense.svg
cover_alt: "Title card for Programmable wide-area networking at SC26 with ESnet SENSE"
cover_width: 1200
cover_height: 675
---
*SC26 (Supercomputing 2026), McCormick Place, Chicago, Illinois · December 11, 2026*

At Supercomputing 2026 (SC26, <https://sc26.supercomputing.org/>) in Chicago, SCinet, the conference's volunteer-built research network, carried 103.20 PB on 39 wide-area circuits during its capture window (October 29 – November 19, measured by InMon telemetry). ESnet SENSE (<https://sense.es.net/>), the Software-Defined Network for End-to-End Networked Science at the Exascale, managed nine of those circuits, which carried about 14.7 PB; SCinet provisioned the rest. This post covers what SENSE did on the show floor, starting with the SCinet NRP cluster that I built and ran, and the three Network Research Exhibition (NRE) demonstrations that used it.

<!--more-->

<figure class="service-diagram">
  <video controls preload="metadata" poster="{{ '/assets/images/sc26/sense-sc26-poster.png' | relative_url }}" width="2560" height="1440">
    <source src="{{ '/assets/videos/sense_sc26_narrated.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support HTML5 video. <a href="{{ '/assets/videos/sense_sc26_narrated.mp4' | relative_url }}">Download the narrated video (MP4)</a>.
  </video>
  <figcaption><strong>Video. SENSE at SC26 (2 min 31 s).</strong> Narrated overview of the SCinet NRP cluster, the WC30 Data Tsunami, NRE-122, NRE-106, NRE-107, NRE-108, and live circuit and host telemetry.</figcaption>
</figure>

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable diagram of SCinet NRP cluster and Caltech booth topology">
    <img src="{{ '/images/sc26/caltech_booth_5438_topology.png' | relative_url }}" alt="SCinet NRP cluster and booth topology" width="3420" height="1335" loading="lazy">
  </div>
  <figcaption><strong>Figure 1. The SCinet NRP cluster and Caltech booth #5438.</strong> A Cisco 8100 switch and two Cisco GPU blades in the SCinet operations center, plus three Caltech servers in the booth, joined the National Research Platform (NRP, <a href="https://nrp.ai/">https://nrp.ai/</a>); SENSE placed research VLANs on the switch and built the paths shown in green.</figcaption>
</figure>

## The SCinet NRP cluster and the Data Tsunami

The cluster is a temporary extension of NRP's Kubernetes fabric: a Cisco 8100 Series 800G switch running open-source SONiC, two Cisco GPU blades in the NOC and three Caltech servers in booth #5438. The switch is registered with SENSE as a site, so SENSE places VLANs on its ports automatically. Over the five days the blades' host interfaces carried 329 TB, and the booth's circuits carried about 43 PB.

The showpiece was the WC30 Data Tsunami: one SCinet circuit carrying eight SENSE paths from four Internet2 cities into a single Caltech server, which received a simultaneous 559.9 Gbps in both directions in a test. WC30 counted 1.00 PB over the capture.

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable chart of Caltech booth 5438 circuit volumes and WC30 simultaneous throughput">
    <img src="{{ '/images/sc26/fig_caltech_tsunami_and_wan_challenge.png' | relative_url }}" alt="Booth circuits and WC30 paths" width="3079" height="1063" loading="lazy">
  </div>
  <figcaption><strong>Figure 2. Caltech booth #5438 circuit volumes and the WC30 test.</strong> Left: volume per circuit, October 29 – November 19; SENSE-managed circuits are marked. Right: simultaneous throughput on WC30 by Internet2 city.</figcaption>
</figure>

## NRE-106: one 501B model across two sites

NRE-106 asked where to cut a language model too large for one site. We ran a 501-billion-parameter mixture-of-experts model between UC San Diego and Internet2 Ann Arbor over a 90 Gbps, 50.9 ms SENSE circuit.

**Table 1. Two ways to split the model across the wide area.** Median per-token latency for 8,000-token prompts at 16 concurrent requests, and behavior when the circuit's bandwidth is capped at the mean demand.

| Architecture | 8k-prompt token latency | 1× bandwidth cap |
|:--|--:|:--|
| One site (8× A100) | 212 ms | not applicable |
| Layers split across sites | stalled near 210 ms | 16 of 16 requests failed |
| Prompt processing and generation split across sites | 12 ms | 62% of throughput kept, no failures (single run) |

- **Splitting layers across the wide area stalls.** Token latency rose about 4 ms for every millisecond of round-trip time at 16 concurrent requests (a five-point fit), leaving over 99% of the 90 Gbps circuit idle.
- **Splitting prefill from decode works.** It matched single-site generation speed in repeated runs and smoothed long-prompt decoding by about 18× at 8,000 tokens. It does not prove the circuit itself mattered: the routed network matched SENSE within noise, and no isolation test was run.

## NRE-107 and NRE-108

NRE-107 made circuits Kubernetes objects: the SensePath operator holds 25 SENSE resources (24 active) and requests, modifies and removes circuits from manifests. A development-orchestrator test raised one from 1 to 10 Gbps in place, and a five-class P4 hardware testbed took rule updates at over 30,000 rules/s on BlueField-2 DPUs.

NRE-108 put the cluster to work. Behind NRP's AI gateway, 16 Massed Compute Blackwell GPUs in North Carolina handled 836,596 routed requests, about half of NRP's Qwen and Gemma traffic from November 16, and the two Cisco blades handled an estimated 53,600 requests over the conference week.

## Seeing it live

SENSE's Real-Time Monitor follows the circuits that SENSE builds. InMon's sFlow telemetry adds the view from hosts and optics, and the two together let us follow a path from host to host.

## Lessons for DOE's Integrated Research Infrastructure

- **Probe before trusting "ready".** Two SENSE legs built for NRE-106 reported ready but passed no packets; active ping and ARP checks would have caught it, and the pool fell back to NRP's routed network.
- **Tune the hosts.** On the 50.9 ms circuit, multi-queue interfaces and TCP BBR raised single-path throughput from 17 to 85.6 Gbps in a pre-conference benchmark; this was not re-verified in November.
- **Keep per-circuit monitoring after teardown,** so a short-lived circuit can still be reviewed.

## Sources and acknowledgments

- ESnet SENSE: <https://sense.es.net/> and <https://sdn-sense.dev/> · ESnet: <https://www.es.net/>
- NRP and its LLM service: <https://nrp.ai/> and <https://nrp.ai/llms/>
- SC26 SCinet and Network Research Exhibition: <https://sc26.supercomputing.org/scinet/> and <https://sc26.supercomputing.org/scinet/network-research-exhibition/>
- InMon: <https://inmon.com/> and <https://sflow.org/> · Massed Compute: <https://massedcompute.com/>
- Supported by U.S. Department of Energy Office of Science Contract DE-AC02-05CH11231 (ESnet / Lawrence Berkeley National Laboratory) and National Science Foundation Awards OAC-2112167 (NRP) and 1935966 (FABRIC), in collaboration with SCinet, Caltech, UC San Diego / SDSC, Internet2, Cisco Systems, Massed Compute and InMon Corp.
