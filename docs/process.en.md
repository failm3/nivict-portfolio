# How NIVICT was built

[Portfolio](../README.en.md) · [Русский](process.md) · [Projects and sources](projects.en.md)

NIVICT is my personal portfolio. I selected the work, set the briefs, directed the visual design and approved the releases. I used AI assistants and automated checks for the website, film, documents and Figma migration. Individual case notes identify the source of the work. For example, I composed the MONO cover around a photograph by Travis Zhang. [Cover and credit](projects.en.md#mono)

## From individual cases to the exhibition

| Stage | Decision | Result |
|---|---|---|
| September 2026 | An early homepage already linked to separate case studies. Working versions and several homepage directions survive. The exact order of some explorations is unknown. | [Film about the process](https://nivict.ru/en/#portfolio-story) |
| November · navigation and visual design | The projects gained a shared entrance and retained distinct formats. CyberShield uses a conversation. STEREO opens into a festival programme. A diagonal cut connects the NIVICT mark, typography and applications. | [CyberShield](projects.en.md#cybershield) · [STEREO](projects.en.md#stereo) · [NIVICT Identity](projects.en.md#nivict) |
| 26–27 November · web and motion | I approved the bilingual site. The gallery received video encodes for different display sizes. I approved Take06, the poster and the stereo soundtrack for PRECISION ASSEMBLY. On the website, playback begins when the visitor starts the film. | [Interactive portfolio](https://nivict.ru/en/) · [Film with sound](https://nivict.ru/exhibition/story/precision-assembly-take06/NIVICT_Precision_Assembly_Take06.mp4) |
| 28 November – 1 December · editorial review | I approved the eight-card skills grid, confirmed the commercial origin of eight projects and selected Auras as its public name. The résumé and PDF portfolio can be read offline. | [Portfolio PDF](../pdf/portfolio-en.pdf) · [Résumé in Russian](../pdf/resume-ru.pdf) · [Auras](projects.en.md#auras) |
| December · working files | Editable frames were reconstructed from the published website. Case text and controls are separate from the original screen exports they contain. Layouts, themes and states have individual entry points. The GitHub index links each decision to a screen. | [Figma master](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-400279) · [Print documents](https://www.figma.com/design/EoEXSAHKDp4nohS9ywHrek?node-id=1506668602-3) |

## What an engineer receives

In RackTables, the user selects a server and a port. When the port is occupied, the error appears beside that field. The selected server stays in place. An engineer can check the rule by stepping through the form states and comparing the selected values. The RackTables handoff brief is marked Ready for dev in Figma. [Handoff brief in Dev Mode, Russian](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-400162&m=dev) · [Case study](https://nivict.ru/en/design/racktables/)

For the portfolio navigation, the inspector exposes Auto Layout, dimensions, padding and variant configuration. MONO takes a different approach: I chose the position and crop of the cover photograph to frame the curve of the wall. The navigation and the photograph respond to screen width in different ways. [Navigation component](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-100570) · [MONO](projects.en.md#mono)

The handoff note also demonstrates how the layout responds. The text takes two lines in a 1,020 px container and three at 800 px, with 10 px of padding on each side. Both language versions were tested in the Figma editor. [English note](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590559004-276) · [Russian note](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558932-276)

The team library includes Navigation / Item with 32 variants. Each text property names its label, language, width and theme. For example, the Russian Work link in light mobile navigation is identifiable separately from its English dark counterpart. [Component set](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-100569)

The master includes a nested Auto Layout in CyberShield’s situation picker, an image mask and a variant with a layout grid. Responsive frames retain their measured dimensions. The film keeps its original footage. Guest Player testing confirmed moving video and an active audio signal for Take06. [Nested layout](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-17655) · [Mask](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-5473) · [Grid](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-64216) · [Film in Player](https://www.figma.com/proto/bUW6tBzy0O6EtsI49Dreqb/NIVICT?node-id=590558575-180936&page-id=590558575%3A22&scaling=scale-down&content-scaling=fixed)

<a name="tools"></a>

## Tools and responsibilities

| Task | Tools | My role and the check |
|---|---|---|
| User flows and interfaces | Figma, screen exports, HTML prototypes | I chose what users would see and do next. CyberShield lets you trace a caller’s account through to a protective action. [Flow](projects.en.md#cybershield) |
| Components and design systems | Figma Design, variants, Variables, Auto Layout and Dev Mode | I retained the approved states and themes. Scripts checked instance, style and variable references. Dimensions and CSS are visible in Inspect. [Navigation variant](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-100570&m=dev) |
| Website and motion | React, TypeScript, CSS, GSAP, Vite | I set the composition and interaction requirements. AI assistants supported implementation. Review covered published states, responsive layouts and the light and dark themes where available. [Website](https://nivict.ru/en/) |
| Video and sound | Original video, WAV, FFmpeg, WebM masters and MP4 encodes | I approved the film’s picture and sound. Checks covered file hashes, duration and both channels against the original soundtrack. [Take06](https://nivict.ru/exhibition/story/precision-assembly-take06/NIVICT_Precision_Assembly_Take06.mp4) |
| AI assistance and automation | Agent briefs, JavaScript and Python scripts, browser measurements | I set constraints, selected directions and reviewed corrections. Scripts matched routes, dimensions, assets and frames. A mobile heading used the wrong Tektur width. The master was corrected using the original font axis. [Mobile screen](https://www.figma.com/design/bUW6tBzy0O6EtsI49Dreqb?node-id=590558575-167114) |
| Documents, release and acceptance | PDF, Git, GitHub, Playwright and Figma Player | I approved the text and project names. Guest access, visible output, transitions and media playback were tested independently. [Documents](https://www.figma.com/design/EoEXSAHKDp4nohS9ywHrek?node-id=1506668602-3) · [Public portfolio history](https://github.com/failm3/nivict-portfolio/commits/main/) |

## Interview walkthrough

1. **Introduce the work in half a minute.** “I design digital product flows. I’ll show one decision, how it appears in the interface and how an engineer can check it.”
2. **Spend two minutes in RackTables.** Show server selection, a port conflict and the preserved value. Explain why the error belongs beside the field. [Open the case](projects.en.md#racktables)
3. **Choose a second example.** For a mobile product, open Money Flow. For art direction, show MONO. Name one decision you made and point to its source. [Money Flow](projects.en.md#money-flow) · [MONO](projects.en.md#mono)
4. **Close with the handoff.** Open the navigation component or the frame marked Ready for dev. Show the specification, explain where automation helped and describe one defect found in review.
