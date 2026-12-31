# React Spectrum Skill Source

`skills/react-spectrum-s2/` is a verbatim mirror of the skill published by Adobe.

## Upstream

- Website: <https://react-spectrum.adobe.com/>
- Skill index: <https://react-spectrum.adobe.com/.well-known/agent-skills/index.json>
- Archive: `react-spectrum-s2.tar.gz`, resolved relative to the index, with its
  SHA-256 digest listed in the index

The archive is the source of truth for the skill's file set. Preserve upstream
content and frontmatter, including fields that local validators may not yet
recognize.

Do not sync from the older `/.well-known/skills/` endpoint. As of 2026-12-30 it
still responds but serves content last modified on 2026-08-04, while the archive
was published on 2026-12-04.

## Update

Run from the repository root in one Bash session with `curl`, `jq`, `tar`, and
`sha256sum` available. Download, verify, and compare first:

```bash
skill_name='react-spectrum-s2'
base_url='https://react-spectrum.adobe.com/.well-known/agent-skills'
work_dir=$(mktemp -d)

entry=$(curl -fsSL --max-time 20 "$base_url/index.json" \
  | jq -ec --arg name "$skill_name" '.skills[] | select(.name == $name)')
curl -fsSL --retry 3 --max-time 120 \
  "$base_url/$(jq -r '.url' <<<"$entry")" -o "$work_dir/skill.tar.gz"

printf '%s  %s\n' \
  "$(jq -r '.digest | ltrimstr("sha256:")' <<<"$entry")" \
  "$work_dir/skill.tar.gz" | sha256sum -c - \
  && mkdir "$work_dir/skill" \
  && tar -xzf "$work_dir/skill.tar.gz" -C "$work_dir/skill" --no-same-owner

diff -rq "skills/$skill_name" "$work_dir/skill"
```

Stop if the digest check fails. Review the differences, including any files
listed as `Only in skills/...`, which upstream has removed. Then replace the
mirror:

```bash
test -s "$work_dir/skill/SKILL.md" \
  && rm -r "skills/$skill_name" \
  && cp -r "$work_dir/skill" "skills/$skill_name"
```

## Verify

Confirm the mirror matches the archive, all files are non-empty, and the
repository exposes the skill:

```bash
diff -r "skills/$skill_name" "$work_dir/skill"
test -z "$(find "skills/$skill_name" -type f -empty -print -quit)"

npx --yes skills add . --list
git diff --check -- README.md docs/sources/react-spectrum.md
```

Adobe currently includes a `compatibility` field in `SKILL.md`. The local Codex
`quick_validate.py` may reject that field even though the `skills` CLI accepts
and discovers the skill. Do not remove it solely to satisfy that validator. Some
upstream reference files also contain trailing whitespace, so a repository-wide
`git diff --check` may report those verbatim lines.
