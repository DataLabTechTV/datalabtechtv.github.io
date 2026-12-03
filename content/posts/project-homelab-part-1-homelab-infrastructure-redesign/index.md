---
title: "Homelab Infrastructure Redesign | Project Homelab #1"
description: Here's how I designed my homelab architecture, deploying it through IaC.
date: 2026-11-17T18:30:00+0000
categories: [DevOps]
tags: [homelab, ai-infrastructure, local-ai, agentic-ai, iac, ansible, opentofu, justfile, video]
---

## Summary

In this video, we go through the infrastructure architecture, our IaC project structure, and overall design decisions.

---

## About Project Homelab

This series picks up where Data Lab Infra left off, but with a broader scope. Along the way, we've explored the deployment of an Agentic AI stack, a self-hosted Forgejo instance with a working CI runner, and the use of that runner to build a custom bootc image for Bazzite.

Everything is managed through Infrastructure as Code (IaC), combining Just for orchestration, OpenTofu for VM provisioning, and Ansible for system configuration and Quadlet deployment. We also touch on sandboxing and container management with Quadlet, explore an alternative to Proxmox for virtual machine management, and take a deeper look at AI infrastructure.

---

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%;">
    <iframe
        src="https://www.youtube.com/embed/GYjz2GAYUL4"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    ></iframe>
</div>

---

## Architecture Diagram

Here you can view the architecture diagram for the homelab infrastructure redesign, where each tier is a VM in Proxmox, and each service is a Quadlet deployed in one of those VMs. VMs are provisioned with OpenTofu and configured with Ansible, while Quadlets are deployed and configured with Ansible and Jinja2 templates.

![Project Homelab - Architecture Diagram](./project-homelab-architecture-diagram.png)
