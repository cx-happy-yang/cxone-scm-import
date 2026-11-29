# Import filters (include / exclude)

How the include/exclude group/repo filters work across all three import scripts, and what has
been verified. The logic is shared and lives in [`scm_common.py`](scm_common.py).

## Environment variables

| Script | Include | Exclude | Patterns file (added to include) |
| --- | --- | --- | --- |
| `gitlab_import.py` | `GITLAB_GROUP_INCLUDE` | `GITLAB_GROUP_EXCLUDE` | `GITLAB_GROUP_FILE` |
| `github_oauth_import.py` | `GITHUB_REPO_INCLUDE` | `GITHUB_REPO_EXCLUDE` | `GITHUB_REPO_FILE` |
| `github_app_import.py` | `GITHUB_REPO_INCLUDE` | `GITHUB_REPO_EXCLUDE` | `GITHUB_REPO_FILE` |

* Patterns are comma separated (`a, b ,c` is the same as `a,b,c`); whitespace around them is ignored.
* A patterns file holds one include pattern per line; blank lines and `#` comments are skipped.
* If the include list is empty, **everything** the token can see is selected (excludes still apply).
* If the exclude list is empty, nothing is excluded.

## Where the logic lives

| Function | File | Purpose |
| --- | --- | --- |
| `parse_patterns` | `scm_common.py:33` | Turns env var + file into a clean pattern list |
| `_matches` | `scm_common.py:41` | One pattern vs one path (with ancestor coverage) |
| `is_selected` | `scm_common.py:47` | One path vs the include/exclude lists |

Wiring:

* `gitlab_import.py:115` filters `path_with_namespace` (e.g. `group/subgroup/project`) for every
  project, after the archived / empty-repo skips.
* Both GitHub scripts filter `org/repo` via `collect_github_repos` (`scm_common.py:91`).

## Matching rules

1. **Patterns match the full path.** On GitLab the path is the full namespace
   (`group/subgroup/project`), on GitHub it is `org/repo`.
2. **A pattern also covers everything below it.** `_matches` checks the path and every ancestor
   prefix, so `team` matches `team`, `team/sub`, and `team/sub/repo`. This is why
   `platform/payments` selects every project under the `platform/payments` group.
3. **Exclude wins over include.** Excludes are evaluated first; a path matching any exclude
   pattern is skipped even if it matches an include pattern.
4. **Wildcards are shell-style, case-sensitive** (`fnmatchcase`). `*` matches any characters,
   including `/`, so `team/*/repo` also matches `team/a/b/repo`; `?` matches one character.
5. Matching is case-sensitive on purpose — GitLab and GitHub paths are case-sensitive.

## Verified behavior

The logic was exercised directly (no API calls needed — it is pure string matching) with the
README examples and edge cases:

| Case | Result |
| --- | --- |
| include `team-*` selects `team-alpha/repo`, rejects `other/repo` | ✅ |
| include `team` covers `team/sub/repo` (ancestor rule) | ✅ |
| include `team/sub` covers `team/sub/repo` but not `team/other` | ✅ |
| exact pattern `team/sub/repo` selects that project | ✅ |
| exclude `platform/legacy*` wins over include `platform` | ✅ |
| exclude `platform/legacy*` excludes the group itself, keeps `platform/payments` | ✅ |
| `*` spans path segments: `team/*/repo` matches `team/a/b/repo` | ✅ |
| empty include + empty exclude selects everything | ✅ |
| empty include, exclude `any` excludes `any/path` | ✅ |
| case-sensitive: `Team` does not match `team/repo` | ✅ |
| `parse_patterns("a, b ,,c")` -> `["a", "b", "c"]` (commas, whitespace, empties) | ✅ |
| empty env var -> empty pattern list | ✅ |

## Known limitations

1. **Trailing slash in a pattern silently matches nothing.** `team/` is a valid-looking pattern
   that never matches, because `fnmatchcase("team", "team/")` is `False`. Strip trailing slashes
   from patterns when writing them.
2. **`[` and `]` are character-class syntax** in `fnmatch` — a literal bracket in a group/repo
   name would not match itself. Extremely unlikely in practice.
3. The skip log line says "excluded by include/exclude filter" even when a repo simply matched
   no include pattern. Cosmetic only.
