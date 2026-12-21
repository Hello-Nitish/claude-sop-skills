# 🛡️ PowerPoint Render-Lint-Fix QA Checklist
*(Distilled from Peter Kalmstrom's `claude-powerpoint-skill` Defect Catalog)*

Run this defect audit on every `.pptx` deck before final delivery. Fix mechanical issues before handing off to the user.

## 1. Geometry & Overflow Defects
| Code | Severity | Check & Threshold | Fix |
| :--- | :---: | :--- | :--- |
| `slide_size` | warn | Standardize on 16:9 (`13.333 in × 7.5 in` or `1440 × 810 pt`). | Set `prs.slide_width` & `prs.slide_height` at init. |
| `offslide_shape` | warn | No shape extends past slide edges (> 2 pt tolerance). | Clamp coordinates within margins (`>= 0.4 in`). |
| `shape_overlap` | error | Two text/picture/chart shapes overlap (`>= 4 pt²` warn, `>= 200 pt²` error). *(Card containers with text inside are valid.)* | Reposition shapes or split across slides. |
| `text_overflow` | error | Text requires more height than its bounding box. | Shorten copy, widen box, or split slide. |
| `word_breaks` | warn | Single word wider than its text box (causes mid-word wrap). | Widen box or reduce font size cleanly. |
| `unused_placeholder` | error | Empty title/body placeholder left beside custom shapes. | Delete unused placeholder shapes from XML. |

## 2. Typography & Visual Hierarchy Defects
| Code | Severity | Check & Threshold | Fix |
| :--- | :---: | :--- | :--- |
| `missing_title` / `empty_title` | warn | Every slide must have a non-empty title (screen readers & outline view require it). | Add clear title; move off-canvas only if hidden cover. |
| `title_is_label` | info | Avoid 1–2 word topic labels (*"Overview"*, *"Agenda"*). | Rewrite as an insight/takeaway headline with a verb or metric. |
| `headline_too_long` | warn | Title > 55 characters or wraps > 2 lines. | Trim headline to 1–2 crisp lines. |
| `body_below_floor` | warn | Body text (4+ words) below minimum readable floor (`12 pt` on 960pt / `18 pt` on Full HD). | Raise body font size above floor. |
| `too_many_bullets` | warn | More than 6–7 paragraphs in one text shape. | Split into two columns, cards, or two slides. |
| `weak_focal_hierarchy` | info | Largest and second-largest text sizes within `1.08–1.6×`. | Increase contrast between headline (28–40pt) and body (14–18pt). |

## 3. Accessibility, Color & Media Defects
| Code | Severity | Check & Threshold | Fix |
| :--- | :---: | :--- | :--- |
| `a11y_low_text_contrast` | error | Text contrast `< 4.5:1` (`< 3:1` for large text ≥ 18pt or 14pt bold). | Darken/lighten text or add subtle backdrop card. |
| `a11y_missing_alt_text` | warn | Pictures, charts, or tables missing alt text or using default `"Picture 3"`. | Set descriptive `alt_text` or mark decorative. |
| `picture_stretched` | error | Rendered aspect ratio differs from source image (`> 3%` warn, `> 15%` error). | Lock aspect ratio or crop cleanly (`cover_crop`). |
| `palette_too_many_colours` | warn | More than 5 distinct solid fill colors on one slide. | Restrict to theme primary, secondary, accent, and neutrals. |
| `lorem_ipsum` / `truncated_text` | error | Placeholder text or trailing `...` truncation left in final deck. | Replace with real researched content. |

## 4. Charts & Numerical Integrity Defects
| Code | Severity | Check & Threshold | Fix |
| :--- | :---: | :--- | :--- |
| `figure_mismatch` | warn | Totals/percentages in slide text contradict chart series or table sums. | Cross-verify math across text, tables, and charts. |
| `figure_without_source` | info | Material numbers/metrics lack a named source in speaker notes. | Add `Sources: ...` in slide speaker notes. |
| `chart_default_palette` | warn | 2+ series use default Office blue/orange palette. | Apply theme accent colors to chart series. |
| `chart_legend_steals_plot` | warn | Legend placed at top/bottom shrinking plot height. | Move legend to right or label series directly. |
| `chart_accounting_zero_dash` | warn | Accounting format renders zero as `$-`. | Use clean standard number format (`$#,##0`). |

## 5. Render-Inspect-Fix Loop
1. **Build**: Generate `.pptx` with `python-pptx` / `PptxGenJS`.
2. **Render**: Generate slide thumbnails via `scripts/thumbnail.py` (or Windows PowerPoint COM / LibreOffice).
3. **Inspect & Fix**: Visually inspect thumbnails against the checklist above, repair any overlap/overflow/contrast defects, and re-verify before delivery.
