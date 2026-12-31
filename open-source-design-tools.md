# Open-source design tools on GitHub (MIT and Apache-2.0 only)

*Compiled December 31, 2026. Covers tools, libraries and AI models that generate or supply design assets.*

## Summary

- **Most of the list is covered.** You can build a full workflow from MIT and Apache-2.0 projects.
- **Four real gaps:** ready-made font files, a dedicated logo generator, polished illustration packs, and a professional HTML5 ad studio.
- **Figma-class editor:** OpenPencil (MIT) is the closest option, but it is young. Penpot is more established, but it is MPL-2.0 and fails the filter.
- **AI models need two checks.** The code can be Apache or MIT while the model weights are restricted.
- **Pin versions.** tldraw, Remix Icon and Qwen-Image all moved newer versions to stricter terms.

### How licenses were checked

| Mark | Meaning |
|---|---|
| ✓ | LICENSE file read in the GitHub repo on December 31, 2026 |
| ◐ | Stated in the README, package file or another source, but no LICENSE file was read |

- Unless a row says otherwise, ✓ covers the **code**. Weights hosted on Hugging Face were not opened directly.
- Star counts are approximate and often come from third-party snapshots.
- **Who** column: 🎨 = usable by a designer. 🛠 = needs a developer.

## Top picks

| Category | First choice | Second choice |
|---|---|---|
| Visual assets | InvokeAI running Z-Image or Qwen-Image-Edit-2511 (images, product shots) | AntV Infographic (infographics) |
| Typography and copy | Vale (enforces messaging, terms and disclaimers) | fontmake + fontTools (build font files) |
| Media and motion | OpenCut Classic (video editing) | Lumetrope (Lottie editor, new) |
| Design system and UI | Tokens Studio + Style Dictionary (tokens) | shadcn/ui + Storybook (components), Excalidraw (wireframes) |
| Templates and collateral | Presenton (slide decks) | Typst (flyers, ebooks, business cards) |

---

## 1. Visual assets

Logos, icons, illustrations, infographics, product photography, avatars, brand marks.

