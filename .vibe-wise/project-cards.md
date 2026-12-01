# Adding a project card

All cards come from the `projects` array in `src/components/Work.tsx`. The
carousel, numbering and dots are generated from it, so adding one entry is the
whole change.

Fields: `title`, `category`, `tools` (joined with ` · `), `image` (path under
`public/images/`), `link`, `badge` (`"Live"` or `"Private"`), and optional
`images` for a multi-image card.

`public/images/*` is cached for a year (`vercel.json`), so replace a picture
under a new filename.
