<p align="center">
  <img src="assets/logo.svg" alt="Ahle Sunnat Hanafi Fiqh logo" width="112" height="112" />
</p>

# Ahle Sunnat Hanafi Fiqh (`ahle-sunnat-fiqh`)

A modular, non-overlapping bundle of **29 Agent Skills** grounded in **Sunni Hanafi Barelvi** (*Maslak-e-Ala Hazrat*) scholarship.

Works seamlessly across major AI agents and platforms:
- **Google Antigravity (AGY)** — `plugin.json` + `skills/`
- **Claude Code** — `.claude-plugin/plugin.json` + `skills/`
- **OpenAI Codex CLI, Cursor, Copilot & `skills.sh`** — `AGENTS.md` + `skills/` (`npx skills add mbahau/ahle-sunnat-fiqh`)
- **Gemini CLI** — `gemini-extension.json` + `AGENTS.md` + `skills/`
- **ChatGPT, Claude & Gemini Web** — paste `skills/fiqh-core/SKILL.md` into instructions and attach `sources-and-adab.md` + any needed topic `SKILL.md` files (with web search enabled)

## Design Principles
- **Zero duplicates:** Every topic has one clear owner skill; related topics cross-link instead of copying rules.
- **Progressive disclosure:** Only the relevant skill loads per prompt (no always-on `rules/AGENTS.md` interfering with unrelated tasks).
- **Verified humility & online fallback:** Never fabricate Surah/Ayah, Hadith, or page citations. If a ruling is not yet inside a skill, agents must look it up exclusively from approved Sunni Hanafi Barelvi sources and provide proof (source + link). High-stakes personal matters escalate to a qualified living Sunni Hanafi *Darul Ifta*.

## Skill Index (29 Non-Overlapping Skills)

### Foundation, Creed & Seerah
| Skill | Primary Scope |
| :--- | :--- |
| `fiqh-core` | Core Adab, full honorifics, approved sources, *Hukm-e-Shar'i* definitions, response flow, and *Darul Ifta* escalation |
| `aqeedah` | Core *Ahle Sunnat wal Jama'at* (*Maslak-e-Ala Hazrat*) articles of faith |
| `quran-tilawat-adab` | *Adab* of touching, carrying, and reciting the Holy Quran (*Mushaf*) |
| `seerah-prophets` | *Seerah* of the Holy Prophet Muhammad (*Sallallahu Alayhi Wasallam*) |

