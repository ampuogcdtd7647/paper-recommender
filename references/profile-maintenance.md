# Progressive Profile Maintenance

The skill separates four layers:

1. **Reusable skill source**: `SKILL.md`, scripts, examples, and documentation. It is versioned and should not contain user-specific state.
2. **Private profile**: user interests and project context. Start from the generic default and evolve it gradually.
3. **Private scan config**: an explicit allowlist of roots that may be inspected.
4. **Private history and audit log**: shown papers, sourced conversation events and a record of profile changes.

Project discovery also maintains a private `project-manifest.json` beside the
profile. The manifest is mechanical scan state (evidence paths and fingerprints),
while the profile is the derived research context used for recommendation.

This design is inspired by useful properties of agent memory systems such as Hermes: isolated profile state, bounded curated memory, and durable state across sessions. It intentionally adds candidate provenance and explicit file evidence so profile changes can be audited rather than silently treated as authoritative.

## Zero-personalization start

A new user can begin with:

```bash
python3 scripts/profile_manager.py init --output ~/.codex/paper-recommender/profile.json
python3 scripts/recommend.py build-queries --profile ~/.codex/paper-recommender/profile.json
```

The default profile is generic but usable. No project scan is required.

## Conversational configuration

Manual JSON editing is an implementation detail, not the intended user interface. A user should be able to say “configure paper recommendations” in chat and answer a short set of questions.

Codex should:

1. Read existing private state when present.
2. Ask about interests, active projects, and—only if local discovery is wanted—exact folder roots.
3. Offer the generic/no-scan default.
4. Write a temporary answers file outside the skill.
5. Preview `profile_manager.py configure`.
6. Obtain explicit confirmation.
7. Write with `--write` and optionally `--audit`.
8. Report the new state and how to revoke folder access.

The answers schema supports adding `roots`, removing roots with `remove_roots`, and replacing the complete allowlist with `replace_roots: true` plus `roots`. Mentioned paths are not authorization; the user must explicitly grant them.

## Search sources

Inspect `search_sources` in the private profile when the user asks which sites are configured. An absent or empty list uses general research queries. A source's `site` is a domain with an optional path for a web search engine's `site:` operator. Local scan roots are configured separately.

Use the existing `configure --answers` workflow. To add a source or edit it, supply its full settings under the same stable ID, as in `{"search_sources":[{"id":"example-guides","name":"Example guides","site":"example.org/guides"}]}`. Omit `project_id` for a global source, or include the ID of a project in the profile. To remove the source, use `{"remove_search_sources":["example-guides"]}`. Other entries are preserved. For a one-time request, apply the site restriction when searching in that conversation.

## Allowed-root transparency

A user can ask in the chat which folders the recommender may scan. Codex should run:

```bash
python3 scripts/profile_manager.py list-roots \
  --config ~/.codex/paper-recommender/scan.json
```

The command reports only the explicit allowlist, whether each path exists, scan depth, and lookback window. Missing config means no local folders are authorized. It never treats the current working directory, home directory, or a mentioned path as implicit permission.

## Optional project discovery

Create a private scan config:

```bash
python3 scripts/profile_manager.py init-scan \
  --output ~/.codex/paper-recommender/scan.json \
  --root ~/Documents \
  --root ~/Desktop
```

Only roots listed in the config (or passed explicitly for that run) are inspected. Preview first:

```bash
python3 scripts/profile_manager.py refresh \
  --profile ~/.codex/paper-recommender/profile.json \
  --config ~/.codex/paper-recommender/scan.json
```

Write the updated private profile:

```bash
python3 scripts/profile_manager.py refresh \
  --profile ~/.codex/paper-recommender/profile.json \
  --manifest ~/.codex/paper-recommender/project-manifest.json \
  --config ~/.codex/paper-recommender/scan.json \
  --write \
  --audit ~/.codex/paper-recommender/profile-audit.jsonl
```

The scanner is conservative:

- It skips common dependency, cache, build, VCS, and temporary directories.
- It skips filenames or paths that look secret or credential-related.
- It reads only configured text extensions and files below the size cap.
- It stores project roots, selected evidence paths, modification times, and extracted terms—not raw file bodies.
- It preserves projects marked `manual` or `curated`.
- It marks stale discovered projects inactive instead of deleting them immediately.
- It keeps the profile under `maintenance.profile_character_budget`.

A deterministic scanner is only a candidate generator. Codex may inspect the reported evidence and improve names, goals, summaries, and terms, but must not invent facts or bypass the allowlist. Read `references/manifest.md` for the manifest schema and the `recommendation_needed` refresh result.

## Feedback learning

Register presented papers with `recommend.py record-shown`. On follow-up turns the agent extracts supported signals and calls `feedback.py` as described in [conversation-feedback.md](conversation-feedback.md). To rebuild the derived preference snapshot:

```bash
python3 scripts/profile_manager.py learn-feedback \
  --profile ~/.codex/paper-recommender/profile.json \
  --history ~/.codex/paper-recommender/history.json \
  --write \
  --audit ~/.codex/paper-recommender/profile-audit.jsonl
```

The command rebuilds `feedback_preferences` from active events, so retractions and corrections do not leave accumulated topic pollution. Scanned projects remain unchanged. Manual topic lists are retained; old unproven learned topic lists are archived as `legacy_feedback_topics`, not silently treated as likes. Ranking with history derives preferences directly from events; without history it uses the last profile snapshot.

## Recommended automation split

- **Daily**: generate queries, search, rank, verify, present, record selection.
- **Weekly**: refresh the manifest/profile from authorized project roots and learn from history. Start paper search only when the refresh result or the weekly paper window requires it.
- **Occasionally**: ask Codex to curate the profile after reviewing the audit log.

Never update the reusable skill source or an automation prompt as part of normal personalization.
