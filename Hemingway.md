The `hemingway` plugin: a rigorous copy-editing skill inspired by Hemingway's principles of clarity, directness and economy of words.

> Written from `README.md` on 2026-11-18; enriched from `SKILL.md` on 2026-11-28.

## Where it lives

* `plugins/hemingway/skills/hemingway/SKILL.md`
* `modes/`: one file per mode (`product-marketing.md`, `technical-spec.md`, `technical-blog.md`, `seo-blog.md`, `de-slop.md`), read only when its trigger phrase matches.

## What it does

* Analysis framework covering sentence complexity, passive voice, adverbs and jargon.
* Specialised modes for product marketing, technical specs, technical blogs, SEO blogs, and de-slopping AI text.
* Trigger-gated mode files, loaded only when their trigger phrase appears in the request.

## How it works

* **Thresholds:** sentences over 25 words are "hard to read", over 40 "very hard". Grade-level targets are 6-8 for general text, 9-12 for professional or technical, above 12 too complex.
* **Fixed output shape:** Summary with stats, Issues Found, a full Revised Version, then Key Takeaways.
* **Two kinds of mode:**
  * *Standard modes* ("Quick review", "Just stats", "Focus on [X]", "Make it shorter") live inline in `SKILL.md` and cut or narrow the output.
  * *Specialised modes* are the `modes/` files. Each adds a layer on top of the core framework rather than replacing it.

## Gotchas

* **One trigger fires at most one specialised mode.** A request naming two (say "de-slop this tech blog") gets one layer, not both.
* **Modes key on the trigger phrases `SKILL.md` lists** ("tech blog", "seo content", "deslop"…), not on the kind of text supplied.
* **Stats are the model's own estimate:** the plugin has no script, so word counts and the Flesch-Kincaid grade are approximations, not measurements.
* **Passive voice is flagged every time,** with a note where it is justified (unknown actor, deliberate de-emphasis), so expect flags on legitimate uses.
