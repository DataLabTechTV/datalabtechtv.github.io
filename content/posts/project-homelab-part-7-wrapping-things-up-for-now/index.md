---
title: "Wrapping Things Up... For Now! | Project Homelab #7"
description: The final update on Project Homelab... for now!
date: 2026-12-04T12:15:00+0000
categories: [DevOps]
tags: [homelab, libvirt, opentofu, iac, ucore, cockpit, proxmox, video]
---

## Summary

The final update on Project Homelab... for now!

The infrastructure is now ready for bare-metal deployment, built around our custom bootc image based on uCore HCI, with Cockpit, libvirt, and Grafana replacing the Proxmox-based setup.

In this episode, we cover the final steps and challenges of the migration, including integrating libvirt into our OpenTofu IaC project while retaining support for Proxmox. This gives us the flexibility to provision our VMs using either hypervisor, depending on the deployment environment.

With the infrastructure redesign coming together, it's time to wrap things up... at least until next time!

---

## About Project Homelab

This series picks up where Data Lab Infra left off, but with a broader scope. Along the way, we've explored the deployment of an Agentic AI stack, a self-hosted Forgejo instance with a working CI runner, and the use of that runner to build a custom bootc image for Bazzite.

Everything is managed through Infrastructure as Code (IaC), combining Just for orchestration, OpenTofu for VM provisioning, and Ansible for system configuration and Quadlet deployment. We also touch on sandboxing and container management with Quadlet, explore an alternative to Proxmox for virtual machine management, and take a deeper look at AI infrastructure.

---

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%;">
    <iframe
        src="https://www.youtube.com/embed/mdVBA98kGO0"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    ></iframe>
</div>

