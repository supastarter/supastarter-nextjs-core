# 0001: Use UI SDK as the shadcn component base

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

The web app's shadcn/ui components were copied from the Base UI registry (`base-luma`) and imported `@base-ui/react`. shadcn CLI 4.24 adds UI SDK (`@ui-sdk/react`) as a base, with the same `render` prop for custom elements.

## Decision

Regenerate the installed components with shadcn CLI 4.24.1 as style `ui-sdk-luma` (base `ui-sdk`), using `@ui-sdk/react` and `@ui-sdk/core` 0.1.0-beta.24. Keep the olive palette, Hugeicons, and the local Inter and DM Sans faces.

## Alternatives considered

Hand-porting each primitive from Base UI to UI SDK was rejected. The CLI already publishes a UI SDK copy of the same components, so the registry stays the source for future `shadcn add` calls.

## Consequences

`apps/web/src/app/globals.css` must keep `@layer ui-sdk;` as its first line. New components come from the `ui-sdk-luma` registry. Dialog, menu, select, tabs, tooltip, and toast are not in the app yet; add them with the CLI when needed.
