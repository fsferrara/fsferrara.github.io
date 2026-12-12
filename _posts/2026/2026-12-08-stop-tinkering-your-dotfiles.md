---
title: "Stop Tinkering Your Dotfiles"
date: 2026-12-08
tags:
  - productivity
  - tools
  - writing
categories:
  - productivity
canonical_url: https://fsferrara.github.io/productivity/2026/12/08/stop-tinkering-your-dotfiles/
syndicate:
  devto: false
  medium: false
  linkedin: false
---

I have personally spent years tinkering with my dotfiles, trying to perfect every little detail. Even if this is an educational activity because it makes you think and learn, it is an extraordinary waste of time if it distracts you from actually getting work done.

The problem is that many open source tools are highly configurable but are not shipped with sensible defaults. This gives us a tool that is not convenient to use out of the box, pushing us to spend time on configuring it to our liking.\

<!-- truncate -->

## Community-driven Configuration

My dotfiles collection changed radically over the years as the technologies evolved and my needs shifted. What once seemed like an essential tweak often became obsolete.  
I bet that, like me, there are countless others who have spent hours perfecting configurations that no longer serve a purpose... so, why don't we join forces?

Omarchy is a linux distribution. One aspect of it is that it contains an opinionated, community-driven configuration system that aims to provide sensible defaults while still allowing customization.  
This configuration is also carefully documented in the Omarchy [manual](https://omarchy.org/manual/).

## Porting the Omarchy Configuration to Your System

Even if I like linux so much, I am a macOS user because of my job. That's what was stopping me form installing Omarchy on my main machine. But then with coding agents and a couple of prompts, I managed to port the Omarchy configuration to my [macOS system](https://github.com/fsferrara/machines/releases/tag/omarchy-4-inspired).
And this is the result:

![Omarchy Quattro Inspired](/assets/img/posts/2026/stop-tinkering-your-dotfiles/omarchy-quattro-inspired.png)

In addition to macOS, I also tested it on WSL/Ubuntu and it worked seamlessly.

## Installation Instructions

The [machine repository](https://github.com/fsferrara/machines/) contains my dotfiles. I don't have an installation script or procedure.
You could leverage a coding agent to read from the repository and replicate the same configuration on your system.

## Key Takeaways

1. Spend time perfecting your dotfiles only for learning purposes or as "hobby".
2. Leverage community-driven configurations.
3. Avoid excessive customization, and try to stick with sensible defaults.
4. AI agents can write your configuration for you, saving time and effort.

Thank you!
