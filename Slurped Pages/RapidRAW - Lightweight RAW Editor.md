---
link: https://getrapidraw.com/
excerpt: A simple, beautiful, and GPU-accelerated RAW editing experience for Windows, macOS, Linux, and Android.
slurped: 2026-12-08T14:17
title: "RapidRAW: Lightweight RAW Editor"
tags:
  - photos
---

## Your AI, Your Way

Everyday AI tools run right on your computer. For generative edits, choose the setup that suits you:

### Built-in AI Tools

Built into RapidRAW and running entirely on your computer, accelerated by your GPU. Fast, free, private, and no setup needed.

- AI masks for subjects, skies, faces and text prompts
- AI Denoise and RapidRes 2x upscaling
- Depth maps for lens blur and relighting
- Automatic image tagging

### Self-Hosted (ComfyUI)

For users with a capable GPU who want maximum control, connect RapidRAW to your own local ComfyUI server.

- Use your own hardware & models
- Cost-free advanced generative edits
- Custom workflow selection

### Cloud Service

For those who want a simpler solution, an optional subscription provides the same high-quality results without any hassle, and directly funds RapidRAW's development.

- Maximum convenience, no setup
- Same results as self-hosting
- Best way to support the project

[Learn about Cloud](https://getrapidraw.com/cloud)

[See full comparison](https://getrapidraw.com/cloud)

## From the Blog

[

![RapidRAW Now Edits Video](https://getrapidraw.com/static/blog/video-editing/video-editing-title.jpg)

Nov 30, 2026

### RapidRAW Now Edits Video

RapidRAW is now a full video editor too. Grade your clips with your photo looks, relight them, track masks, caption them on your device and export in up to 120 fps, all in the same app.





](https://getrapidraw.com/blog/video-editing)[

![Furka: A New Rendering Engine for RapidRAW](https://getrapidraw.com/static/blog/furka/furka-title.jpg)

Nov 15, 2026

### Furka: A New Rendering Engine for RapidRAW

Why a trip to Öschinensee made me rebuild RapidRAW's engine from the RAW file to the tone sliders, and what that means for your photos.





](https://getrapidraw.com/blog/furka)[

![Twice the Pixels, None of the Fake Texture](https://getrapidraw.com/static/blog/rapidres/rapidres-title.jpg)

Nov 14, 2026

### Twice the Pixels, None of the Fake Texture

How I built RapidRes, RapidRAW's 2x AI upscaling: what didn't work, why a tiny model beat the big ones, and why it had to learn to keep the grain.





](https://getrapidraw.com/blog/rapidres)

[View all posts](https://getrapidraw.com/blog/)

## Here for the long run.

In the age of AI, anyone can build a photo editor in a weekend. The hard part is keeping one working on hundreds of cameras, release after release, for years. I've been doing that since June 2025, at a pace I can keep up.

### Your edits stay yours

Your originals are never changed. Edits live in small JSON files next to your photos, and the code is AGPL, so both stay open whatever happens.

### A steady rhythm

Usually a new release every few weeks. Sometimes I'm out taking photos instead, and that's how I find out what RapidRAW still needs.

### Not just me

Over 100 people have contributed code, and Cloud subscriptions and donations pay for the time that goes into it.

[Read the full changelog](https://getrapidraw.com/changelog)

![Timon Käch](https://raw.githubusercontent.com/CyberTimon/RapidRAW/assets/.github/assets/portrait.jpg)

## Why I built RapidRAW.

A brief history by Timon Käch

As a photography enthusiast, I often found existing software to be sluggish and resource-heavy on my machine. I wanted a faster, simpler photo editing experience, so I decided to build my own. The goal was to create a tool that was not only fast but also helped me learn the details of digital image processing and camera technology.

**I started developing this project as a personal challenge when I was 18.** I set an ambitious goal to rapidly build a functional, feature-rich application from an empty folder. This challenge pushed me to learn quickly and focus intensely on the core architecture and user experience.

The foundation is built on Rust for its safety and performance, and Tauri for its ability to create lightweight desktop apps. The entire image processing pipeline is offloaded to the GPU via WGPU and a custom WGSL shader, ensuring that even on complex edits with multiple masks, the UI remains fluid.

Timon Käch

Developer & Photographer • Lucerne, CH

[Instagram](https://www.instagram.com/timonkaech.photography/)