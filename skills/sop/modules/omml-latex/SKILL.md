---
name: omml-latex
description: >-
  Universal Mathematical Formula & Equation Creation Suite: typeset rigorous LaTeX math equations for Markdown/PDF,
  and convert LaTeX or raw plain-text math into native, editable Microsoft Word OMML (Office Math Markup Language) equations.
  Includes Pandoc OMML generation, OOXML package validation, Cambria Math styling, occurrence manifests, and formula audits.
---

# 📐 OMML & LaTeX Mathematical Formula Creation Suite

The **OMML & LaTeX** module provides an end-to-end mathematical formula creation, typesetting, and document conversion pipeline for technical papers, scientific reports, whitepapers, grant applications, and Word (.docx) documents.

It bridges the gap between **standard LaTeX mathematical notation** and **native editable Word equations (OMML)**.

---

## 🧮 1. LaTeX Mathematical Typesetting Standards

When creating documents in Markdown, LaTeX, HTML, or PDF, use strict KaTeX / MathJax compatible syntax:

### Inline vs. Display Formulas
* **Inline Math**: Wrap expressions in single dollar signs $...$.
  * *Example*: The decay constant $\lambda = \frac{\ln(2)}{T_{1/2}}$ governs the rate.
* **Display / Block Math**: Wrap standalone equations in double dollar signs $$... or ``math code blocks.
  * *Example*:
    `latex
    
    \oint_{\partial \Sigma} \mathbf{E} \cdot d\mathbf{l} = -\frac{\partial}{\partial t} \iint_{\Sigma} \mathbf{B} \cdot d\mathbf{A}
    
    `

### Core LaTeX Notation Patterns
| Expression Type | LaTeX Syntax | Rendered / Description |
| :--- | :--- | :--- |
| **Fractions** | \frac{numerator}{denominator} | Standard multi-story division |
| **Summations** | \sum_{i=1}^{n} x_i | Discrete sum from $ to $ |
| **Integrals** | \int_{a}^{b} f(x) \, dx | Definite integral |
| **Matrices** | \begin{pmatrix} a & b \\ c & d \end{pmatrix} | Parenthesized matrix |
| **Square Roots** | \sqrt[n]{x} | $-th root of $ |
| **Greek Letters** | \alpha, \beta, \gamma, \Gamma, \Delta, \theta, \lambda, \sigma, \omega, \Omega | Greek symbols |
| **Brackets** | \left( \frac{a}{b} \right) | Auto-scaling parentheses |

---

## 📄 2. Word OMML (Office Math Markup Language) Conversion

Microsoft Word documents (.docx) store equations as native OpenXML nodes (<m:oMath> or <m:oMathPara>) using the **Cambria Math** font. Raw LaTeX strings or raster images inside .docx files look unprofessional and cannot be edited by reviewers.

The **OMML Engine** converts raw LaTeX equations into native editable Word equations while preserving surrounding styles, tracked changes, footnotes, and document relationships.

### Conversion Pipeline

`mermaid
flowchart TD
    INPUT["📄 Source DOCX\n(Contains raw LaTeX or text math: x_i, \gamma, \pm)"] --> INV["1. Inventory & Manifest\nscripts/inventory_docx_formulas.py\nGenerates formula-manifest.json"]
    INV --> LIB["2. Generate OMML Library\nscripts/generate_omml_library.py\nUses Pandoc to build trusted <m:oMath> nodes"]
    LIB --> PATCH["3. OOXML Patching\nApplies minimal tracked replacements\nInserts native Cambria Math <m:oMath>"]
    PATCH --> AUDIT["4. Quality Audit\nscripts/audit_docx_formulas.py\nVerifies zero residual raw syntax & valid OOXML"]
    AUDIT --> OUT["📦 Deliverables\n• Clean .docx (Native editable equations)\n• Redlined .docx (Preserved reviewer markup)"]
`

---

## 🛠️ Companion Scripts & CLI Tools

All scripts are located in scripts/:

### 1. scripts/inventory_docx_formulas.py
Scans a target Word document for candidate formulas (e.g. _, ^, \frac, Greek letters, +/-, inequalities, scientific notation) and produces an occurrence-level manifest:
`ash
python scripts/inventory_docx_formulas.py manuscript.docx formula-manifest.json
`

### 2. scripts/generate_omml_library.py
Takes the manifest and compiles standard LaTeX into verified native OMML XML equation blocks via Pandoc:
`ash
python scripts/generate_omml_library.py formula-manifest.json omml-library.docx
`

### 3. scripts/audit_docx_formulas.py
Audits the converted Word document to verify formula counts, confirm Cambria Math font usage, and prove zero residual raw LaTeX strings remain:
`ash
python scripts/audit_docx_formulas.py corrected.docx \
  --baseline source.docx \
  --expected-formulas 12 \
  --require-cambria-math
`

---

## 🛡️ Non-Negotiable Quality & Safety Rules

1. **Source Immutability**: Never overwrite the source .docx. Record its SHA-256 before processing and output new files (cleaned.docx / edlined.docx).
2. **Native Cambria Math**: Every converted formula run must use Cambria Math while retaining surrounding text color and emphasis.
3. **No Malformed Inferences**: If an author's raw formula syntax is ambiguous or broken, resolve it against authoritative notes before running OOXML replacement.
4. **Clean OOXML Validation**: Converted documents must pass strict OOXML validation and open natively in Word without repair warnings.
