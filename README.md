> **Superseded by [protoLabsAI/brand-launch-archetype](https://github.com/protoLabsAI/brand-launch-archetype).**
> protoAgent's Social Marketing archetype is replaced by **Brand & Launch** (2026-10-01): the
> same Social Studio plugin for brand voice, norms, the queue, the linter and the export pack,
> plus a campaign plan, scripted screen recordings, GIFs, cards and operator approval. Use that
> bundle for new agents. This repo stays readable for existing installs and will be archived.

# social-archetype

The plugin bundle behind [protoAgent](https://github.com/protoLabsAI/protoAgent)'s
**Social Marketing archetype**. protoAgent's built-in picker no longer lists it. Install it from
this repo's URL, as below, and it then appears in the new-agent picker.

An agent that owns organic social: it holds the brand's voice, plans a balanced
calendar, drafts native to each platform, catches its own mistakes, and hands you a
pack you publish in ten minutes.

## Composition

| Member | Ships | Why it's here |
|---|---|---|
| `social` | [social-plugin](https://github.com/protoLabsAI/social-plugin) | The brand kit, the platform specs, the content queue, the linter, the export pack, writer, editor, researcher and deslop subagents, and nine skills |
| `artifact` | builtin | Quote cards, previews, and the visual assets a post needs |
| `notes` | builtin | Idea capture between planning sessions |

## It does not post

No platform credentials, no API keys, no outbound calls. The agent produces the
content; a person publishes it.

That's a decision, not an omission. Platform APIs are the expensive, brittle half —
each its own OAuth app, review process, and monthly bill — and the failure mode of an
autonomous poster isn't a typo, it's a confident wrong post that's permanent and
screenshot-able. Everything the archetype builds (brand kit, linter, queue, export) is
identical whether a person or an API sends the post, so nothing is wasted if that
changes. Until then: export CSV into whatever scheduler you already pay for.

## Install

Needs protoAgent 0.231.0 or later for the newest `social` release. In a protoAgent checkout
(or in the console: **Settings → Plugins → Install from URL**):

```
python -m server plugin install https://github.com/protoLabsAI/social-archetype
```

After install, enable the suggested list and say **"set up our brand kit"** — the
`brand-kit-setup` interview is what everything else is downstream of. Then
"plan two weeks of content".

## Pairs well with

- **[cowork-archetype](https://github.com/protoLabsAI/cowork-archetype)** — add it if you want
  LinkedIn PDF carousels, decks, and spreadsheet exports. It's kept out of this bundle
  because it pulls in a Python runtime an organic-social agent shouldn't need by default.
- **A Google connector** for reading the source material you repurpose from.

## Pin lifecycle (ADR 0049)

Member refs are release tags; `plugins.lock` records resolved SHAs;
`verified_against` is the core version this pin set was last verified on.
`scripts/check_bundle_updates.py` + the verify workflow keep pins moving only through
passing verification.
