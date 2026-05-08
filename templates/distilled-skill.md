---
name: distilled-skill-name
description: "[One-line description of what this skill does]"
version: 1.0.0
---

# [Skill Title]

> Based on [paper / codebase reference]
> *Last updated: YYYY-MM*

> Sister skills: [list any related skills that complement this one]

---

## Table of Contents

1. [Background](#1)
2. [Workflow Overview](#2)
3. [Architecture](#3)
4. [Directory Layout](#4)
5. [Phase 1: Stage Name](#5)
6. [Phase 2: Stage Name](#6)
   ...
N.   [Plotting Conventions](#N)
N+1. [Paper / Report Structure](#N+1)
N+2. [Common Pitfalls](#N+2)

---

## <a id="1"></a>1. Background

[Problem context: physics, math, business motivation. 1–2 paragraphs.]

---

## <a id="2"></a>2. Workflow Overview

```
Phase 0: [external dependencies / setup]
Phase 1: [data preparation]
Phase 2: [core computation]
Phase 3: [result extraction]
...
```

**Artifact flow**: [how outputs of each phase feed the next]

---

## <a id="3"></a>3. Architecture

| Layer | Language | Tooling | Purpose |
|-------|----------|---------|---------|
| [layer 1] | [lang] | [tool] | [purpose] |
| [layer 2] | [lang] | [tool] | [purpose] |

**Cross-language bridge**: [ONNX / protobuf / file handoff / shared memory]

**Naming conventions**:
```
[pattern 1]: [example]
[pattern 2]: [example]
```

---

## <a id="4"></a>4. Directory Layout

```
{project}/
├── config/
│   └── *.yaml
├── scripts/
│   └── *.py
├── src/
│   ├── CMakeLists.txt
│   └── *.cpp
├── build/
├── data/
├── models/
├── output/
└── plots/
```

---

## <a id="5"></a>5. Phase 1: [Stage Name]

⏱ Estimated time: [duration]

### Input

[Data formats, file paths]

### Execution

```bash
[command(s)]
```

### Output

[Artifact format]

### Example

```yaml
[config snippet]
```

---

## <a id="N"></a>N. Plotting Conventions

| Scenario | Tool | Key commands |
|----------|------|--------------|
| [scenario 1] | [tool] | [command] |
| [scenario 2] | [tool] | [command] |

---

## <a id="N+1"></a>N+1. Paper / Report Structure

### Required sections

1. Introduction
2. Data samples
3. Event / item selection
4. [Methodology]
5. Systematic uncertainties
6. Results
7. Conclusions

### Citation conventions

[BibTeX format, INSPIRE keys, internal note IDs, etc.]

---

## <a id="N+2"></a>N+2. Common Pitfalls

> **Severity tags**: 🤫 Silent | ⚠️ Wrong | 💥 Crash

- 🤫 [pitfall description] — [consequence] — [fix]
- ⚠️ [pitfall description] — [consequence] — [fix]

---

## References

- **Paper**: [citation]
- **Codebase**: [path / URL]
