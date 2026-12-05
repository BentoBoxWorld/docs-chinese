# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Chinese translation of the BentoBoxWorld documentation site. It is a [Zensical](https://zensical.org) project (the successor to Material for MkDocs; it reads the MkDocs-style `mkdocs.yml`) that publishes the user-facing docs for BentoBox, its game modes, and its addons. The English source lives at https://github.com/BentoBoxWorld/docs — this repo mirrors that structure with content translated into Chinese. The current working branch is typically `update/sync-with-english`, which is used to pull new English content over and translate it.

## Common commands

```bash
pip install -r requirements-zensical.txt    # Python 3.10+; installs Zensical (no MkDocs packages needed)
zensical serve                       # local preview at http://localhost:8000
zensical build                       # build static site into ./site
```

Note: `requirements.txt` is the MkDocs fallback (`pip install -r requirements.txt && mkdocs build`); Zensical reads the same `mkdocs.yml`. Read the Docs runs `zensical build` on Python 3.12 (see `.readthedocs.yml`), and `.github/workflows/zensical.yml` runs the same build on every push and PR. Zensical does not support the `git-revision-date-localized` plugin, so the "last updated" line is not shown.

## Architecture

Three pieces work together to produce the site:

1. **`mkdocs.yml`** — defines the navigation tree (in Chinese), theme, markdown extensions, and the plugin chain (`search`, `git-revision-date-localized`, `minify`, `macros`). The nav is the source of truth for which pages are published; new translated pages must be added here or they will not appear.

2. **`docs/`** — the translated Markdown content, organized to mirror the English repo:
   - `BentoBox/` — core BentoBox docs and About/ pages
   - `gamemodes/<Name>/` — one folder per game mode (AcidIsland, BSkyBlock, etc.)
   - `addons/<Name>/` — one folder per addon (Bank, Challenges, Level, …)
   - `Tutorials/` — API and general tutorials
   - `stylesheets/bentobox-theme.css` — Blueprint palette override for Material slate (navy/cyan; Space Grotesk + Inter Tight + JetBrains Mono); also defines `.bb-*` layout classes for `docs/index.md`
   - `stylesheets/icons-minecraft-0.5.css` — referenced via `extra_css`

### Homepage (`docs/index.md`)

`index.md` is structurally different from all other pages. It uses `hide: [navigation, toc]` frontmatter and its body is a single raw HTML block (no Markdown) built from `.bb-*` CSS classes defined in `bentobox-theme.css`. Do not add Markdown content or macros directly inside the `.bb-homepage` wrapper — use plain HTML.

3. **`main.py`** — an `mkdocs-macros` module that injects Jinja-callable macros into every page. Pages call these macros (e.g. `{{ translations(123, [...]) }}`) and the macro generates a Markdown table on the fly. The important macros are:
   - `translations(gitlocalize_id, available_translations)` — emits the "help us translate" admonition + a table of all supported languages, marking which have translations available. The intro/admonition text is **already Chinese-translated** in `main.py` itself; English source has the English version. When syncing, keep the Chinese intro intact.
   - `addon_description(addon_name, beta=False)` — emits the standard "Useful links" box (GitHub repo, issues, CI) for an addon. The labels are Chinese-translated.
   - `placeholders_bundle` / `placeholders_source` — read `data/placeholders.csv` and emit placeholder tables for game modes / addons.
   - `flags_bundle` / `flags_source` — read `data/flags.csv` and emit protection/setting flag tables, joining against `data/minecraft-block-and-entity.json` via `icon_css()` to render Minecraft block icons.

   Because table data comes from CSVs at build time, the **column headers in those tables remain in English** — translating them requires editing `main.py`, not the Markdown pages.

4. **`data/`** — the CSV/JSON sources that drive the macro-generated tables (`flags.csv`, `placeholders.csv`, `permissions.csv`, `minecraft-block-and-entity.json`). These are typically synced verbatim from the English repo; do not translate column values that are referenced as IDs in code.

## Translation workflow notes

- This repo's purpose is translation, not original authoring. When the English `docs` repo gains new pages, they should be copied here, translated, and added to the `nav:` section of `mkdocs.yml` (under the appropriate Chinese section heading).
- Page filenames and folder paths must match the English repo so internal links and image paths resolve identically.
- Macro calls (`{{ ... }}`) inside Markdown pages should be left as-is — the macro output handles its own (mostly Chinese) text.
- `site/` and `__pycache__/` are build/runtime artifacts and should not be committed.

## Chinese style guide (tone and terminology)

The goal is Chinese that sounds like it was written by a Chinese Minecraft player — crisp, confident and cool (酷、干脆), the kind of docs a 主播 is happy to show on stream. Never 翻译腔, never a government form.

**Register by audience**

- **Player-facing pages** (Player Guide, game mode pages, FAQ, player sections of addon pages): casual, punchy 你-form. Short sentences, confident tone: 「搞定」「就这么简单」「放心」「尽管来」. Light gamer flavour is fine; no crude slang, no meme overload, no cutesy 哦～/呢～ spam.
- **Admin / developer pages** (config, permissions, API, installation): plain, clear 你-form written for server owners — direct and natural, not chatty.
- Use 你, not 您, everywhere.
- Command tables: column header 「作用」, entries as short verb phrases (「给岛起名」), not 「用于进行……的操作」.

**Terminology** (match Minecraft's official zh-CN names and the in-game BentoBox `zh-CN` locale)

- Island: 岛 in casual prose (「领岛」「锁岛」「你的岛」); 岛屿 is fine in headings and wherever it mirrors in-game text (岛屿等级). SkyBlock as a genre: 空岛.
- Home = 家 (never 「家点」); spawn = 出生点 (never 「生成点」); owner = 岛主; team = 队伍/队友; addon = 附属; warp = 传送点; ban = 禁止/封禁.
- Use Minecraft's official zh-CN item/block/mob names (e.g. 樱花木船, 溺尸, 末影珍珠).

**Avoid 翻译腔**

- Don't pile up 「你的」 — Chinese drops possessives when obvious (「回家」 not 「回到你的家」).
- No calques: 「这个页面涵盖了……」, 「就这样。其他一切都是可选的。」 (→ 「搞定，剩下的看你心情」), 「可以被……」 passives, 「进行……操作」, 「允许你……」, 「请注意」 stacks.
- Rewrite the sentence the way a Chinese writer would say it; don't keep English word order or sentence boundaries.
- Intros: short and punchy, subject-less, e.g. 「一个方块，一个开局。挖下去，看它变成什么。」 Match the mode's mood — upbeat for SkyBlock/OneBlock, colder and quieter for dark modes.

**Chinese-only content — keep it when syncing from upstream:** the 直播与视频 section (`{ #streaming }`) at the end of `docs/BentoBox/Player-Guide.md` and the STREAMERS card on `docs/index.md`.

**Never change** heading anchors (`{ #player-guide }`), macro calls, links, code spans, code blocks, commands, permissions, placeholders, file names, or the text of headings that have no explicit `{ #id }` (other pages may link to their auto-generated anchors). Never add, drop or change facts.