### Purification & Worship (Ibadat)
| Skill | Primary Scope |
| :--- | :--- |
| `taharah-purification` | *Wuzu* (*Farz*, *Sunnah*, *Mustahab*, and breakers) |
| `salah-namaz` | Prayer timings (*Asr Mithlayn*, *Zawal*, sunrise/sunset *Makruh* windows) |
| `sawm-roza` | *Farz*, *Wajib*, *Sunnah*, and *Nafl* fasts and *Niyyah* rules |
| `ramadan-planner` | Practical daily *Ramadan* schedules balanced around work, study, and *Namaz* |
| `hajj-umrah` | *Hajj* (*Ifrad*, *Qiran*, *Tamattu'*) and *Umrah* pillars, *Wajib* acts, and *Sunnahs* |
| `qurbani-aqeeqah` | *Qurbani*/*Udhiyah* obligation (*Wajib* on *Sahib-e-Nisab*), animal criteria, and timing |
| `janazah-condolence` | End-of-life *Adab*, *Ghusl-e-Mayyit*, and *Kafan* rules |

### Money, Work, Charity & Property
| Skill | Primary Scope |
| :--- | :--- |
| `halal-finance-riba` | Zero-tolerance rules on *Riba*, *Gharar*, and *Qimar*/*Maysir* |
| `zakat-calculator-guide` | *Zakat* *Nisab* (gold/silver thresholds), *Hawl* (lunar year), and 2.5% calculation |
| `job-business-fiqh` | *Kasb-e-Halal* evaluation of jobs, employers, and business roles |
| `waqf-masjid-charity` | *Waqf* principles and *Sadqa-e-Jariyah* rules |
| `virasat-inheritance` | Mandatory order of estate settlement: funeral, debts, valid *Wasiyyah* (up to 1/3), then *Virasat* |
| `family-property-distribution` | Conditions of valid *Hiba* (gift) including possession (*Qabzah*) |

### Family, Gender-Specific & Social Rights
| Skill | Primary Scope |
| :--- | :--- |
| `nikah-marriage` | Choosing a righteous spouse, *Kafa'at*, and *Nikah* pillars (*Ijab-o-Qubool*, witnesses) |
| `family-rights-haq` | *Haq* of parents (respect, service, obedience within Shariah) |
| `parenting-tarbiyah` | Newborn *Azan*, *Iqamah*, *Tahneek*, and choosing good Islamic names |
| `women-specific-fiqh` | Concise summary of Hanafi Fiqh rules specific to women |
| `men-specific-fiqh` | Concise summary of Hanafi Fiqh rules specific to men |
| `neighbors-social-rights` | Rights of neighbors, guests, elders, teachers, and coworkers |

### Daily Life, Food, Health & Modern World
| Skill | Primary Scope |
| :--- | :--- |
| `halal-foods` | *Zabihah Halal* slaughter conditions and scrutinizing machine slaughter |
| `halal-lifestyle-pardah` | Clothing, *Satr*, modesty (*Haya*/*Pardah*), and avoiding *Khalwah* |
| `health-medicine-fiqh` | Medicine ingredients (alcohol/gelatin/porcine) and seeking *Halal* alternatives |
| `digital-modern-life` | Social media content, modesty, privacy, and avoiding *Gheebat*/fitnah online |
| `oaths-vows-kaffarah` | Categories of *Qasam* (oaths) and when *Kaffarah* applies |
| `sunnah-occasions-duas` | Sacred occasions (*Eid*, *Milad-un-Nabi*, *Shab-e-Barat*, *Shab-e-Qadr*, *Shab-e-Meraj*, *Ashura*, *Giyarwee Sharif*) |

## Disclaimer

These skills provide structured educational guidance aligned with *Kanzul Iman*, *Bahar-e-Shariat*, *Fatawa-e-Razawiyyah*, and classical Hanafi works. They do **not** replace a formal written *Fatwa*. For *Talaq*, *Khula*, *Virasat*, lifetime property disputes, *Qasam*/*Mannat*, *Waqf* disputes, or *Takfir*, always consult a qualified living Sunni Hanafi *Darul Ifta*.

## Validate & Install

### Google Antigravity
```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

### Public GitHub / `skills.sh` (Claude Code, Codex, Cursor, Copilot, etc.)
```bash
# Pick interactively
npx skills add mbahau/ahle-sunnat-fiqh

# Install a single skill
npx skills add mbahau/ahle-sunnat-fiqh --skill salah-namaz

# Install all skills
npx skills add mbahau/ahle-sunnat-fiqh --yes
```

### Claude Code / Gemini CLI / Web Chat
- **Claude Code:** Install via `npx skills add mbahau/ahle-sunnat-fiqh` or load directly via `.claude-plugin/plugin.json`.
- **Gemini CLI:** Compatible via `gemini-extension.json` (which reads `AGENTS.md` directly).
- **ChatGPT Custom GPT / Claude Projects / Gemini Gems:** Paste `skills/fiqh-core/SKILL.md` into Instructions, upload `skills/fiqh-core/references/sources-and-adab.md` plus your most-used topic `SKILL.md` files, and enable web search for the online fallback rule.

## Contributing & Policies
- [Contributing Guide](CONTRIBUTING.md) — source verification, naming, and validation rules
- [Code of Conduct](CODE_OF_CONDUCT.md) — *Adab*, humility, and respectful discourse
- [Changelog](CHANGELOG.md) — release history
- [License](LICENSE) — MIT License

## Before Submitting to the Antigravity Marketplace
- Add `"author"`, `"repository"`, and (optionally) `"homepage"` to `plugin.json`.
- Populate and verify the rulings inside each skill's `references/` directory from canonical Sunni Hanafi Barelvi texts.
- Run `agy plugin validate --strict .` locally and confirm zero errors.
