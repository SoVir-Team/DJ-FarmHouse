# CLAUDE.md — Skills & Repo Playbook

Compiled 14 Dec 2026 from 5 sources: the Coding/Dev repo list (13 Dec 2026), the MadeToScale Top 10 Design Skills guide,
SORRY-STEVE apple-design guide, Sanjai Builds WEB/02 Creative Web Repo Pack, and the open-source alternatives guide.
Use this file as a router: find the task below, load the named skill(s), follow the rules.

---

## 0. Ground rules (always on)

- **One workflow spine per project:** `superpowers` (default) OR `agent-skills-addy`, never both.
  `mattpocock-skills`, design and animation skills are add-ons to either one.
- **UI work starts with** `emilkowalski-skills:apple-design`; use `ui-ux-pro-max` / `taste-skill` for design judgement.
- **Playbook-only by default:** no upstream installer, setup script, hooks, API keys or accounts, and no live runs
  without my go-ahead for that specific step. A doc describing the setup is NOT the go-ahead.
- **Offensive/dual-use security** (strix, claude-red, pentagi, obscura…): only on systems I own or have written
  permission to test, with my go-ahead naming both the target and the skill.
- **Held / do not install:** `i-have-adhd`, `visual-explainer` (safety-flagged hooks/scripts). `agentic-awesome-skills`
  has 26,480 deleted files kept deleted on purpose; use only the 6 curated skills.
- **Copying sites:** reference/learning only. Never copy another site's assets or design and call it ours.
- **Evidence before claims:** run the check (tests, build, browser) before saying something is done.

## 1. Where things live (verified on disk 14 Dec 2026)

| What | Path |
|---|---|
| Skill marketplace (plugins) | `D:/workspace/voltex-skills/plugins/` — enable via `~/.claude/settings.json` → `enabledPlugins` |
| Cloned repos | `D:/workspace/repos/<name>/` (the old list says `~/workspace/repos/`; that path does not exist) |
| Catalog / MCP plugins | `D:/workspace/voltex-extras/plugins/` (`voltex-catalog`, `voltex-mcp`) |

**Enabled plugins now:** superpowers, agent-skills-addy, mattpocock-skills, emilkowalski-skills, ui-ux-pro-max-skill,
taste-skill, gsap-skills, remotion-skills, hyperframes, vercel-agent-skills, agentic-awesome-curated, voltex-catalog,
voltex-mcp, cloudflare.

