# REASONING_2.md

## Cursor Jump Bug Analysis (TipTap Editor)

### Top 10 Most Likely Causes (with Confidence Scores)

1. **TipTap/ProseMirror selection handling bug** (90%)
   - If the editor's state update or content change resets the selection to the end, this is a classic symptom. Often happens if `setContent` or similar is called after every keystroke.
   - **Affected files/lines:**
     - `src/components/Editor/TipTapEditor.tsx` (useEffect for initialContent)
     - `src/components/Editor/TipTapWrapper.tsx` (handleContentChange)

2. **Improper useEffect dependencies** (85%)
   - If `useEffect` for setting content runs too often (e.g., on every content change, not just initial load), it will reset the cursor.
   - **Affected files/lines:**
     - `TipTapEditor.tsx` (useEffect on `[editor, initialContent]`)

3. **Re-rendering EditorContent on every change** (80%)
   - If the editor component is re-mounted or re-rendered on every keystroke, the cursor will jump to the end.
   - **Affected files/lines:**
     - `TipTapWrapper.tsx` (passing new props to TipTapEditor)

4. **State update loop between wrapper/editor** (75%)
   - If the wrapper and editor are passing content back and forth, each update may reset the selection.
   - **Affected files/lines:**
     - `TipTapWrapper.tsx` and `TipTapEditor.tsx` (onContentChange, setContent)

5. **TipTap extension/plugin bug** (70%)
   - Some extensions may override selection or focus behavior.
   - **Affected files/lines:**
     - TipTapEditor extensions array

6. **React key prop changing** (65%)
   - If the editor or its parent is given a changing `key` prop, React will remount the component, resetting selection.
   - **Affected files/lines:**
     - TipTapEditor/TipTapWrapper usage

7. **Content normalization or trimming** (60%)
   - If content is normalized or trimmed before being set, the selection may be lost.
   - **Affected files/lines:**
     - TipTapWrapper.tsx (convertHtmlToBlocks)

8. **ProseMirror transaction mishandling** (55%)
   - If transactions are not handled correctly, selection may be lost.
   - **Affected files/lines:**
     - TipTapEditor custom handlers

9. **Browser-specific contenteditable bug** (50%)
   - Some browsers mishandle selection in contenteditable, but less likely if bug is consistent.

10. **External state management (Redux, etc.)** (40%)
   - If external state is driving the editor content, it may cause resets.
   - **Affected files/lines:**
     - App-level state management (not shown)

### Reasoning and Confidence
- **Most confident** in TipTap/ProseMirror selection handling and useEffect dependency issues, as these are common causes and match the described symptoms.
- **Implementation confidence:** High for fixing useEffect to only set content on initial load, not every change. Medium for fixing state update loops between wrapper/editor.

### Solution
- Ensure `editor.commands.setContent(initialContent)` only runs on initial load, not every content change.
- Avoid passing new content to TipTapEditor on every keystroke; only update when necessary.
- Audit state management between wrapper/editor to prevent loops.

### References
- [TipTap Docs](https://tiptap.dev/docs/editor/getting-started/install/react)
- [ProseMirror Selection Docs](https://prosemirror.net/docs/ref/#state.Selection)

### Affected Files/Lines
- `src/components/Editor/TipTapEditor.tsx` (useEffect for initialContent)
- `src/components/Editor/TipTapWrapper.tsx` (handleContentChange)

---

## End of analysis. See REASONING.md for whitespace bug details.
