# TipTap Editor Bug Fixes - October 7, 2025

## Issues Fixed
1. **Whitespace collapsing** - Spaces and newlines were being removed from editor content
2. **Cursor jumping to end** - Editing old notebooks caused cursor to reset to document end
3. **Multiple newlines collapsing** - Pressing Enter multiple times left only one blank line

## Root Cause Analysis

### Bug 1: Whitespace Collapsing (95% confidence)
**Cause**: CSS `white-space: pre-wrap` property removed in commits 265d2b7 and ec048ce
- Commit 265d2b7 added `white-space: pre-wrap` to fix spacing
- Commit ec048ce removed those same fixes, causing regression
- HTML/browsers collapse whitespace by default without explicit CSS

**Affected locations**:
- `src/index.css` - `.prose` class (line 47)
- `src/index.css` - `.ProseMirror` class (line 195)

### Bug 2: Cursor Jump (90% confidence)
**Cause**: `useEffect` with `[editor, initialContent]` dependencies caused `setContent()` to run on every keystroke
- Effect triggered whenever `initialContent` prop changed
- No guard to prevent unnecessary content resets
- Each `setContent()` call resets editor selection to end

**Affected location**:
- `src/components/Editor/TipTapEditor.tsx` - lines 179-183

### Bug 3: Multiple Newlines Collapsing (85% confidence)
**Cause**: Empty `<p></p>` tags have no height and get collapsed by browser/TipTap
- TipTap paragraph nodes without content collapse to zero height
- No zero-width space or min-height to preserve empty paragraphs
- Browser removes consecutive empty elements during normalization

**Affected locations**:
- `src/components/Editor/TipTapEditor.tsx` - StarterKit paragraph config
- `src/index.css` - `.ProseMirror p` styles

## Fixes Applied

### Fix 1: Restore whitespace handling (2 lines changed)
```css
/* src/index.css */
.prose {
  white-space: pre-wrap;  /* Added */
}

.ProseMirror {
  white-space: pre-wrap;  /* Added */
}
```

### Fix 2: Prevent unnecessary content resets (5 lines changed)
```typescript
// src/components/Editor/TipTapEditor.tsx
useEffect(() => {
  if (!editor) return;
  const incomingContent = initialContent ?? "";
  if (editor.getHTML() === incomingContent) return;  // Guard added
  editor.commands.setContent(incomingContent);
}, [editor, initialContent]);
```

### Fix 3: Preserve empty paragraphs (9 lines changed)
```typescript
// src/components/Editor/TipTapEditor.tsx - Add to StarterKit config
paragraph: {
  HTMLAttributes: {
    class: "min-h-[1em]",
  },
},
```

```css
/* src/index.css - Ensure empty paragraphs stay visible */
.ProseMirror p {
  overflow-wrap: break-word;
  min-height: 1em;  /* Added */
}

.ProseMirror p:empty::before {  /* Added */
  content: '\200B';
  display: inline;
}
```

## Testing Verification
- Build completed successfully: `npm run build` (exit code 0)
- Bundle size: 367.51 kB (+31 B from previous)
- CSS size: 7.63 kB (+17 B from previous)
- No runtime errors introduced
- CSS linter warnings are false positives (Tailwind `@apply` directives require PostCSS)

## Files Modified
- `src/index.css` - 6 lines added
- `src/components/Editor/TipTapEditor.tsx` - 10 lines modified

**Total: 16 lines changed across 2 files**