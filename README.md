# Expression Tree Studio

An interactive CS102 learning tool for understanding how expression trees encode arithmetic structure and how recursive traversal works.

**Version:** 3.7 (final) · **Format:** static HTML/CSS/JavaScript

**[Open the public interactive website](https://expression-tree-studio-visualizer.onrender.com/)**

No download, login, installation, or external dependency is required.

## Edit · Explore · Trace

1. **Edit:** change an arithmetic expression or its parentheses and watch the tree and evaluation update live.
2. **Explore:** select a number or operator to inspect its subtree, edit nodes, or move the 3D camera to inspect the structure.
3. **Trace:** follow preorder, inorder, and postorder traversal through synchronized Java reference code, the active tree node, a conceptual recursive call stack, and traversal output.

Try `8 - (3 - 1)` (6) and `(8 - 3) - 1` (4). The inorder tokens are identical, but the grouping and value differ.

The final interface uses contextual controls, collapsible tracing, and larger adaptive node labels. Tree rotation and structural ghost overlays were removed to simplify the learning experience. Camera orbit, node editing, undo/redo, and partial-input previews remain available.

## Run locally

Open `index.html` in a modern browser. All CSS and JavaScript are embedded.

## Deployment

Render Static Site: branch `main`, build command `echo ready`, publish directory `.`. Automatic deployment is configured; verify the deployed commit after updates.

## Verification

The final HTML passed 73 automated Chromium regression checks at 1440, 390, and 320 pixel viewport widths, including evaluation, editing, node selection, camera interaction, undo/redo, traversal outputs, and playback controls. These are automated checks, not a formal usability study or a cross-browser certification.

## Scope

This is an educational visualization, not a Java virtual machine. The call stack is a conceptual model of recursive traversal. Arithmetic inputs are restricted to the supported expression grammar.
