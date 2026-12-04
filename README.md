# simple-repo

One local Claude Code marketplace that combines eight collections into eight plugins.
Each plugin keeps its own namespace, so skills with the same name in different sources don't clash.

| Plugin | What it covers | Skills | Upstream | License |
|---|---|---|---|---|
| simple-ecc | ECC: engineering, research, social publishing, video, slides. Also 73 agents and ~95 commands | 328 | https://github.com/affaan-m/ECC | MIT |
| simple-office-design | Anthropic's official skills: pptx, docx, xlsx, pdf, canvas-design, brand-guidelines, theme-factory | 19 | https://github.com/anthropics/skills | Apache-2.0 (per skill) |
| simple-marketing | Customer research and personas, social, copywriting, ads, SEO, CRO | 53 | https://github.com/coreyhaines31/marketingskills | MIT |
| simple-hyperframes | HTML-to-video motion graphics, captions, slideshows | 9 | https://github.com/heygen-com/hyperframes | Apache-2.0 |
| simple-remotion | Official Remotion skills for making videos in React | 14 | https://github.com/remotion-dev/skills | No license file (Remotion itself needs a paid company license for some uses) |
| simple-uiux | UI/UX Pro Max: design systems, brand, banners, slides | 7 | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| simple-taste | Art direction so visuals look less generic | 1 | https://github.com/Leonxlnx/taste-skill | MIT |
| simple-cli-anything | Control 70+ desktop apps (GIMP, Blender, Inkscape, Kdenlive, OBS, LibreOffice, draw.io) from the command line, plus 5 commands | 75 | https://github.com/HKUDS/CLI-Anything | Apache-2.0 |

## By area

- **Research:** simple-ecc (deep-research, research-ops, market-research, exa-search, competitive-*)
- **Personas:** simple-marketing (customer-research), simple-ecc (brand-discovery)
- **Social media:** simple-ecc (content-engine, crosspost, social-publisher, short-video-distribution), simple-marketing (social, content-strategy, ad-creative)
- **Motion:** simple-hyperframes, simple-remotion, simple-ecc (remotion-video-creation, manim-video, video-editing, motion-*)
- **Graphics:** simple-office-design (canvas-design, brand-guidelines, algorithmic-art), simple-uiux (banner-design, brand), simple-taste
- **Graphics and video apps:** simple-cli-anything (gimp, inkscape, krita, blender, kdenlive, shotcut, obs-studio, drawio)
- **Presentations:** simple-office-design (pptx), simple-uiux (slides), simple-ecc (frontend-slides, investor-materials)

## Install

```bash
claude plugin marketplace add /path/to/simple-repo
claude plugin install simple-ecc@simple-repo   # repeat for each plugin
```

## Full CLI-Anything source

`reference/cli-anything/` is the complete CLI-Anything repo: the code for each app's command-line tool, which its skills install from.

## Not enabled on purpose

`reference/ecc/` holds ECC's hooks, rules and MCP server list. They are kept for reading only.
The hooks would run ECC's scripts on every tool call, and the MCP servers need API keys
(Firecrawl, Exa, fal.ai and others). Turn them on yourself if you want them.

Licenses for each source are in `licenses/` and inside each plugin folder.