### Generators and apps

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Z-Image](https://github.com/Tongyi-MAI/Z-Image) | Photoreal images, product shots, posters with text | AI model | Apache-2.0 ✓ (weights Apache-2.0 ◐) | 🛠 | 6B model. The Turbo version runs on 16 GB GPUs. The Edit version is still listed as unreleased. |
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) | Images, product photo edits, background swaps, text in images | AI model | Apache-2.0 ✓ (weights Apache-2.0 ◐) | 🛠 | Use Edit-2511 or 2512. **Avoid Qwen-Image 2.1**: research license only [[1]](https://www.imagine.art/insights/what-is-qwen-image-edit)[[2]](https://lustrastudio.co/blog/qwen-image-2-1-licence-commercial-product-photos). Needs a large GPU. |
| [FLUX.2 klein 4B](https://github.com/black-forest-labs/flux2) | Images, edits from several reference images | AI model | Apache-2.0 ✓ (4B weights Apache-2.0 ◐) | 🛠 | About 13 GB VRAM. **Only the 4B models qualify.** klein 9B and FLUX.2 dev are non-commercial. |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Canvas for image generation, inpainting, product shots | App | Apache-2.0 ✓ | 🎨 | ~29k★ [[3]](https://trendoday.com/github/repo/invoke-ai/invokeai). Best designer-facing choice here. Now community-maintained [[4]](https://www.mrtechking.com/invokeai-github/). Each model you load keeps its own license. |
| [Diffusers](https://github.com/huggingface/diffusers) | Runs most open image and video models | Library | Apache-2.0 ✓ | 🛠 | Weights are licensed separately. |
| [rembg](https://github.com/danielgatis/rembg) | Background removal, product cut-outs | CLI / library | MIT ✓ | 🛠 | Check each downloadable model. Avoid BRIA RMBG-2.0 (non-commercial). |
| [IOPaint](https://github.com/Sanster/IOPaint) | Object removal and retouching | App | Apache-2.0 ✓ | 🎨 | No commits since April 2025. |
| [AntV Infographic](https://github.com/antvis/Infographic) | Editable SVG infographics from text or AI | Library + skill | MIT ✓ | 🛠 | ~6.7k★ [[5]](https://hysenlabs.com/projects/antvis-infographic), about 200 templates. Has a built-in editor. |
| [draw.io](https://github.com/jgraph/drawio) | Diagrams, infographics, wireframes | App | Apache-2.0 ✓ | 🎨 | Icons and templates are CC-BY-4.0 [[6]](https://github.com/pmartins/drawio/blob/dev/README.md). Was briefly under stricter terms in 2024 [[7]](https://en.wikipedia.org/wiki/Diagrams.net). |
| [Mermaid](https://github.com/mermaid-js/mermaid) | Diagrams and flowcharts from text | Library | MIT ✓ | 🛠 | ~75k★. |
| [Apache ECharts](https://github.com/apache/echarts) | Charts for infographics | Library | Apache-2.0 ✓ | 🛠 | ~62k★. |
| [VTracer](https://github.com/visioncortex/vtracer) | Raster to SVG for logos and brand marks | CLI + web demo | MIT ✓ | 🎨 | Good for vectorizing AI-made logos. |
| [DiceBear](https://github.com/dicebear/dicebear) | Avatars | Generator | MIT ✓ (code only) | 🛠 | **The artwork is not MIT.** Styles are CC0, CC-BY-4.0 or custom [[8]](https://www.dicebear.com/licenses/). The hosted API is free for non-commercial use only [[9]](https://www.dicebear.com/why-dicebear/). |
| [Boring Avatars](https://github.com/boringdesigners/boring-avatars) | Abstract SVG avatars from a name | Library | MIT ✓ | 🛠 | Shapes are generated, so there is no third-party art to license. |
| [pwa-asset-generator](https://github.com/onderceylan/pwa-asset-generator) | App icons, favicons, splash screens from one logo | CLI | MIT ✓ | 🛠 | |
| [SVGO](https://github.com/svg/svgo) | Smaller, cleaner SVG files | CLI | MIT ✓ | 🛠 | |
| [SVGR](https://github.com/gregberge/svgr) | SVGs turned into React components | CLI | MIT ✓ | 🛠 | |
| [Anthropic skills](https://github.com/anthropics/skills) | Posters, generative art, themed visuals | Agent skills | Apache-2.0 ✓ (per folder) | 🎨 | Use canvas-design, algorithmic-art, brand-guidelines and theme-factory. Works through Claude. |

### Icon libraries

| Project | License | Notes |
|---|---|---|
| [Tabler Icons](https://github.com/tabler/tabler-icons) | MIT ✓ | ~19k★ |
| [Phosphor](https://github.com/phosphor-icons/core) | MIT ✓ | |
| [Heroicons](https://github.com/tailwindlabs/heroicons) | MIT ✓ | Rarely updated |
| [Material Design Icons](https://github.com/google/material-design-icons) | Apache-2.0 ✓ | ~51k★. Google asks you not to resell the icons. |
| [Feather](https://github.com/feathericons/feather) | MIT ✓ | Rarely updated |

**Logos:** no strong dedicated generator passes the filter. Practical route: Z-Image or FLUX.2 klein 4B → VTracer → SVGO.

---

## 2. Typography and copy assets

Font files, type scales, headlines, taglines, messaging guidelines, disclaimers.

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [fontmake](https://github.com/googlefonts/fontmake) | OTF, TTF and variable fonts from source files | CLI | Apache-2.0 ✓ | 🛠 | Compiles fonts. It does not design them. |
| [fontTools](https://github.com/fonttools/fonttools) | Font subsetting, WOFF2 conversion, fixes | Library / CLI | MIT ✓ | 🛠 | ~4.5k★. |
| [opentype.js](https://github.com/opentypejs/opentype.js) | Read and write fonts, text to outlines | Library | MIT ✓ | 🛠 | Useful for wordmarks. |
| [Capsize](https://github.com/seek-oss/capsize) | Precise type sizing and leading | Library | MIT ✓ | 🛠 | Pairs with token-based type scales. |
| [Tokens Studio](https://github.com/tokens-studio/figma-plugin) | Type-scale tokens in Figma | Figma plugin | MIT ✓ | 🎨 | See section 4. |
| [Style Dictionary](https://github.com/style-dictionary/style-dictionary) | Type scales exported to code | CLI | Apache-2.0 ✓ | 🛠 | See section 4. |
| [Vale](https://github.com/errata-ai/vale) | Checks copy for tone, banned terms and required disclaimers | CLI | MIT ✓ | 🛠 | Turns a messaging guide into automatic rules. |
| [textlint](https://github.com/textlint/textlint) | Copy checks | CLI | MIT ✓ | 🛠 | |
| [alex](https://github.com/get-alex/alex) | Inclusive-language checks | CLI | MIT ✓ | 🛠 | |
| [Anthropic skills](https://github.com/anthropics/skills) | On-brand copy and internal comms | Agent skills | Apache-2.0 ✓ (per folder) | 🎨 | Fork brand-guidelines to encode your own voice. |
| [Qwen3](https://github.com/QwenLM/Qwen3) | Headlines, taglines, copy variants | AI model | Apache-2.0 ◐ (README) | 🛠 | Applies to the open-weight Qwen3 models. Check newer releases separately. |
| [gpt-oss](https://github.com/openai/gpt-oss) | Headlines, taglines, copy variants | AI model | Apache-2.0 ✓ | 🛠 | |

- **Font files:** almost all open fonts use the OFL license, which your filter excludes. Exception: Google's Material Symbols font is Apache-2.0 [[10]](https://developers.google.com/fonts/docs/material_symbols).
- **Disclaimers:** have legal review anything an AI drafts.

---

## 3. Media and motion assets

Video, audio, motion graphics, Lottie, HTML5 ads.

### Video and motion graphics

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [OpenCut Classic](https://github.com/OpenCut-app/opencut-classic) | Timeline video edits, captions, social cuts | App | MIT ✓ | 🎨 | **Use this version today.** The [main repo](https://github.com/OpenCut-app/OpenCut) (MIT ✓) is being rewritten from scratch, and its README points here meanwhile. |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | Coded motion graphics and explainers | Library + editor | MIT ✓ | 🛠 | Slow-moving: last stable release was December 2024 [[11]](https://agentgid.com/guides/motion-design-studio-20-open-source-repos-checked/). |
| [Revideo](https://github.com/redotvideo/revideo) | Templated and personalized video | Library | MIT ✓ | 🛠 | Installs a GPL-3.0 ffmpeg package. Usage tracking is on by default [[12]](https://github.com/ShaftHQ/shafthq.github.io/issues/1355). |
| [Manim](https://github.com/ManimCommunity/manim) | Explainer and data animations | Library | MIT ✓ | 🛠 | |
| [Motion](https://github.com/motiondivision/motion) | Web and UI animation | Library | MIT ✓ | 🛠 | Alternative to GSAP. |
| [Anime.js](https://github.com/juliangarnier/anime) | Web and UI animation | Library | MIT ✓ | 🛠 | Alternative to GSAP. |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) | Video from text or images | AI model | Apache-2.0 ✓ (weights Apache-2.0 ◐) | 🛠 | The 5B model runs on a 24 GB GPU. Later Wan versions are API-only. |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Video from text | AI model | Apache-2.0 ✓ | 🛠 | Check the weights you download. |
| [CogVideoX-2B](https://github.com/zai-org/CogVideo) | Video from text | AI model | Apache-2.0 ✓ (2B weights Apache-2.0 ◐) | 🛠 | **2B only.** The 5B models use a custom license. |

### Audio

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) | Songs, jingles, background music | AI model | MIT ✓ (weights MIT ◐) | 🛠 | Asks users to disclose AI use and check originality [[13]](https://ai-game.dev/packages/aigd.audio-ace-step-1-5). [Version 1](https://github.com/ace-step/ACE-Step) is Apache-2.0 ✓. |
| [Kokoro](https://github.com/hexgrad/kokoro) | Voice-over | AI model | Apache-2.0 ✓ (weights Apache-2.0 ◐) | 🛠 | Small enough for modest hardware [[14]](https://www.datacamp.com/blog/top-open-source-ai-audio-models). |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) | Expressive voice-over, voice cloning | AI model | MIT ✓ | 🛠 | Get consent before cloning a voice. |
| [Tone.js](https://github.com/Tonejs/Tone.js) | Coded sound and sonic branding | Library | MIT ✓ | 🛠 | |

### Lottie

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Lumetrope](https://github.com/thisisprabhat/lumetrope) | Lottie and dotLottie animations, plus GIF, WebP and WebM exports | App + MCP | MIT ✓ | 🎨 | Closest to a visual Lottie editor. New project, so test it first. |
| [OmniLottie](https://github.com/OpenVGLab/OmniLottie) | Lottie from text, images or video | AI model | Apache-2.0 ✓ (weights not checked) | 🛠 | Its training dataset is non-commercial (CC BY-NC-SA 4.0). Ask legal before commercial use. |
| [kin3o](https://github.com/affromero/kin3o) | Lottie from prompts | CLI | MIT ◐ (no LICENSE file) | 🛠 | Small project. README and package file say MIT. |
| [lottie-animator-skill](https://github.com/obeskay/lottie-animator-skill) | SVG to Lottie | Agent skill | MIT ✓ | 🛠 | Very small project. |
| [lottie-web](https://github.com/airbnb/lottie-web) | Lottie playback on the web | Library | MIT ✓ | 🛠 | |
| [dotlottie-web](https://github.com/LottieFiles/dotlottie-web) | dotLottie playback on the web | Library | MIT ✓ | 🛠 | |
| [lottie-ios](https://github.com/airbnb/lottie-ios), [lottie-android](https://github.com/airbnb/lottie-android) | Lottie playback in apps | Library | Apache-2.0 ✓ | 🛠 | |
| [ThorVG](https://github.com/thorvg/thorvg) | Fast vector and Lottie rendering | Library | MIT ✓ | 🛠 | |

### HTML5 ads

This is the weakest area. No production-grade ad studio passes the filter.

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Ad-builder-lite](https://github.com/HalfdanIsaksen/Ad-builder-lite) | Drag-and-drop HTML5 banners | App | MIT ✓ | 🎨 | Hobby scale. |
| [CreateJS / EaselJS](https://github.com/CreateJS/EaselJS) | Canvas animation for ads | Library | MIT ✓ | 🛠 | Aging. |
| [generator-banner](https://github.com/midnightprojects/generator-banner) | Banner ad starter files | Scaffold | MIT ◐ (no LICENSE file) | 🛠 | No commits since 2018. |

---

## 4. Design system and UI assets

Tokens, components, patterns, wireframes, prototypes, Figma and UI kits.

### Tokens and color

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Tokens Studio](https://github.com/tokens-studio/figma-plugin) | Color, spacing, elevation and type tokens in Figma | Figma plugin | MIT ✓ | 🎨 | Some features, such as themes and multi-file sync, need a paid key [[15]](https://github.com/tokens-studio/tokens-studio-for-figma-plugin-docs/blob/main/get-started/pro-licence.md). |
| [Style Dictionary](https://github.com/style-dictionary/style-dictionary) | Tokens exported to CSS, iOS and Android | CLI | Apache-2.0 ✓ | 🛠 | ~4k★. |
| [Terrazzo](https://github.com/terrazzoapp/terrazzo) | Tokens in the W3C community format | CLI | MIT ✓ | 🛠 | |
| [Leonardo](https://github.com/adobe/leonardo) | Accessible color scales | Web app + library | Apache-2.0 ✓ | 🎨 | From Adobe. |
| [Radix Colors](https://github.com/radix-ui/colors) | Ready-made color scales | Library | MIT ✓ | 🛠 | |
| [Open Props](https://github.com/argyleink/open-props) | Ready-made CSS tokens | Library | MIT ✓ | 🛠 | |

### Components and UI kits

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [shadcn/ui](https://github.com/shadcn-ui/ui) | Components and blocks you copy and own | Library + CLI | MIT ✓ | 🛠 | Default icons (Lucide) are ISC. |
| [Storybook](https://github.com/storybookjs/storybook) | Living component library and docs | App | MIT ✓ | 🛠 | ~85k★. Designers can browse it. |
| [Radix Primitives](https://github.com/radix-ui/primitives) | Accessible unstyled components | Library | MIT ✓ | 🛠 | |
| [Material UI](https://github.com/mui/material-ui) | Component library | Library | MIT ✓ | 🛠 | MUI X Pro and Premium are paid. |
| [Carbon](https://github.com/carbon-design-system/carbon) | IBM's design system | Library | Apache-2.0 ✓ | 🛠 | Trademark limits apply. |
| [React Spectrum](https://github.com/adobe/react-spectrum) | Adobe's design system | Library | Apache-2.0 ✓ | 🛠 | Trademark limits apply. |
| [Primer React](https://github.com/primer/react) | GitHub's design system | Library | MIT ✓ | 🛠 | Trademark limits apply. |
| [Material Web](https://github.com/material-components/material-web) | Google's Material components | Library | Apache-2.0 ✓ | 🛠 | In maintenance mode, looking for new maintainers. |

### Wireframes, prototypes and editors

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Excalidraw](https://github.com/excalidraw/excalidraw) | Wireframes, flows, sketches | App | MIT ✓ | 🎨 | ~138k★ [[16]](https://pasqualepillitteri.it/en/news/23619/free-figma-alternatives-2026). The hosted plus tier is paid. |
| [OpenPencil](https://github.com/open-pencil/open-pencil) | UI designs, components, tokens | App + CLI + MCP | MIT ✓ | 🎨 | Reads and writes .fig files and opens .sketch. Very active but young. |
| [draw.io](https://github.com/jgraph/drawio) | Wireframes, sitemaps | App | Apache-2.0 ✓ | 🎨 | See section 1 for asset terms. |
| [Graphite](https://github.com/GraphiteEditor/Graphite) | Vector and raster design | App | Apache-2.0 or MIT ✓ | 🎨 | Pre-1.0. |
| [Puck](https://github.com/puckeditor/puck) | Page layouts from your own components | Library | MIT ✓ | 🎨 | A developer sets it up first. |
| [Onlook](https://github.com/onlook-dev/onlook) | Visual editing of React apps | App | Apache-2.0 ✓ | 🎨 | |
| [OpenUI](https://github.com/wandb/openui) | UI code from prompts | App | Apache-2.0 ✓ | 🎨 | Bring your own AI key. |
| [screenshot-to-code](https://github.com/abi/screenshot-to-code) | UI code from screenshots | App | MIT ✓ | 🎨 | Bring your own AI key. |
| [Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) | Figma designs passed to coding agents | MCP server | MIT ✓ | 🛠 | |

---

## 5. Functional and campaign templates

Brand kits, slide decks, social templates, flyers, ebooks, business cards, print and sales collateral.

| Project | What it makes | Type | License | Who | Notes |
|---|---|---|---|---|---|
| [Presenton](https://github.com/presenton/presenton) | AI slide decks as editable PPTX or PDF | App + API + MCP | Apache-2.0 ✓ | 🎨 | ~12k★ [[17]](https://github.com/presenton). Can learn your template from an existing PPTX. |
| [Marp CLI](https://github.com/marp-team/marp-cli) | Decks from Markdown (PDF, PPTX, HTML) | CLI | MIT ✓ | 🛠 | A theme file acts as the brand kit. |
| [Slidev](https://github.com/slidevjs/slidev) | Interactive decks | CLI | MIT ✓ | 🛠 | Themes have their own licenses. |
| [reveal.js](https://github.com/hakimel/reveal.js) | HTML decks | Library | MIT ✓ | 🛠 | ~68k★. |
| [PptxGenJS](https://github.com/gitbrent/PptxGenJS) | Branded PPTX files at scale | Library | MIT ✓ | 🛠 | |
| [python-pptx](https://github.com/scanny/python-pptx) | Branded PPTX files at scale | Library | MIT ✓ | 🛠 | No commits since August 2024. |
| [Anthropic skills](https://github.com/anthropics/skills) | Decks and themed documents | Agent skills | Apache-2.0 ✓ (pptx, docx, theme-factory) | 🎨 | Works through Claude. |
| [Typst](https://github.com/typst/typst) | Flyers, one-pagers, ebooks, business cards | CLI | Apache-2.0 ✓ | 🛠 | The typst.app editor is proprietary. Community templates vary. |
| [Paged.js](https://github.com/pagedjs/pagedjs) | Print PDFs from HTML and CSS | Library | MIT ✓ | 🛠 | Good for brochures and ebooks. |
| [Quarto](https://github.com/quarto-dev/quarto-cli) | Ebooks, reports, decks | CLI | MIT ✓ | 🛠 | Bundles Pandoc, which is GPL. |
| [Filerobot Image Editor](https://github.com/scaleflex/filerobot-image-editor) | Social image edits: text, shapes, crops | Library | MIT ✓ | 🎨 | A developer embeds it first. |
| [Fabric.js](https://github.com/fabricjs/fabric.js) | Base for your own template editor | Library | MIT ✓ | 🛠 | |
| [Konva](https://github.com/konvajs/konva) | Base for your own template editor | Library | MIT ✓ | 🛠 | The engine behind the paid Polotno SDK. |
| [Puppeteer](https://github.com/puppeteer/puppeteer) | Social cards and PDFs from HTML templates | Library | Apache-2.0 ✓ | 🛠 | |
| [Playwright](https://github.com/microsoft/playwright) | Social cards and PDFs from HTML templates | Library | Apache-2.0 ✓ | 🛠 | |
| [qr-code-styling](https://github.com/kozakdenys/qr-code-styling) | Branded QR codes | Library | MIT ✓ | 🛠 | |

**Brand kits:** no turnkey app passes the filter. Combine Tokens Studio, the brand-guidelines skill, and Presenton or Typst templates.

---

## Coverage by asset

| Asset | Use | Gap |
|---|---|---|
| Logos | Z-Image or FLUX.2 klein 4B → VTracer → SVGO | No dedicated generator |
| Icons | Tabler, Phosphor, Heroicons, Material | None |
| Illustrations | Z-Image, Qwen-Image, canvas-design skill | Art packs are mostly CC0 or CC-BY |
| Infographics | AntV Infographic, ECharts, draw.io | None |
| Product photography | InvokeAI, Qwen-Image-Edit-2511, rembg | None |
| Avatars | Boring Avatars, DiceBear | DiceBear art is not MIT |
| Brand marks | VTracer, pwa-asset-generator | None |
| Font files | fontmake, fontTools | **No font library or font editor** |
| Type scales | Capsize, Tokens Studio, Style Dictionary | None |
| Headlines and taglines | Qwen3, gpt-oss | None |
| Messaging guidelines | Vale, brand-guidelines skill | None |
| Disclaimers | Vale rules | Needs legal review |
| Video | OpenCut Classic, Wan 2.2, Revideo | OpenCut is mid-rewrite |
| Audio | ACE-Step, Kokoro, Chatterbox | None |
| Motion graphics | Motion Canvas, Manim, Motion | Mostly code-based |
| Lottie | Lumetrope, OmniLottie, lottie-web | No mature visual editor |
| HTML5 ads | Ad-builder-lite, EaselJS | **No professional studio** |
| Design tokens | Tokens Studio, Style Dictionary, Terrazzo | None |
| Components and patterns | shadcn/ui, Radix, Storybook | None |
| Wireframes | Excalidraw, draw.io | None |
| Interactive prototypes | OpenPencil, Puck, Onlook, screenshot-to-code | No mature Figma-class tool |
| Figma and UI kits | OpenPencil, Tokens Studio, shadcn/ui | Most kits live outside GitHub |
| Brand kits | Tokens Studio + skill + templates | No turnkey app |
| Slide decks | Presenton, Marp, Slidev | None |
| Social templates | Filerobot, Puppeteer | **No Canva-class editor** |
| Flyers, ebooks, business cards, print | Typst, Paged.js, Quarto | Mostly code-based |

---

## Popular tools that fail the filter

| Tool | License | Notes |
|---|---|---|
| Penpot | MPL-2.0 ✓ | Established open Figma alternative |
| Satori | MPL-2.0 ✓ | Use Puppeteer or Playwright |
| Remotion | Custom ◐ | Free for individuals and companies of up to 3 people [[18]](https://www.remotion.dev/pricing) |
| tldraw | Custom ◐ | Production use needs a license key since version 4.0 |
| Polotno | Commercial ◐ | [[19]](https://polotno.com/legal/studio-license) |
| GSAP | Proprietary, no charge ◐ | Restricts use in competing no-code builders [[20]](https://gsapvault.com/gsap-license) |
| Remix Icon 4.9.0 and later | Custom ◐ | Version 4.8.0 and earlier stay Apache-2.0 |
| Lucide | ISC, part MIT ✓ | Permissive, but not on your list |
| Font Awesome Free | CC-BY-4.0, OFL and MIT ◐ | Mixed |
| ComfyUI | GPL-3.0 ✓ | |
| AUTOMATIC1111 WebUI | AGPL-3.0 ✓ | |
| FLUX.1 dev, FLUX.2 dev, FLUX.2 klein 9B | Non-commercial ◐ | FLUX.2 klein 4B passes |
| FLUX.3 Klein | FLUX Kommunity License ◐ | [[21]](https://en.wikipedia.org/wiki/Flux_(text-to-image_model)) |
| Qwen-Image 2.1 | Research only ◐ | Earlier versions pass [[2]](https://lustrastudio.co/blog/qwen-image-2-1-licence-commercial-product-photos) |
| DeepSeek-V3 | MIT code, custom weights ◐ | Commercial use is allowed |
| CogVideoX-5B | Custom weights ◐ | The 2B model passes |
| LTX-2 | Community license (weights) ◐ | Paid above $10M revenue [[22]](https://pixelrope.com/blog/best-open-source-video-model) |
| HunyuanVideo 1.5 | Community license ◐ | Limited by territory [[22]](https://pixelrope.com/blog/best-open-source-video-model) |
| Stable Diffusion 1.x and XL | OpenRAIL ◐ | |
| MusicGen, F5-TTS | Non-commercial weights ◐ | Code is MIT |
| Theatre.js | Core Apache-2.0, studio AGPL-3.0 ✓ | No commits since April 2024 |
| GrapesJS | BSD-3-Clause ✓ | |
| FontForge, Fontra | GPL ✓ | |
| FigmaToCode | GPL-3.0 ✓ | |
| Inkscape, GIMP, Blender, Krita, Scribus | GPL ◐ | |
| Glaxnimate, Synfig | GPL ◐ | Animation editors |
| Webstudio | AGPL-3.0 ◐ | |
| Quant-UX | GPL-3.0 ◐ | |
| CreateJS html5ads | No license file | Not safe to reuse |
| logocreator (Nutlope) | No license file | Not safe to reuse |

**Could not be confirmed:** `genmoai/mochi` (video) and `layerhub-io/react-design-editor` (social templates). Neither repo could be reached on GitHub, so both are left out.

---

## Suggested stack

| Need | Tools |
|---|---|
| Ideas and wireframes | Excalidraw, draw.io |
| Images and product shots | InvokeAI with Z-Image or Qwen-Image-Edit-2511 |
| Tokens and components | Tokens Studio → Style Dictionary → shadcn/ui + Storybook |
| Video and audio | OpenCut Classic, ACE-Step, Kokoro |
| Decks | Presenton, Marp |
| Print | Typst |
| Copy rules | Vale |

## Before you adopt anything

1. **Pin the version**, and re-check the license when you upgrade.
2. **Log each AI model** by code license, weights license and exact version.
3. **Watch trademarks.** MIT and Apache-2.0 do not grant rights to brand names or logos.
4. **Consider two exceptions.** Allowing OFL solves fonts. Allowing MPL-2.0 adds Penpot. Ask your legal team.

This is a research summary, not legal advice.

## Sources

Project licenses come from the linked repositories. Numbered claims come from:

1. <https://www.imagine.art/insights/what-is-qwen-image-edit>
2. <https://lustrastudio.co/blog/qwen-image-2-1-licence-commercial-product-photos>
3. <https://trendoday.com/github/repo/invoke-ai/invokeai>
4. <https://www.mrtechking.com/invokeai-github/>
5. <https://hysenlabs.com/projects/antvis-infographic>
6. <https://github.com/pmartins/drawio/blob/dev/README.md>
7. <https://en.wikipedia.org/wiki/Diagrams.net>
8. <https://www.dicebear.com/licenses/>
9. <https://www.dicebear.com/why-dicebear/>
10. <https://developers.google.com/fonts/docs/material_symbols>
11. <https://agentgid.com/guides/motion-design-studio-20-open-source-repos-checked/>
12. <https://github.com/ShaftHQ/shafthq.github.io/issues/1355>
13. <https://ai-game.dev/packages/aigd.audio-ace-step-1-5>
14. <https://www.datacamp.com/blog/top-open-source-ai-audio-models>
15. <https://github.com/tokens-studio/tokens-studio-for-figma-plugin-docs/blob/main/get-started/pro-licence.md>
16. <https://pasqualepillitteri.it/en/news/23619/free-figma-alternatives-2026>
17. <https://github.com/presenton>
18. <https://www.remotion.dev/pricing>
19. <https://polotno.com/legal/studio-license>
20. <https://gsapvault.com/gsap-license>
21. <https://en.wikipedia.org/wiki/Flux_(text-to-image_model)>
22. <https://pixelrope.com/blog/best-open-source-video-model>
