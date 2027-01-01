#  AGENTS.md

Notes for coding agents and contributors. The [README](README.md)
says what the plugin does and how to use it. Read it, then
`comment-blocks.js` and `comment-blocks.test.js`, before you change
anything.

##  Commands

```bash
npm ci
```

```bash
npm test
```

CI runs the tests on Node 22, 24 and 26, then again against
markdown-it 14.5.0, the oldest release the peer range allows. To run
that check locally:

```bash
npm install --no-save markdown-it@14.5.0 && npm test
```

Run `npm ci` afterward to put the pinned version back.

##  Settled design

These choices are deliberate. Bring evidence before you change one.

**Markdown-first.** A file that uses these blocks must still read as
plain Markdown on GitHub, where comments are hidden. Don't add syntax
that shows up there.

**The grammar comes from WordPress block comments.**
`<!-- ns:name {json} -->` opens a block, `<!-- /ns:name -->` closes
it, and `<!-- ns:name {json} /-->` is a block with no content. Each
comment sits on its own line. Only the plugin's namespace is read;
every other comment passes through untouched.

**Options are strict JSON**, read by `JSON.parse`. The grammar only
accepts `{...}`. There is no JSON5 and no parser dependency. Options
may span lines to stay under 80 columns.

**Mistakes fail loudly.** An unknown component, bad JSON, a closer
that doesn't match, a block left open, or open and close at different
nesting levels each throws `CommentBlockError` with `file:line`. A
silent fallback would ship a table where a chart was meant to be, so
don't add a lenient mode or a warning that lets the build go on.

**A component is a plain function**, `(block) => html`, with no
template engine. The README's "The block" section is the contract for
what a component receives.

**It runs as the last core rule**, pushed when `md.use` is called.
Each block collapses into one `comment_block` token, and the inner
tokens move to `meta.children`. markdown-it's own core rules must
reach those tokens first. When the rule ran right after `inline`,
`text_join` missed them, and an escape inside a block rendered as
`<>`. A plugin used after this one that walks `state.tokens` must
also look in `meta.children`. The README's "With other plugins"
section is the public side of this.

##  Dependencies

The plugin has no runtime dependencies, and that is a feature.
markdown-it is a peer. Adding a dependency needs a strong reason;
name what it pulls in, transitive packages included.

The peer floors, 14.5.0 and 15.3.0, are the first releases in each
line with every published security fix. A fix listed under Security
in markdown-it's changelog counts, even before an advisory exists,
so read the changelog, not just `npm audit`. A change to the peer range
also changes the floor step in `.github/workflows/ci.yml` and the
Install section of the README.

##  Code style

- Hard 80-column limit, in code, comments and Markdown.
- Generous vertical whitespace. Negative space beats line economy.
- One condition per line.
- Guard clauses that return early, not `else` or `else if` chains.
- Constants at the top of the file.
- Define a function before the code that calls it, so the file reads
  in call order.
- Write functions out rather than compressing them to one-liners.
- Section headers are `// ---- Name ---` rules that end at column 74.
- Filenames use dots or hyphens, never underscores.

Comments explain why, in full sentences.

##  Tests

Every behavior has a test in `comment-blocks.test.js`. A test's name
is a sentence that states the behavior. Mistakes go under the
Mistakes header and use `assertFails`.

##  Writing

The README, comments and commit bodies use AP style at a ninth-grade
reading level. A change in behavior also updates the README.

##  Commits

- Conventional commits. The body says why, not what.
- One file per commit. Files that only work together go in one
  commit.
- No commit may leave the tree broken. `npm test` passes at every
  commit.
- Name the paths: `git commit -- <paths>`, so nothing staged earlier
  rides along.
- Commit each change when it's made. Don't amend or stack revisions
  onto an earlier commit.

##  Releases

The version bump is the release. On every push to `main`,
`.github/workflows/publish.yml` reads `version` from `package.json`.
If that version isn't on npm yet, the workflow runs the tests,
publishes the commit to npm with provenance, then creates the
`vX.Y.Z` tag and the GitHub release.

To release, push one commit to `main` that bumps `version` in
`package.json` and `package-lock.json`, with the subject
`chore(release): X.Y.Z`. Then check that the publish run passed,
that npm shows the new version and that the release exists.

Never run `npm publish`, push a tag or create a release by hand. The
maintenance runs can't do the last two in any case; their GitHub
access refuses tag pushes and release writes. A publish can't be
taken back, so outside a maintenance run, ask before you change
`version`.

GitHub writes the release notes from the titles of the pull requests
merged since the last release. A run can't edit them afterward, so a
PR title must say what changed for users.

If the publish run fails, fix the cause and push. Each step is
skipped when its own work is already done, so the next push to
`main` finishes the release.

npm trusts `publish.yml` by name through trusted publishing, so no
npm token is stored anywhere. Renaming the file breaks publishing
until the trusted publisher on npmjs.com is renamed to match. Don't
add a token back.

`files` in `package.json` ships only `comment-blocks.js`; npm adds
the README, LICENSE and `package.json`. Check `npm publish --dry-run`
after you touch `package.json`.

`.npmrc` sets `ignore-scripts=true`, so no dependency's install
scripts run, and `save-exact=true`, so new dependencies are pinned.
Keep both.

##  License

AGPL-3.0-or-later. A new dependency must have a license compatible
with it.
