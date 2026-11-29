---
name: "tailwind-shadcn"
description: "Use when building React UI with Tailwind CSS and shadcn/ui: setup, theming with CSS variables and dark mode, composing accessible components, forms, tables, dialogs and variants with cva."
---

# Tailwind CSS + shadcn/ui

Adapted from Awesome Grok Skills (MIT), updated for current tooling. Check the installed Tailwind major version: v4 configures with CSS (`@import "tailwindcss"`, `@theme`), v3 uses `tailwind.config.js`. Follow whichever the project uses.

## Setup
- `npx shadcn@latest init`, then add components as needed: `npx shadcn@latest add button card input form dialog table`.
- shadcn components are copied into `components/ui/` — they're your code. Customize there, but keep upstream structure so re-adding/diffing stays easy.
- `cn()` in `lib/utils.ts` (`clsx` + `tailwind-merge`) for conditional, conflict-free class names.

## Theming
- Use semantic CSS variables (`--background`, `--foreground`, `--primary`, `--muted`, `--border`, `--ring`, `--radius`, …) and reference them via utilities (`bg-background`, `text-muted-foreground`). Don't hardcode hex values in components.
- Dark mode via a `.dark` class on `<html>` (e.g. `next-themes` with `attribute="class"`), defining the variable set for both themes.
- Check text/background contrast meets WCAG AA (4.5:1 body text) in both themes.

## Components
- Variants with `class-variance-authority` (`cva`): define `variant` and `size` and expose them as props; accept `className` and merge with `cn`.
- Use `asChild` (Radix Slot) to render a `Button` as a `Link` instead of nesting interactive elements.
- Keep Radix primitives for dialogs, popovers, menus, tabs — they handle focus trapping, keyboard nav and ARIA.

## Forms
shadcn `Form` + React Hook Form + Zod: `FormField` / `FormItem` / `FormLabel` / `FormControl` / `FormMessage`. Every input has a label; errors are announced; disable submit while pending.

## Tables
shadcn `Table` for static data; for sorting/filtering/pagination use TanStack Table (shadcn "data table" recipe). Virtualize very long lists.

## Layout & responsive
Mobile-first utilities (`sm:`, `md:`, `lg:`), flex/grid with `gap-*`, container queries where components need to adapt to their container. Avoid arbitrary values (`w-[317px]`) unless genuinely one-off.

## Loading & feedback
`Skeleton` for loading layouts, `Sonner` toasts for transient feedback, spinner icons in buttons during submission.

## Best practices
- Extract repeated class strings into components, not `@apply` soup.
- Keep class order consistent (`prettier-plugin-tailwindcss`).
- Respect `prefers-reduced-motion` for animations.
- Icons: `lucide-react`, sized with `size-4` etc., with `aria-hidden` when decorative and a label when meaningful.