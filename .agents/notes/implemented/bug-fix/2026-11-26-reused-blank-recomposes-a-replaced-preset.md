# Agent Note: A reused blank Session recomposes a replaced preset

Status: implemented

English | [中文](2026-11-26-reused-blank-recomposes-a-replaced-preset.zh.md)

## Problem

`session.create` reuses a named blank Session through `reuseLive()`, which compared the requested preset with `presetForSession()` — the preset **id** recorded in the Session log — and returned the live Agent unchanged when the two strings matched. A preset id names a composition, not a revision of it. When the definition behind an unchanged id is replaced, such as when a profile patch adds a model-visible tool row, the blank Session keeps the composition it was created under: the Agent stays bound to the retired generation, `select()` is never called, and the first turn of the "new conversation" runs the previous tool surface and prompt.

The registry already distinguishes the two. `select()` compares the requested definition's generation against the one the Agent runs and recomposes when they differ, and its own tests cover a repeated selection that recomposes once a definition was replaced. The live-reuse fast path returned before that comparison could run.

A Session that has started a turn is unaffected because it resumes instead, and `resume()` mounts the current generation. Only blanks are exposed, and they are exactly the Sessions a "New Session" click reuses, so the stale surface is reachable without any unusual operation.

## Decision

`reuseLive()` no longer short-circuits on the recorded id. It resolves the target preset and always calls `presets.select(live, target)`; the registry decides whether anything changes. When the Session records the requested preset and already runs its current revision, `select()` returns without appending an event, so the common path logs nothing and stays unchanged. When the definition was replaced, the selection recomposes and records `agent-preset/selected`.

`presets === undefined || target === undefined` still returns the live Session without a selection: a deployment without a roster has nothing to select, and a request that names no preset keeps the composition the Session already runs.

## Alternatives considered

**Give the registry a public accessor for the bound generation and compare in `reuseLive()`.** It would keep the decision in the caller, but `generationFor()` is private and the only public revision-aware entry point is `select()`. Adding an accessor duplicates a comparison the registry already makes correctly.

**Compare a composition hash or definition revision recorded on the Session header.** The Session log records an id, not a revision, and adding a durable field changes the persistence contract for every reader. `select()` needs no new field.

**Compose the target in `reuseLive()` and rebind the Agent directly.** That duplicates the mount bookkeeping (`retain`/`bind`/`collect`) that `recompose()` owns, including the `tools/change` notification and the retired-generation release.

## Consequences

A blank Session reused after its preset definition was replaced now runs the current composition, so a "New Session" in a Workspace whose blank predates a profile patch gains the newly declared tools. A blank that records a preset it already runs still logs nothing, so the fast path adds one registry call and no event.

The reuse path can now surface `agent-preset/locked` from `select()` when a turn started between the blankness check and the selection; the existing handler treats it as "not reusable" and creates a new Session, as it already did for a named preset that differs.

The test harness's `agentPresets` double now mirrors the registry's revision rule: a selection of the preset a blank already records logs nothing unless the test declares that definition replaced.
