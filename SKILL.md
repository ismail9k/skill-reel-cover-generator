---
name: reel-cover-generator
description: Create branded 9:16 Instagram Reel covers from scripts.
version: 0.3.0
author: Abdelrahman Ismail (ismail9k), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [instagram, reels, cover, thumbnail, image-generation, arabic, creator]
    related_skills: []
---

# Reel Cover Generator

Create high-retention, branded Instagram Reel covers from a supplied script. This skill converts the script into clear cover copy, selects an intentional visual system, and generates a 9:16 cover using Hermes `image_generate`—then visually verifies the result with `vision_analyze`.

The objective is not merely an attractive image: it is instant topic recognition while the viewer scrolls. Use supplied faces, products, UI, logos, or screenshots when the cover needs to depict real assets. For an illustrated or conceptual cover, references are optional.

## When to Use

- The user supplies a Reel/video script and asks for a cover, thumbnail, or visual.
- The user asks for `غلاف الريل`, `cover للسكريبت`, `thumbnail`, or `reel cover`.
- The user asks to change a Reel cover’s copy, palette, subject placement, theme, or overall mood.

Don't use this skill for a carousel, a presentation cover, or a long-form article hero unless the user explicitly wants this vertical cover format adapted.

## Design Principles

Apply these rules before selecting a theme:

1. **One idea, one glance.** A cover must communicate one promise; choose a single dominant subject and visual metaphor.
2. **Thumbnail first.** Prefer one short headline (ideally 3–6 words, maximum two lines) over detailed copy.
3. **Focal hierarchy.** Headline first, human/product/metaphor second, supporting detail third.
4. **Contrast earns attention.** Use one bright accent against a controlled background, not a rainbow of competing effects.
5. **Intentional empty space.** Reserve a clean high-contrast area for copy; do not put busy details behind the title.
6. **Believable integration.** A supplied face, UI, or product must belong to the scene through matching light, perspective, shadows, and colour grade.
7. **No generic AI wallpaper.** Every theme needs a specific visual metaphor connected to the script hook.

## Prerequisites

- A script, topic, or clear hook.
- A confirmed title. A subtitle is optional.
- At least one user-supplied reference image only when the final cover must depict a real person, product, logo, UI, or screenshot.
- Hermes `image_generate`, called with `aspect_ratio="portrait"` for the vertical 9:16 composition.

## Theme System

Choose **one primary theme**. Add a secondary modifier only when it strengthens the central idea (for example, `agentic-systems` with a `breaking-news` urgency modifier). Do not blend unrelated themes into an unfocused collage.

| Theme | Best hook | Palette & lighting | Composition / visual metaphor | Avoid |
|---|---|---|---|---|
| `ai-futuristic` | New AI model, future tech, LLM capability | Ink black, cobalt, violet, electric cyan; luminous rim light | A single holographic interface, neural light trails, or an abstract intelligence core | Random robot heads, dense circuits everywhere |
| `agentic-systems` | AI agents, automation, workflows, multi-step reasoning | Graphite, emerald/cyan signals, precise light paths | Visible nodes completing a journey, a task pipeline, orchestrated tool cards | Making the agent look like a humanoid employee |
| `product-launch` | New app, feature, device, or release | Dark premium base with the product colour as the accent; studio highlights | Hero product/UI floating on a restrained stage; one "new" burst only if warranted | Fake app screens, too many badges, cluttered launch posters |
| `breaking-news` | Surprise announcement, major change, urgent update | Black/charcoal, white, alarm red or electric orange; hard directional light | Editorial headline, breaking strip, one explosive subject or signal burst | Tabloid chaos, more than one urgency colour |
| `tool-showdown` | A vs B, benchmark, replacement, best-tool question | Two disciplined contrasting colour systems | Symmetrical split, clear centre divider, two tools facing one another | Invented company logos or unreadable microscopic scores |
| `cybersecurity` | Breach, hack, data leak, privacy warning | Near-black, crimson, amber warning light; sharp shadows | Cracked shield, exposed keyhole, redacted data, a single threat vector | Anonymous hooded-hacker stock imagery |
| `explainer` | How it works, tutorial, beginner guide | Light or deep neutral background with one confident accent | One clear diagram, layered concept, or object cutaway; ordered visual steps | Overloading the cover with a full tutorial |
| `myth-buster` | Misconception, unpopular fact, surprising correction | Clean contrast: neutral base, warning yellow or red strike-through | A false claim visually crossed out, then the decisive proof/answer | Aggressive clickbait that contradicts the actual video |
| `opinion-hot-take` | Strong viewpoint, debate, contrarian argument | Charcoal, deep orange/red, controlled sparks; editorial side light | Large facial expression or symbolic object with tension and asymmetry | Flames across the entire frame, rage-bait aesthetics |
| `weekly-briefing` | Weekly AI/tech/news roundup | Dark editorial blue/charcoal plus one bright brand accent | Magazine grid with one lead story and two or three small factual cues | Equal-weight collage of every story |
| `developer-workflow` | Coding, productivity, shipping, debugging | Dark terminal graphite, emerald/blue syntax glow, desk lighting | Clean code/editor frame, workflow arrows, one practical tool or result | Walls of unreadable code or fabricated terminal output |
| `data-insight` | Metrics, charts, research, trend, benchmark | Deep navy, teal/cyan, restrained data-orange | One oversized chart shape or number as the visual hero | Tiny charts, fabricated precise data, dashboard overload |
| `creator-economy` | Content tools, social strategy, creator news | Warm black/cream with orange, coral, or magenta accent | Phone/camera/mic as hero with a single platform or audience signal | Generic influencer poses and excessive platform logos |
| `human-story` | Personal lesson, career, behind-the-scenes, founder story | Natural editorial colours, authentic daylight or cinematic soft light | Human face and one meaningful contextual object; generous copy space | Overprocessed beauty retouching or synthetic facial features |

