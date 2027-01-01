# SectionHeading

A small mono label that names a panel or a section inside a screen (`web/src/components/ui/section-heading.tsx`), in lower case and with no mark before it.

- The consumer supplies `level` (2 or 3) and the label.
- Both levels are 12px weight 500. Level 2 names the screen or panel in its header row, in `foreground`. Level 3 names a section in the body, in `muted-foreground-strong`, so it stays quieter than the bold titles under it.
- A section heading has no icon. Put a count after it in `muted-foreground`.
