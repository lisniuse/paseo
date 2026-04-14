# Workspace Tab Rename

## Summary

This change adds a `Rename` action to agent tabs in the workspace tab menus.

The new action is available from:

- the desktop right-click context menu for workspace tabs
- the mobile tab switcher menu for agent tabs
- split-pane tab rows, using the same rename flow

## Behavior

When the user selects `Rename` on an agent tab:

1. the app opens a rename sheet
2. the current agent title is prefilled
3. the user can save a new title or cancel
4. the app sends the update through the existing `updateAgent` API

The rename flow keeps the server as the source of truth for agent titles.

## Implementation Notes

- `workspace-tab-menu.ts` adds the new `Rename` menu entry
- `workspace-screen.tsx` owns the rename state, modal UI, and mutation
- `workspace-desktop-tabs-row.tsx` and `split-container.tsx` pass the rename handler through desktop and split layouts
- the menu only shows the action when a valid rename handler is available, which avoids runtime crashes during stale hot reload states

## Verification

- right-clicking an agent tab shows `Rename`
- selecting `Rename` opens the rename sheet
- saving updates the agent title
- `npm run typecheck` passes
