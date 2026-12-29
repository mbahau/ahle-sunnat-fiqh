# Contributing to Ahle Sunnat Hanafi Fiqh

Thank you for helping keep these skills accurate, dignified, and well-structured.

## Scholarly Standards (Required)
Every contribution **must** follow [`skills/fiqh-core/SKILL.md`](skills/fiqh-core/SKILL.md) and [`skills/fiqh-core/references/sources-and-adab.md`](skills/fiqh-core/references/sources-and-adab.md):

1. **Strict Scope:** Sunni Hanafi Barelvi (*Ahle Sunnat wal Jama'at — Maslak-e-Ala Hazrat*) rulings only. Do not blend non-Hanafi or non-Barelvi opinions into actionable guidance.
2. **Full Sacred Honorifics:** Never abbreviate (`SAW`, `PBUH`, `RA`, `AS`, `RH`). Always write blessings out in full.
3. **Zero Fabricated Citations:** Never invent Quran Surah/Ayah numbers, Hadith numbers, Fatwa numbers, or book volume/page numbers. Cite only what you have directly verified.
4. **High-Stakes Escalation:** Preserve the *Darul Ifta* escalation notices on *Talaq*, *Khula*, *Virasat*, lifetime property disputes, *Qasam*/*Mannat*, *Waqf* disputes, and *Takfir*.

## Structure & Quality Rules
- **No duplicates:** Before adding content or a new skill, check the existing 29 skills in [`README.md`](README.md). Cross-link to sibling skills instead of repeating rules.
- **Flat `skills/` layout:** Every skill must live at `skills/<skill-name>/SKILL.md` with lowercase kebab-case naming matching its YAML `name:` field.
- **Concise `SKILL.md`:** Keep `SKILL.md` focused and put detailed rulings, examples, and tables inside `skills/<skill-name>/references/`.
- **Clean PRs:** Group related changes into small, reviewable pull requests with clear source references in the PR description.

## Validation Before Opening a PR
Run the same check that runs in GitHub Actions:

```bash
python -c "
import json, re
from pathlib import Path
root = Path('.')
manifest = json.loads((root / 'plugin.json').read_text(encoding='utf-8'))
allowed = {'name','displayName','version','description','logo','suggestedPrompts','author','homepage','repository','disabled'}
assert set(manifest).issubset(allowed)
seen = set()
for d in sorted((root / 'skills').iterdir()):
    if not d.is_dir(): continue
    text = (d / 'SKILL.md').read_text(encoding='utf-8')
    m = re.match(r'^---\n(.*?)\n---\n', text, re.S)
    assert m, f'{d.name}: missing frontmatter'
    nm = re.search(r'^name:\s*(.+)$', m.group(1), re.M)
    assert nm and nm.group(1).strip() == d.name, f'{d.name}: name mismatch'
    assert re.search(r'^description:\s*(.+)', m.group(1), re.M), f'{d.name}: missing description'
    assert d.name not in seen, f'{d.name}: duplicate'
    seen.add(d.name)
print(f'OK: {len(seen)} skills validated')
"
```

If you have the Antigravity CLI installed, also run:
```bash
agy plugin validate --strict .
```
