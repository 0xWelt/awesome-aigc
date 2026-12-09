<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome AIGC

Generative image and video models, and products whose core is model-generated images or video.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-aigc%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-aigc/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-aigc?style=social)](https://github.com/0xWelt/awesome-aigc)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-aigc?style=social)](https://github.com/0xWelt/awesome-aigc/fork)

<br clear="right">

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by medium, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`.

Image and video models, and products whose core is model-generated images or video. The name AIGC is broader than this list: audio, speech, music, and 3D generation stay out for now, and so does hardware. Tools that author images or video as code and then render them belong in [Awesome Agent Ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem), under Agent Services / Design. Models that drive agents stay in that list's LLMs.

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

The list is models and products a person uses to generate images or video, grouped by the medium the vendor leads with. Image Generation is image models and products whose core is model-generated images. Video Generation is video models and products whose core is model-generated video. A tool that authors the picture or the clip as code and then renders it is not an entry. Each product is one file.

```mermaid
flowchart TB
    Person["👤 Person"]

    subgraph image["🖼️ Image Generation"]
        direction LR
        IG["Image models and products"]
    end

    subgraph video["🎬 Video Generation"]
        direction LR
        VG["Video models and products"]
    end

    Person --> image
    Person --> video
```

## Categories

<!--lint disable table-pipe-alignment-->

| Category | Description | Location |
| --- | --- | --- |
| Image Generation | Image generation models and products whose core is model-generated images. | [contents/image-generation/](contents/image-generation/) |
| Video Generation | Video generation models and products whose core is model-generated video. | [contents/video-generation/](contents/video-generation/) |

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Product Name
link: https://example.com
---

Short description of the product.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical product URL, without UTM, referral, or affiliate parameters. An optional `image` must be an absolute `https` URL of the product's official preview, not a logo or slogan card. Do not invent one. The description states only verified facts.

Put an image model, or a product whose core is model-generated images, in Image Generation. Put a video model, or a product whose core is model-generated video, in Video Generation. If a product generates both, file it by what the vendor leads with. The same product must not appear as two files.

The entry is picked up when the website builds. Prefer adding a separate file over editing an existing one — it keeps PRs small and conflict-free.

## Contributing

Submissions are made by agents. See [contributing.md](contributing.md).

## Footnotes

### Repository activity

![Repository activity](https://repobeats.axiom.co/api/embed/0xWelt/awesome-aigc.svg 'Repository activity')

### Contributors

<a href="https://github.com/0xWelt/awesome-aigc/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/awesome-aigc" alt="Contributors">
</a>

### Star history

[![Star history](https://api.star-history.com/svg?repos=0xWelt/awesome-aigc&type=Date)](https://star-history.com/#0xWelt/awesome-aigc&Date)
