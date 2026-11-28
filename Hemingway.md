The `hemingway` plugin: a rigorous copy-editing skill inspired by Hemingway's principles of clarity, directness and economy of words.

> New page, written from `README.md` on 2026-11-18. It has not been through `enrich`; check `plugins/hemingway/skills/hemingway/SKILL.md` for detail.

## Where it lives

* `plugins/hemingway/skills/hemingway/SKILL.md`
* `modes/`: one file per mode (`product-marketing.md`, `technical-spec.md`, `technical-blog.md`, `seo-blog.md`, `de-slop.md`), read only when its trigger phrase matches.

## What it does

* Analysis framework covering sentence complexity, passive voice, adverbs and jargon.
* Specialised modes for product marketing, technical specs, technical blogs, SEO blogs, and de-slopping AI text.
* Trigger-gated mode files, loaded only when their trigger phrase appears in the request.