### Theme Selection Rubric

Use the script’s **actual promise** rather than a keyword alone:

- New capability or future-facing AI → `ai-futuristic`
- Agent workflows, automation, tool-calling → `agentic-systems`
- A named app/device/feature release → `product-launch`
- Surprise or immediate consequence → `breaking-news`
- Two options being judged → `tool-showdown`
- Risk, vulnerability, privacy, breach → `cybersecurity`
- Educational mechanism or steps → `explainer`
- Incorrect assumption corrected → `myth-buster`
- Argument or personal stance → `opinion-hot-take`
- Recurring news digest → `weekly-briefing`
- Practical engineering / building workflow → `developer-workflow`
- Numbers or trend analysis → `data-insight`
- Content creation / social business → `creator-economy`
- Personal narrative or career lesson → `human-story`

If two themes qualify, choose the one that best reflects the viewer’s reason to click, then name the other as a light modifier in the prompt rather than creating a 50/50 design.

## Procedure

### 1. Extract the cover strategy

Read the script and provide a compact strategy block in the user’s preferred conversational language:

> **Cover strategy**
> - **Language:** [Arabic / English / mixed, dominant language]
> - **Hook:** [one sentence: the reason a viewer stops]
> - **Tone:** [e.g. practical, urgent, provocative, optimistic]
> - **Theme:** `[primary-theme]` — [one sentence explaining the fit]
> - **Visual metaphor:** [one specific image or scene]

For Arabic social content, write natural Egyptian Arabic where it suits the creator’s voice; preserve English names and technical terms when they are clearer.

Completion criterion: the user can understand the cover concept and why it matches the script before choosing copy.

### 2. Offer high-retention title choices

Create three distinct title options in the script’s dominant language. Each must:

- be 3–8 words and fit within two lines;
- describe a real benefit, tension, surprise, or correction from the script;
- use simple vocabulary and strong verbs;
- avoid vague claims such as “you won’t believe this” unless the script substantiates them.

Vary the angles: one direct benefit, one curiosity/tension option, and one strong claim or question. Ask the user to select a number or provide custom wording. Do not generate before the title is confirmed unless the user explicitly asks you to decide.

Completion criterion: exact headline text is selected.

### 3. Offer subtitle choices

Offer three concise supporting subtitles—tool name, category, date/week marker, or clarifying phrase—or let the user say `skip`. A subtitle should add information rather than repeat the headline. English technical subtitles can accompany Arabic titles when natural.

Completion criterion: subtitle is confirmed or intentionally omitted.

### 4. Choose the layout archetype

Select one layout that gives the selected theme a clear visual hierarchy:

| Archetype | Use when | Layout |
|---|---|---|
| `human-hero` | The creator’s face/reaction is central | Headline in upper third; person fills lower half and looks toward copy |
| `product-hero` | The app, device, or UI is the point | Large product/UI in lower or centre field; clean headline region |
| `symbolic-hero` | The topic benefits from a visual metaphor | One oversized symbolic object; minimal supporting detail |
| `editorial-split` | Comparisons or a clear before/after | Two intentional sides; headline bridges or anchors the top |
| `diagram-story` | A mechanism needs fast explanation | One simple flow, chart, or cutaway with headline above |
| `magazine-brief` | Weekly recap or several related headlines | One lead subject, max three secondary visual cues |

Reserve roughly the top 28–35% for copy. For Arabic headline text, use right alignment and right-to-left reading order. For English, use left alignment unless the composition clearly calls for centred type.

Completion criterion: a single layout archetype, main focal object, and copy zone are selected.

### 5. Draft the prompt and get approval

Construct a complete prompt from the confirmed copy, theme, metaphor, layout, and assets. Show the prompt in a fenced code block and ask whether the user wants to copy it or generate inside Hermes.

Use this template:

