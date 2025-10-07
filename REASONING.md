# REASONING.md

## Whitespace/Spacing Bug Analysis (TipTap Editor)

### Top 10 Most Likely Causes (with Confidence Scores)

1. **CSS `white-space` property missing or removed** (95%)
   - Recent commits show `white-space: pre-wrap` was added, then removed from `.prose`, `.ProseMirror p`, and editor container. This property is essential for preserving spaces and newlines in HTML. Its absence causes collapsing/removal of spaces.
   - **Affected files/lines:**
     - `src/index.css` (see commit 265d2b7 and ec048ce)
     - `.prose`, `.ProseMirror p`, editor container classes

2. **Paragraph node missing `whitespace-pre-wrap` class** (90%)
   - TipTap's paragraph extension had `whitespace-pre-wrap` added, then removed. This class is critical for space preservation in paragraph nodes.
   - **Affected files/lines:**
     - `src/components/Editor/TipTapEditor.tsx` (see commit 265d2b7 and ec048ce)
     - Paragraph extension config

3. **Minification/CI/CD stripping whitespace** (80%)
   - Blog and CSSWG discussions confirm minifiers can collapse or remove spaces, especially in production builds. If local dev works but prod fails, this is a strong suspect.
   - **Affected files/lines:**
     - Build/minification config (not shown, but implied)

4. **ProseMirror/TipTap default behavior** (75%)
   - TipTap/ProseMirror defaults to collapsing whitespace unless explicitly overridden. Docs recommend using `white-space: pre-wrap` for editors.
   - **Affected files/lines:**
     - TipTapEditor/TipTapWrapper configs

5. **Global CSS reset or Tailwind preflight** (70%)
   - Tailwind's preflight or other resets may override whitespace settings, causing spaces to collapse.
   - **Affected files/lines:**
     - `src/index.css`, `tailwind.config.js`

6. **HTML parser behavior** (65%)
   - HTML itself collapses whitespace unless styled otherwise. If content is injected as HTML, spaces may be lost.
   - **Affected files/lines:**
     - `TipTapWrapper.tsx` (convertHtmlToBlocks)

7. **Contenteditable quirks** (60%)
   - Browsers sometimes handle spaces oddly in contenteditable fields, especially with custom editors.
   - **Affected files/lines:**
     - TipTapEditor/EditorContent

8. **JS string trimming or normalization** (55%)
   - Any `.trim()` or regex replacing whitespace in JS can remove spaces. Some lines in TipTapWrapper previously trimmed textContent.
   - **Affected files/lines:**
     - `TipTapWrapper.tsx` (see commit diffs)

9. **ProseMirror plugin/extension conflicts** (50%)
   - Custom extensions or plugins may override whitespace handling.
   - **Affected files/lines:**
     - TipTapEditor extensions array

10. **Browser-specific bugs** (40%)
   - Some browsers have quirks with whitespace in contenteditable, but less likely if bug is consistent across browsers.

### Reasoning and Confidence
- **Most confident** in CSS/TipTap config issues due to direct evidence in commit history and docs. Minification is also highly likely given the difference between dev and prod.
- **Implementation confidence:** High for restoring `white-space: pre-wrap` in all relevant places and ensuring paragraph nodes have the correct class. Medium for minification fixes (may require build config changes).

### Solution
- Restore `white-space: pre-wrap` to `.prose`, `.ProseMirror p`, and editor container.
- Ensure TipTap paragraph extension sets `whitespace-pre-wrap` class.
- Audit minification/build config to prevent whitespace stripping.
- Avoid trimming textContent in JS unless necessary.

### References
- [HTML Whitespace Blog](https://blog.dwac.dev/posts/html-whitespace/)
- [CSSWG Issue #10821](https://github.com/w3c/csswg-drafts/issues/10821)
- [TipTap Docs](https://tiptap.dev/docs/editor/getting-started/install/react)

### Affected Files/Lines
- `src/index.css` (CSS classes for prose/editor)
- `src/components/Editor/TipTapEditor.tsx` (paragraph extension config)
- `src/components/Editor/TipTapWrapper.tsx` (convertHtmlToBlocks)
- Build/minification config (not shown)

---

## Next: Repeat for cursor jump bug in REASONING_2.md
