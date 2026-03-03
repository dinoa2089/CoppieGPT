# CoppieGPT Test Coverage Analysis

## Executive Summary

CoppieGPT currently has **zero test coverage** because the repository contains no executable
source code, no test files, no testing frameworks, and no CI/CD pipeline. The entire project
consists of a single `README.md` file (a reference guide of 232 copywriting frameworks/formulas)
and a logo image.

Despite being a documentation-only repository today, there are several concrete, high-value
opportunities to introduce testable structure and validation. This analysis identifies existing
data quality issues and proposes a phased approach to adding tests.

---

## Current State

| Metric | Value |
|---|---|
| Source files | 0 |
| Test files | 0 |
| Test frameworks configured | None |
| CI/CD pipeline | None |
| Lines of code | 0 |
| Lines of markdown content | 266 |
| Test coverage | N/A (no code to cover) |

### Repository contents

```
CoppieGPT/
├── README.md              (266 lines — all project content)
├── coppiegpt-logo.png     (logo image)
└── .git/
```

---

## Existing Data Quality Issues Found

Even without executable code, the `README.md` already contains data integrity issues that
automated tests would catch:

### 1. Broken numbering in the "52 Frameworks" section

- **Line 67**: Item 39 is missing its number. It reads `**CTR**` instead of `39. **CTR**`.

### 2. Duplicate numbering in the "180 Copywriter's Formulas" section

- **Lines 143-144**: The number `60` is used twice. "Voss's Negotiation Framework" and
  "The 4 M's of Marketing" are both numbered `60`. Every subsequent item is off by one.

### 3. Skipped numbering in the "180 Copywriter's Formulas" section

- **Line 226**: Number `140` is missing entirely. The list jumps from `139. The S.T.O.R.Y.
  Selling System` directly to `141. The S.I.M.P.L.E. Formula`.

### 4. Inconsistent formatting

- Some formula descriptions use double-space before the dash separator (`  -`) while the
  frameworks section uses single space (` -`).

### 5. Prompt #2 formula count claim is unverified

- The README claims "up to 232 different copywriting frameworks and formulas" (52 + 180),
  but the actual count in Prompt #2's comma-separated list has never been validated against
  the detailed sections below it.

---

## Proposed Test Improvements

### Phase 1: Content Validation Tests (High Priority)

**Goal**: Catch data quality issues like those listed above automatically.

**Approach**: Extract the frameworks and formulas into a structured data format (JSON or YAML)
and write validation tests.

#### Recommended structure

```
CoppieGPT/
├── data/
│   ├── frameworks.json        # 52 frameworks with name, acronym, components
│   └── formulas.json          # 180 formulas with author, name, components
├── tests/
│   ├── test_data_integrity.py # or .js — validate data structure
│   └── test_readme_sync.py    # ensure README stays in sync with data files
├── README.md
└── ...
```

#### Specific tests to write

| Test | What it validates |
|---|---|
| `test_framework_count` | Exactly 52 frameworks exist in the data file |
| `test_formula_count` | Exactly 180 formulas exist in the data file |
| `test_total_count_matches_claim` | Total (232) matches the claim in the README |
| `test_sequential_numbering` | No gaps or duplicates in numbering |
| `test_no_empty_fields` | Every entry has a name and at least one component |
| `test_no_duplicate_names` | No two frameworks/formulas share the same name |
| `test_prompt2_completeness` | Every framework/formula in the data files appears in Prompt #2's comma-separated list, and vice versa |
| `test_formatting_consistency` | All entries follow the same markdown pattern |

#### Estimated impact

These tests would have immediately caught all 5 data quality issues identified above.

---

### Phase 2: Prompt Validation Tests (Medium Priority)

**Goal**: Ensure the training prompts are well-formed and internally consistent.

#### Specific tests to write

| Test | What it validates |
|---|---|
| `test_prompt_sequence` | Prompts are numbered sequentially (1, 2, 3) |
| `test_prompt_not_empty` | No prompt is blank or whitespace-only |
| `test_prompt_max_length` | Each prompt fits within ChatGPT's input limits |
| `test_prompt_references_valid` | Any framework/formula name referenced in a prompt exists in the data |
| `test_version_consistency` | The version string (v1.0) is consistent across all prompts |

---

### Phase 3: Build a Lightweight CLI or Library (Lower Priority)

**Goal**: If the project evolves beyond documentation, wrap the data in a small utility that
can be tested with standard tools.

#### Example functionality to test

- **Formula lookup**: Given a name or acronym, return the formula details
- **Random selection**: Given a count, return N random formulas (the core CoppieGPT behavior)
- **Prompt generator**: Assemble the 3 training prompts from the structured data
- **Search**: Find formulas by component keyword (e.g., "urgency", "proof")

#### Example test cases

```python
def test_lookup_by_acronym():
    result = lookup("AIDA")
    assert result.name == "AIDA"
    assert result.components == ["Attention", "Interest", "Desire", "Action"]

def test_random_selection_returns_correct_count():
    results = get_random_formulas(6)
    assert len(results) == 6
    assert len(set(r.name for r in results)) == 6  # all unique

def test_search_by_component():
    results = search_by_component("Urgency")
    assert len(results) > 0
    assert all("Urgency" in r.components for r in results)
```

---

### Phase 4: CI/CD Integration

**Goal**: Run tests automatically on every push or pull request.

#### Recommended pipeline

```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5  # or setup-node
        with:
          python-version: "3.12"
      - run: pip install pytest
      - run: pytest tests/ -v
```

#### Additional CI checks to consider

- **Markdown linting** (e.g., `markdownlint`) to catch formatting issues
- **Link checking** to verify external image URLs are still valid
- **Spell checking** on formula names and descriptions

---

## Priority Ranking

| Priority | Phase | Effort | Impact |
|---|---|---|---|
| 1 (Highest) | Phase 1: Content validation | Low | High — catches real bugs that exist today |
| 2 | Phase 4: CI/CD | Low | High — prevents regressions automatically |
| 3 | Phase 2: Prompt validation | Low | Medium — ensures prompts stay well-formed |
| 4 | Phase 3: CLI/Library | Medium | Medium — only if the project grows beyond docs |

---

## Quick Wins

If you want to start immediately with minimal effort:

1. **Fix the 3 numbering bugs** identified in this analysis (lines 67, 143-144, 226)
2. **Add a simple markdown linter** via a pre-commit hook or GitHub Action
3. **Extract data into JSON** — this is the single highest-leverage change, as it unlocks
   all of Phase 1 and Phase 3 testing

---

*Analysis generated on 2026-03-03*