```text
Portrait Instagram Reel cover, 9:16 vertical composition, premium editorial creator design.

STORY:
[ONE-SENTENCE HOOK FROM THE SCRIPT]

EXACT COVER COPY:
- Headline: "[TITLE]"
- [Subtitle: "[SUBTITLE]"]
- Render only this approved copy. No watermark, no invented words, no extra labels or logos.

LAYOUT:
- Archetype: [LAYOUT ARCHETYPE].
- Preserve the upper [right for Arabic / left or centred for English] 30% as a calm, high-contrast copy zone.
- Headline is large, bold, sharp, and readable at thumbnail size; maximum two lines.
- [Describe subject placement, gaze direction, object scale, and negative space.]

THEME:
- Primary: [THEME]. [PALETTE, LIGHTING, AND VISUAL METAPHOR FROM THE TABLE.]
- [Optional light modifier: SECONDARY THEME, used only as a subtle accent.]

ASSET INTEGRATION:
- [If references exist: Preserve the distinctive identity and important details of the provided person/product/UI. Match scene lighting, perspective, reflections, and shadows; do not make it look pasted on.]
- [If no references: Create a clean conceptual hero visual; do not include recognizable brands or people.]

ART DIRECTION:
Cinematic but restrained, strong focal hierarchy, clean edges, deliberate negative space, controlled texture, real editorial depth. The result should be immediately understandable while scrolling Instagram. Avoid generic AI imagery, busy collage layouts, unreadable small text, watermarks, and unrequested branding.
```

Remove all unused bracketed lines—especially the subtitle—before presenting the final prompt. If the user chooses to copy it, acknowledge and stop.

Completion criterion: the user approves generation in Hermes or has a complete, copyable prompt.

### 6. Gather and map reference assets

Ask only for the assets necessary to fulfil the composition. The user can attach an image or provide an absolute local path.

| Asset | Ask for when | Prompt direction |
|---|---|---|
| Portrait/half-body photo | The user wants themselves or another person featured | Preserve facial identity; position as `human-hero` with room for copy |
| Product/app/UI screenshot | Specific feature or app is the subject | Preserve recognisable UI/product details; use as `product-hero` |
| Logo or brand mark | The user has rights and specifically wants branding | Use small and intentional; never make it a watermark |
| Chart, chart screenshot, report | The precise data visual is meaningful | Retain its key shape, not every tiny label |
| Style reference | The user wants a particular art direction | Copy mood/composition, not text or brand marks |

A reference is not required for a conceptual cover. Do not silently reuse an earlier asset when the topic or intended subject has changed.

Completion criterion: all necessary assets are available, or the user confirms a no-reference conceptual composition.

### 7. Generate with Hermes

Call Hermes `image_generate` using:

- `prompt`: the approved prompt updated with the final asset directions;
- `aspect_ratio`: `"portrait"`;
- `image_url`: a primary image only when the user wants an existing composition directly transformed;
- `reference_image_urls`: one or more supplied portraits, UI, product, logo, chart, or style references.

For a new conceptual cover, omit `image_url`; use `reference_image_urls` only when they provide meaningful guidance. Use absolute local paths or public URLs.

Completion criterion: `image_generate` returns an image path or URL.

### 8. Inspect, deliver, and refine

Use `vision_analyze` before delivery. Inspect at least:

- vertical 9:16 framing;
- headline/subtitle spelling, placement, and legibility;
- alignment appropriate to the headline language;
- theme palette, metaphor, and layout hierarchy;
- natural integration of all supplied assets;
- absence of unintended text, watermarks, and unrequested logos.

Image generators can render text imperfectly, particularly Arabic. If text is incorrect, truncated, or garbled, regenerate with stronger exact-copy instructions and a simpler copy zone. If exact spelling remains critical after reasonable retries, offer a text-free artwork variant that preserves the copy zone for final typography in a design editor.

Deliver the generated image and state the selected title, subtitle (if any), theme, and layout. Invite a concrete refinement: palette, background, copy position, typography scale, subject pose/scale, metaphor, or asset placement.

Completion criterion: the cover passes the checklist or the user requests a named revision.

## Quick Reference

```text
image_generate(
  prompt=<approved Reel-cover prompt>,
  aspect_ratio="portrait",
  image_url=<optional primary source image>,
  reference_image_urls=[<optional additional references>]
)

vision_analyze(
  image_url=<generated image path or URL>,
  question="Verify 9:16 framing, exact cover copy, thumbnail legibility, theme fidelity, asset integration, and unintended text or watermarks."
)
```

## Pitfalls

- Never output square or landscape artwork; use `aspect_ratio="portrait"`.
- Do not force every cover into a neon-AI look. Follow the chosen theme and visual metaphor.
- Avoid crowded collages: one hero plus up to three supporting cues is usually enough.
- Do not promise exact text without inspecting the rendered image. Arabic copy needs especially careful visual QA.
- Do not invent product UI, benchmark scores, data values, brands, or logos presented as factual.
- Do not use a recognisable person, product, or logo unless the user provides it or clearly has the right to use it.
- Avoid adding watermarks, brand marks, or copy beyond the user-approved title and subtitle.

## Verification Checklist

- [ ] Headline is confirmed, short, and readable at thumbnail size.
- [ ] Subtitle is confirmed or intentionally absent.
- [ ] One primary theme, one visual metaphor, and one layout archetype drive the design.
- [ ] Cover is vertical 9:16 with a protected copy zone.
- [ ] Theme palette and energy match the script’s actual hook.
- [ ] Any supplied person/product/UI is naturally integrated and recognisable.
- [ ] Cover copy was visually checked for exactness and legibility.
- [ ] No accidental text, watermarks, fabricated data, or unrequested branding appears.
