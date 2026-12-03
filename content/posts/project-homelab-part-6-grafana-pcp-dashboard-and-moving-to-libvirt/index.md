---
title: "Grafana PCP Dashboard & Moving to libvirt | Project Homelab #6"
description: Let's configure a Grafana PCP dashboard and work on libvirt in OpenTofu.
date: 2026-11-27T18:00:00+0000
categories: [DevOps]
tags: [homelab, monitoring, grafana, grafana-pcp, libvirt, iac, opentofu, video]
---

## Summary

In this video, we show off the Grafana PCP Dashboard started on the last video, describing the configs and command line tools required to get it up and running. We also start a refactoring of our OpenTofu project to accommodate VM provisioning based either on Proxmox or libvirt, with Proxmox being our current approach and libvirt being the newcomer.

---

## About Project Homelab

This series picks up where Data Lab Infra left off, but with a broader scope. Along the way, we've explored the deployment of an Agentic AI stack, a self-hosted Forgejo instance with a working CI runner, and the use of that runner to build a custom bootc image for Bazzite.

Everything is managed through Infrastructure as Code (IaC), combining Just for orchestration, OpenTofu for VM provisioning, and Ansible for system configuration and Quadlet deployment. We also touch on sandboxing and container management with Quadlet, explore an alternative to Proxmox for virtual machine management, and take a deeper look at AI infrastructure.

---

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%;">
    <iframe
        src="https://www.youtube.com/embed/4aKL4CSiVmo"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    ></iframe>
</div>