**In the marketplace but OFF** (turn on in `enabledPlugins` when needed, don't re-clone): agent-reach, archify, brag,
career-ops, caveman, claude-mem, claude-seo, firecrawl-workflows, geo-seo-audit, geo-seo-claude, gstack, hypit, ifixai,
logo-design-skill, marketingskills, obscura, ponytail, scrapling, security-audit-skill, strix, understand-anything,
vercel-skills, voicestudio, ai-video-editor-cooked, anthropic-skills-repo.

**Listed but NOT cloned on disk:** andrej-karpathy-skills, headroom, context7, visual-explainer, i-have-adhd, hallmark,
impeccable, astryx, magic-mcp, modern-web-guidance, open-design, threejs-skills, motion-skills, 3d-model-anything,
cal-com, chatwoot, appflowy, openproject, wacrm, isha-home-addons, llm-gateway, rust-anything,
anthropic-cybersecurity-skills, claude-red, trufflehog, bla. Use their GitHub repo as reference only.

---

## 2. Task router — "I'm doing X, use Y"

| Task | Skills to load (in order) |
|---|---|
| New feature / anything creative | `superpowers:brainstorming` → `superpowers:writing-plans` → `superpowers:executing-plans` or `subagent-driven-development` |
| Unclear requirements | `agent-skills-addy:interview-me`, `mattpocock-skills:grilling`, `agent-skills-addy:idea-refine` |
| Spec first | `agent-skills-addy:spec-driven-development` (only if addy is the spine) |
| Writing code | `superpowers:test-driven-development` (or `mattpocock-skills:tdd`), `agent-skills-addy:incremental-implementation` |
| Bug / failing test | `superpowers:systematic-debugging`, `mattpocock-skills:diagnosing-bugs` |
| Before saying "done" | `superpowers:verification-before-completion` |
| Code review | `superpowers:requesting-code-review`, `agent-skills-addy:code-review-and-quality`, `mattpocock-skills:code-review`, `/code-review` |
| Simplify / smallest change | `agent-skills-addy:code-simplification`, `/simplify`; ponytail (off) = smallest complete change |
| API / module design | `agent-skills-addy:api-and-interface-design`, `mattpocock-skills:codebase-design`, `domain-modeling` |
| Docs / ADRs | `agent-skills-addy:documentation-and-adrs`, `agentic-awesome-curated:api-documentation-generator` |
| Security hardening | `agent-skills-addy:security-and-hardening`, `/security-review` |
| Performance | `agent-skills-addy:performance-optimization`, `cloudflare:web-perf`, `vercel-agent-skills:react-best-practices` |
| CI/CD, shipping | `agent-skills-addy:ci-cd-and-automation`, `shipping-and-launch`, `superpowers:finishing-a-development-branch` |
| Git hygiene | `agent-skills-addy:git-workflow-and-versioning`, `superpowers:using-git-worktrees`, `mattpocock-skills:pr` |
| Website / landing page | `apple-design` + `ui-ux-pro-max` + `taste-skill:design-taste-frontend`; finish with an anti-slop pass (see §4) |
| Design system / tokens | `ui-ux-pro-max-skill:design-system`, `ui-styling`, `brand` |
| Review an existing UI | `vercel-agent-skills:web-design-guidelines`, `emilkowalski-skills:emil-design-eng`, `break-ui` |
| Animation / motion | `emilkowalski-skills:animate`, `animation-vocabulary`, `animation-performance`, `improve-animations` |
| Scroll / timeline animation | `gsap-skills:gsap-scrolltrigger`, `gsap-timeline`, `gsap-react`, `gsap-performance` |
| Mobile web feel | `emilkowalski-skills:mobile-native`; React Native → `animate-expo`, `vercel-react-native-skills` |
| React / Next.js | `vercel-agent-skills:react-best-practices`, `composition-patterns`, `react-view-transitions` |
| Slides / presentation | `ui-ux-pro-max-skill:slides`, `anthropic-skills:pptx`; frontend-slides repo (not installed) |
| Architecture / flow diagrams | archify (enable plugin), diagram-design repo (not installed) |
| Charts / dashboards | `dataviz` |
| Video (code) | `remotion-skills:*`, `hyperframes:*` (start with `hyperframes:motion-doctrine`) |
| Cloudflare / Workers | `cloudflare:*` (`workers-best-practices`, `wrangler`, `nextjs-on-cloudflare`) |
| Deploy to Vercel | `vercel-agent-skills:deploy-to-vercel` (needs my go-ahead) |
| Scraping | `plugin_voltex-mcp_scrapling` MCP tools; scrapling repo |
| Browser testing | `agent-skills-addy:browser-testing-with-devtools`, chrome-devtools / playwright MCP |
| Understand a codebase | understand-anything / graphify (repos), `Explore` agent |
| Pick a SaaS starter | `D:/workspace/repos/awesome-saas-boilerplates` |
| Free APIs / free dev services | `D:/workspace/repos/public-apis`, `D:/workspace/repos/free-for-dev` |

---

## 3. apple-design — the cheat sheet (Emil Kowalski, from Apple WWDC talks)

Web-only (CSS/JS), not native iOS. Not from Apple. Test on a real phone.

**17 principles:** 1 respond on press (scale .97, 100ms) · 2 direct manipulation (1:1, keep grab point, pointer capture)
· 3 **interruptible** (most important: reverse mid-flight from where it is) · 4 springs, not curves · 5 velocity handoff
(v ÷ distance) · 6 momentum (d ≈ 0.998, predict landing, snap) · 7 spatial consistency (leave the way you came)
· 8 hint direction · 9 rubber-banding (0.55) · 10 gesture details (~10px threshold before drag) · 11 animate only
transform/opacity · 12 materials & depth (one glass layer, never glass on glass) · 13 multimodal feedback in the same
frame · 14 reduced motion · 15 typography (tighter tracking as size grows) · 16 Apple's eight principles: Purpose,
Agency, Responsibility, Familiarity, Flexibility, Simplicity, Craft, Delight · 17 process: prototype, slow-mo, real users.

| Thing | Number |
|---|---|
| Press feedback | `scale(0.97)` · 100ms, on touch-down |
| Default spring | damping 1.0 · response 0.3–0.4 |
| Move / reposition | damping 1.0 · response 0.4 |
| Rotation | damping 0.8 · response 0.4 |
| Drawer / sheet, after a flick | damping 0.8 · response 0.3 |
| Drag start | ~10px, then 1:1 |
| Past an edge | rubber-band, constant 0.55 |
| Flick landing | deceleration d ≈ 0.998 |
| Glass | `backdrop-filter: blur(20px) saturate(180%)` |
| Big headlines | `letter-spacing: -0.02em` |
| Reduce Motion | slides become cross-fades |

**60-second test:** press-and-hold shrinks before release · close a modal halfway and it turns around · a flick keeps
its speed and settles · dragging past the end stretches and springs back · Reduce Motion gives fades · biggest headline
has tighter tracking than body.

**Ready prompts:** "Use apple-design. Audit this app against it, list every problem worst first, fix the top five." ·
"…make every button, link and card respond on press with the scale-down." · "…turn my modal into an iOS sheet: drag to
dismiss, rubber-band at the top, spring 0.8/0.3, fully interruptible." · "…replace every CSS ease and fixed duration
with springs." · "…one translucent glass navbar, fix headline tracking per size." · "…add reduced-motion,
reduced-transparency and increased-contrast versions."

---

## 4. Design skills — MadeToScale Top 10 (by GitHub stars, Oct 2026)

| # | Skill | Repo | What it does | Installed here? |
|---|---|---|---|---|
| 1 | UI UX Pro Max | nextlevelbuilder/ui-ux-pro-max-skill | Styles, palettes, font pairs, UX rules → a design system | Yes (on) |
| 2 | Taste Skill | Leonxlnx/taste-skill | Anti-slop art direction (no purple gradient, no same cards) | Yes (on) |
| 3 | Archify | tt-a1i/archify | Plain English → architecture/workflow/sequence/data-flow diagram as HTML, PNG/SVG | Plugin, off |
| 4 | Website Cloner | JCodesMore/ai-website-cloner-template | Rebuild a reference layout in Next.js (Node 24+). Learning only | No |
| 5 | Diagram Design | cathrynlavery/diagram-design | 41 diagram types in brand colours; redraws draw.io/Mermaid | No |
| 6 | Frontend Slides | zarazhangrui/frontend-slides | Web-page-style slides, keyboard driven | No |
| 7 | Hallmark | Nutlope/hallmark | Builds a page, then lints it for AI-slop patterns (Node 18+) | No (not cloned) |
| 8 | Scroll World | oso95/scroll-world | 3D scroll landing page for any brand | No |
| 9 | Stitch Skills | google-labs-code/stitch-skills | Google Stitch designs → code (needs Stitch MCP) | No |
| 10 | Interface Skills | jakubkrehel/skills | Reviews layout, typography, colour, a11y, product writing | No |

**Combos:** website = 1 + 2 + 7 · wow brand page = 8 · client deck = 6 · docs/architecture = 3 + 5 · UI review = 10.
Skills load only after restarting Claude Code. Install only from original repos, read the README first (needs my go-ahead).

**Anti-slop landing prompt:**
```
Use apple-design, ui-ux-pro-max and taste-skill.
Build a landing page for [business] in [city]. Style: [minimal / editorial / brutalist].
No purple gradients, no emoji in headings, no 3 identical cards. Real section content, no lorem ipsum.
When done, audit for AI-slop patterns and fix everything flagged.
```

Other UI repos on the list: impeccable (design vocabulary + slop detector), astryx (Meta design system, React 19 +
StyleX), elevenlabs-ui (shadcn voice/audio components), magic-mcp (21st.dev components), modern-web-guidance
(211 modern HTML/CSS/JS guides), open-design. None cloned; shadcn MCP is available via voltex-mcp.

---

## 5. Creative web (3D, WebGL, scroll) — Sanjai WEB/02 pack

**Method:** study the site slowly → write down the 3 moments that stop you → map each moment to one repo → build ONE piece
(one scroll scene, one transition, one shader), then the next.

| Repo (all in `D:/workspace/repos/`) | Use it for |
|---|---|
| three-js | 3D scenes, cameras, models, lights, shaders |
| gsap + gsap-skills (on) | Timelines, ScrollTrigger, text effects |
| lenis | Smooth scroll that plays well with ScrollTrigger + WebGL |
| r3f-scroll-rig | Keep R3F 3D objects synced to HTML layout while scrolling |
| curtainsjs | Turn HTML images/videos/canvases into WebGL planes for shader effects |
| barba | App-like page transitions with hooks per page change |
| ogl | Minimal WebGL, lighter than three.js, for custom shaders |
| postprocessing | Bloom, depth of field, noise, glitch via one composer |
| aniso | Image → ASCII art (web tool, MIT) |
| kage-optimise | Scroll-driven 3D storytelling reference |

**Style recipes:** design magazine (giant type, collage, WebGL on scroll) = r3f-scroll-rig + curtainsjs + lenis + gsap + three ·
3D story (draw to enter, break glass, fly through, land in a city) = three + postprocessing + gsap + ogl ·
luxury film (letterbox, gold palette, line-art video, pixel transitions) = barba + gsap + curtainsjs + aniso + lenis.

Install: `npm i three gsap lenis` · `npm i @14islands/r3f-scroll-rig curtainsjs @barba/core` · `npm i ogl postprocessing`

**Build rules:** Vite single page runnable with `npm run dev` · own placeholder images/text, never the site's assets ·
60fps · respect `prefers-reduced-motion` · short comments saying which repo does what · plan first, then code.

---

## 6. Open-source alternatives (self-host instead of paying)

| Instead of | Use | Note |
|---|---|---|
| Higgsfield | Open Generative AI (Anil-matcha/Open-Generative-AI) | Big model catalog runs on paid MuAPI; local sd.cpp / Wan2GP engines are free |
| OpenRouter / LiteLLM | LLM Gateway (theopenco/llmgateway) | Model router, NOT an SEO tool. AGPL; BYOK free, hosted +5% |
| Notion | AppFlowy | Local-first, works with local Ollama |
| Asana / Jira | OpenProject | `docker compose up -d` |
| Calendly | Cal.com | Needs calendar OAuth creds in `.env` |
| Intercom | Chatwoot | Shared inbox + chat widget, AGPL |
| Loom | Cap (CapSoftware/Cap) | Local recording free; share links need cloud/S3 |
| ElevenLabs | OpenVoice / Piper / Coqui TTS | Clone only voices you have consent for |
| Wispr Flow | whisper.cpp + a dictation front-end | Fully offline |
| Semrush / Ahrefs | OpenCode SEO Suite (venomous2/opencode-seo) | Tooling free (MIT); data from paid DataForSEO |

7 of 10 are free end to end. Self-hosting trades a subscription for setup and upkeep.

---

## 7. Full repo index (77) — one line each

**Process / agents:** superpowers (plan/TDD/review) · mattpocock-skills (grill, spec, TDD, review) · agent-skills-addy
(spec → ship) · gstack (office-hours, plan review, QA, ship) · ecc (agent harness: skills, hooks, rules) · ponytail
(smallest complete change) · caveman (terse coding voice) · andrej-karpathy-skills* (coding guidelines) · agency-agents
(persona briefs) · agentic-awesome-skills (catalog; use 6 curated only) · anthropic-skills (docs, frontend, MCP builder,
skill-creator) · claude-code (plugins, hooks, changelog) · deepseek-harness (plugin harness) · ruflo (multi-agent
orchestration) · claude-mem (session memory, partial clone) · headroom* (context compression) · context7* (fresh library
docs) · graphify (code → knowledge graph) · understand-anything (codebase onboarding graph) · archify (diagrams) ·
visual-explainer* (HELD) · i-have-adhd* (HELD) · system-prompts-and-models (study prompts) · vercel-skills (`npx skills`
CLI) · agent-reach (16-platform research) · ifixai (audit AI agents) · artemis (Android phone agent; MCP available) ·
MiroFish (multi-agent simulation).

**Frontend / creative web:** emilkowalski-skills · taste-skill · ui-ux-pro-max-skill · hallmark* · impeccable* · astryx* ·
elevenlabs-ui · magic-mcp* · modern-web-guidance* · vercel-agent-skills · open-design* · aniso · barba · curtainsjs ·
gsap · gsap-skills · lenis · ogl · postprocessing · r3f-scroll-rig · three-js · threejs-skills* · kage-optimise ·
motion-skills* · 3d-model-anything* (LiDAR room → Three.js).

**Full-stack / tools:** awesome-saas-boilerplates · cal-com* · chatwoot* · appflowy* · openproject* · wacrm* (WhatsApp
CRM) · home-assistant-core · isha-home-addons* · OpenWA (self-hosted WhatsApp API) · llm-gateway* · public-apis ·
free-for-dev · freedomain (free domains + DNS) · nvm · rust-anything* · scrapling · obscura.

**Security (own/permissioned systems only):** anthropic-cybersecurity-skills* (community, 818 skills) · claude-red* ·
security-audit-skill (Cloudflare) · strix (AI pentest) · pentagi (pentest platform) · trufflehog* (secret scanning) ·
bla* (harden own release artifacts).

`*` = not cloned in `D:/workspace/repos/`. GitHub URLs are in `Coding-Development-Plan-Repos-and-Files-2026-12-13.md`.

**No-repo local skills:** madetoscale-top15 (router for the Top 15 coding stack), apple-design, sanjai-creative-web,
plus the 6 curated `agentic-awesome-curated:*` skills (brainstorming, code-review-checklist, frontend-design,
systematic-debugging, test-driven-development, api-documentation-generator).
