# Artificer for Obsidian · Changelog

User-visible changes to the Artificer Obsidian theme, distributed via BRAT and
GitHub releases. The theme tracks the Artificer system version, so some version
numbers are skipped here: each entry covers everything since the one below it.

## 2.0.0

- **New look: thin lines, no boxes.** Callouts, quotes, embeds and properties are
  grouped by lines. Menus, notices and the command palette sit a step up. Fields and code
  sit a step down. The open file has a gold line under its name.
- **New light mode.** The page is champagne instead of yellow cream, text is dark
  indigo, and menus and dialogs are lighter than the page. Warnings are rose and
  notes are gold.
- **Brass lines and one gold.** Borders in dark mode are brass instead of grey, and
  buttons and checked boxes use the same gold in both modes. A color you saved in
  Style Settings still wins; reset it to see the new one.
- **New fonts.** Headings use Bricolage Grotesque. Menus, tabs and the sidebar use
  Recursive. Code, tables and tags stay in JetBrains Mono. To bring mono back, set
  "UI / interface font" in Style Settings and pick heading style A.
- **Kanban.** Cards are divided by lines instead of boxed, and use the menu font.
- **Style Settings.** "Callout radius" is gone. "Callout border tint" is now
  "Callout line tint".

## 0.29.1

- No visible change. The dark `--art-steel-fill` color is darker (`#4a6878`), for
  CSS snippets that use it.

## 0.28.0

Needs Obsidian 1.15 or later.

- **New body font.** Notes are set in Bricolage Grotesque instead of iA Writer
  Quattro. It has no italic, so italics are slanted by Obsidian. If you saved a
  "Body (document) font" in Style Settings, or a Text font under Appearance,
  reset it to see the new one.
- **Callouts are colored again.** Obsidian 1.15 changed how it reads callout
  colors. Callouts are now a raised card with a colored bar and icon, and the title
  uses the text color. Some colors changed: tips and successes are green, errors
  are a softer red in dark mode, and notes and questions are blue in light mode.
  "Callout border tint" now tints the frame around the card and starts at 0.
- **Phones and tablets.** Text follows your device's text-size setting. Text
  inputs and the rows in menus, the command palette, the quick switcher and the
  sidebar's view list are 44px tall. Sidebars are no longer dimmed, highlights no longer stick after
  a tap, and scrolling a note no longer jumps after you use a sidebar. The
  toolbars and sheets use the same solid panels as desktop. Background textures
  are off on mobile.
- Settings groups are a flat list on mobile, as on desktop.

## 0.27.0

- **Gold headings by default.** To go back, set Style Settings → Heading style to
  "A · Pure mono" and turn off "Gold whimsy H1".
- **The note title and H1s have a brushed-gold fill** if you use the Style Settings
  plugin. Turn it off with Typography → "Gold whimsy H1".
- **Dataview tables can use the body font**, for the whole vault in Style Settings
  → Typography, or for one note with the `art-dv-prose` or `art-dv-mono` CSS class.
- Prose highlighting (with the yaae plugin) defaults to the Artificer ★ colors.
  The earlier palettes are still in Style Settings.
- Headings are monospace in Live Preview and in the note title too.
- Mermaid diagrams use the theme's colors in dark mode instead of inverted ones.
- Settings rows are flat again on Obsidian 1.14, and footnotes start with one line
  instead of two.
- Light mode: tables, inputs, tabs, checkboxes and dialogs use the theme's colors
  instead of Obsidian's defaults.
- Resetting a color in Style Settings restores the current default, not an old one.

## 0.19.0

First public release of the Artificer Obsidian theme.

- Monospace-first, dark-by-default theme with a paper-cream light mode.
- About 40 Style Settings controls, and eight accent colors with separate dark and
  light defaults.
- Self-contained `theme.css` with the fonts inlined.
