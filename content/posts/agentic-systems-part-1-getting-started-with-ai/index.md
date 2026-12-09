---
title: Watch Me Fail at Getting Started with AI | Agentic Systems #1
description: Watch me fail at setting up local AI in my Macbook M2 to use with Pi.
date: 2026-12-09T16:46:00+0000
categories: [Software Engineering]
tags: [ai, llms, models, hugging-face, llama-cpp, mlx, pi, nvidia, apple-silicon, video]
---

## Summary

In this video, you can watch me struggle to get a few tokens per second out of modest consumer hardware, mostly on Apple Silicon, using my Macbook M2 to serve models, and Pi to connect to them. Spoiler alert, it doesn't go well.

---

## About Agentic Systems

Learn about Agentic AI from the ground up, while prioritizing Local AI. Find the best models for modest consumer hardware, using online free models only as a fallback. Explore and configure the Pi agent, creating an end-to-end agentic workflow that works for you. Use your agentic AI stack to create software the way you like it, without compromising quality.

---

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%;">
    <iframe
        src="https://www.youtube.com/embed/vvezgeU_2kA"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    ></iframe>
</div>

---

## System Information

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">

<colgroup>
<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Host</th>
<th scope="col" class="org-left">CPU</th>
<th scope="col" class="org-left">CPU C/T</th>
</tr>
</thead>
<tbody>
<tr>
<td class="org-left"><code>delorean</code></td>
<td class="org-left">AMD Ryzen 7 4800H</td>
<td class="org-left">8/16</td>
</tr>

<tr>
<td class="org-left"><code>dexter</code></td>
<td class="org-left">AMD Ryzen 9 3900X</td>
<td class="org-left">12/24</td>
</tr>

<tr>
<td class="org-left"><code>mvndvs</code></td>
<td class="org-left">Apple Silicon (M2)</td>
<td class="org-left">8/8</td>
</tr>
</tbody>
<tbody>
<tr>
<th class="org-left">&nbsp;</th>
<th class="org-left">RAM</th>
<th class="org-left">RAM BW</th>
</tr>
</tbody>
<tbody>
<tr>
<td class="org-left"><code>delorean</code></td>
<td class="org-left">32 GiB DDR4-3200</td>
<td class="org-left">~51.2 GB/s</td>
</tr>

<tr>
<td class="org-left"><code>dexter</code></td>
<td class="org-left">32 GiB DDR4-2133</td>
<td class="org-left">~34.1 GB/s</td>
</tr>

<tr>
<td class="org-left"><code>mvndvs</code></td>
<td class="org-left">24 GiB LPDDR5</td>
<td class="org-left">~100 GB/s</td>
</tr>
</tbody>
<tbody>
<tr>
<th class="org-left">&nbsp;</th>
<th class="org-left">GPU</th>
<th class="org-left">VRAM BW</th>
</tr>
</tbody>
<tbody>
<tr>
<td class="org-left"><code>delorean</code></td>
<td class="org-left">RTX 2060 Mobile 6 GiB GDDR6</td>
<td class="org-left">264 GB/s</td>
</tr>

<tr>
<td class="org-left"><code>dexter</code></td>
<td class="org-left">RTX 3060 Ti 8 GiB GDDR6</td>
<td class="org-left">448 GB/s</td>
</tr>

<tr>
<td class="org-left"><code>mvndvs</code></td>
<td class="org-left">Apple M2 GPU (UMA)</td>
<td class="org-left">Shared</td>
</tr>
</tbody>
</table>

Ranking by inference speed:

1.  `dexter`
2.  `mvndvs`
3.  `delorean`

Ranking by maximum model size:

1.  `mvndvs`
2.  `dexter`
3.  `delorean`

## A Sad Attempt at Testing Models

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />

<col  class="org-right" />

<col  class="org-right" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Host</th>
<th scope="col" class="org-left">Model</th>
<th scope="col" class="org-right">Tok/s</th>
<th scope="col" class="org-right">Feel</th>
<th scope="col" class="org-left">Qual.</th>
</tr>
</thead>
<tbody>
<tr>
<td class="org-left"><code>mvndvs</code></td>
<td class="org-left"><a href="https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf">prism-ml/Ternary-Bonsai-2-27B-gguf</a></td>
<td class="org-right">8.3</td>
<td class="org-right">4</td>
<td class="org-left">NA</td>
</tr>

<tr>
<td class="org-left">&nbsp;</td>
<td class="org-left"><a href="https://huggingface.co/unsloth/Inkling-2-Mini-GGUF">unsloth/Inkling-2-Mini-GGUF</a></td>
<td class="org-right">4.5</td>
<td class="org-right">2</td>
<td class="org-left">NA</td>
</tr>

<tr>
<td class="org-left">&nbsp;</td>
<td class="org-left"><a href="https://huggingface.co/mlx-community/gpt-oss-20b-MXFP4-Q8">mlx-community/gpt-oss-20b-MXFP4-Q8</a></td>
<td class="org-right">21.6</td>
<td class="org-right">1</td>
<td class="org-left">0</td>
</tr>
</tbody>
</table>

**Legend:** *Overall Feel (Feel) and Code Quality (Qual.) are qualitatively measured, using a scale from 1 (worst) to 5 (best), or 0 (did nothing) or NA (did not finish).*
