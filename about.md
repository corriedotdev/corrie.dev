---
layout: page
title: About Corrie Green
description: "Dr Corrie Green is a VR interaction researcher, Unity developer and founder of CJG Studio. Research on accessible 3D interfaces and tremor reduction in VR."
permalink: /about/
---

**Dr Corrie Green** is a virtual reality researcher (Robert Gordon University), Unity developer and the founder of [CJG Studio]({{ site.owner.company_url }}). This site, *Corrie Dev*, is a technical notebook for research notes, prototypes and tools around VR interaction, 3D interface design and accessibility.

## What I work on

- **VR interaction and 3D user interfaces:** modular, spatial interface systems that work across VR, MR, desktop and mobile.
- **VR accessibility:** reducing the motor demands of VR, including tremor filtering for ray-based interaction.
- **Unity and C# development:** shipping VR titles such as Pixel Arcade VR, plus tools and prototypes released as open source.
- **Research to product:** turning PhD findings into usable software and indie games.

## Research

My PhD focused on UI/UX and optimisation techniques for VR and AR devices. Peer-reviewed and pre-print work, with code, is on [Google Scholar]({{ site.owner.scholar }}). Highlights:

{% for pub in site.data.publications %}{% if pub.status != 'article' %}- [{{ pub.title }}]({{ pub.url }}), {{ pub.venue }}, {{ pub.year }}
{% endif %}{% endfor %}

## CJG Studio

[CJG Studio]({{ site.owner.company_url }}) is my company. I use it to build Unity and VR software and to help businesses with immersive development. For business enquiries, start at [cjgstudio.com]({{ site.owner.company_url }}).

## Talks and training

I present research, including at HCI International 2023, and write industry articles such as one for Game Developer on how PhD research shaped an indie VR game. See [Pixel Arcade VR]({{ site.url }}/articles/2024-07/vr-game-development).

## Elsewhere

- [Google Scholar]({{ site.owner.scholar }})
- [GitHub](https://github.com/{{ site.owner.github }})
- [ArtStation](https://www.artstation.com/{{ site.owner.artstation }})
- [YouTube](https://www.youtube.com/{{ site.owner.youtube }})
- [All posts]({{ site.url }}/archive/) · [RSS]({{ site.url }}/feed.xml) · [llms.txt]({{ site.url }}/llms.txt)
