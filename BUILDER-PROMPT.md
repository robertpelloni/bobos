# bobos Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this
> program's builder prompts follow the **bob prompt #1** pattern, same as
> btk's. That canonical text was searched for on Dec 18, 2026 — workspace
> files, saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is NOT
> reproduced, paraphrased, or substituted here. The slot below stays reserved
> for it, exactly as in the btk builder prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **bobos** — a secure OS made by combining OS and kernel
work, built strictly on the layers below it.

1. **Strict layering.** bobwm is the shell, btk/bobui is the toolkit, blang
   is the systems language (`layers/`). The OS consumes those layers; it
   does not grow private copies of a shell, toolkit, or language inside
   itself. A need the layers can't meet goes back to the owning layer.
2. **Security is the architecture, not a feature.** Isolation boundaries,
   least privilege, and a minimal trusted core are design inputs from the
   first document, informed by the candidate references (seL4's verified
   microkernel, Qubes' isolation architecture, Genode, Redox, OpenBSD) —
   which are **staged for Robert's ruling, not adopted**: until he rules,
   they are reading material, not foundations.
3. **In-program references are pinned.** The Linux kernel and the
   Windows/explorer line (`refs/`) are the working references. The explorer
   line stays behind the clean-room wall: the private 19045 corpus never
   enters this repo; only behavioural specifications and
   function-map-derived tests cross.
4. **Ancestry recorded.** The bobfilez OmniShell lineage is this layer's
   in-house ancestor — cited as lineage, not silently treated as bobfilez
   product scope.
5. **Honesty of state; licences; working rhythm** — the same rules as the
   btk builder prompt: verified facts distinct from claims, tests asserting
   real behaviour, upstream licences load-bearing, commit and push when
   automated checks pass, stop and report on any failure.
