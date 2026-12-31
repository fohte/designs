fohte.net builds on `ui/design-system` (@fohte/ui): its colors in both themes, sans stack and square corners are documented there. This system adds only what fohte.net defines itself: the code block ground, two mono stacks and the site's own parts. A canvas for fohte.net installs both systems.

fohte.net is a personal site and blog drawn as a terminal: mono chrome that speaks in shell commands and code comments, around plain sans text for what people read.

## Content

- Chrome is lower-case English: `projects`, `blog`, `all posts`, `back to blog`, `theme: dark`.
- A screen opens with the shell command that would show it: `$ whoami`, `$ ls ~/posts --tag=diy`, `$ cat ~/posts/<slug>.mdx`.
- Section labels are code comments: `// links`, `// related posts`.
- Glyphs carry navigation: `>` before the site name and outward links, `<` before a back link, `>>` on a project card, `##` before headings. All are `primary`.
- Articles, their titles and the privacy policy are Japanese. Dates are `YYYY-MM-DD`.

## Color

- Two themes. The page follows the OS preference until the reader presses `theme:` in the footer, which is then remembered.
- `primary` marks glyphs, links and the active tag, whose text is white. It is never a large fill.
- `color-code-bg` stays dark in the light theme, because the syntax colors (one-dark-pro) are fixed.
- Text under 4.5:1, kept as the app ships it: dark `muted-foreground` on `background` (4.10:1) and on `card`, and white on dark `primary` (3.76:1) in the active tag.

## Type

- `mono-ui` (JetBrains Mono) for chrome: prompts, labels, dates, tags, list-screen titles, code blocks.
- `mono-body` (IBM Plex Mono) for the privacy policy, the BMS tables and the copyright line.
- `sans` for article titles, article text and card text.

## Layout

- The header and footer are 60px bars with a border. Their content and the page are at most 1280px wide.
- Home, projects and the privacy policy are one centered 780px column. Lists and articles sit left of a 220px sidebar.
- Below 1024px the sidebar goes away: the tag list moves under the posts, and the table of contents becomes a closed box above the article.
- At 768px the side padding goes from 20 to 80px, the top and bottom padding from 40 to 60px, and article text from 14 to 16px.

## Shape and states

- Corners are square. The exceptions are inline code and `Kbd` (4px), an embedded deck (6px) and the round profile icon.
- Hover changes only a color: a card's border to `muted-foreground`, chrome text one step brighter, `primary` links to `foreground`. Links in an article underline instead.

## Using the parts

Load `components/bundle.css` on an artboard and put `fn-site` on its root. It carries the @fohte/ui values the parts read, dark by default; add `light` to the root for the light theme.

## Not synced

Source: fohte/fohte.net `master@7e06137`. The parts are static renditions written by hand from the source. Not drawn: tweet and YouTube embeds, whose look belongs to the embedded service.
