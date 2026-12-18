# adbl's fork of herdr-cria

A fork of [gsydler/herdr-cria](https://github.com/gsydler/herdr-cria), used for its
`cria-file-preview` mod. `main` here is upstream plus everything I use, whether or not
it is meant for upstream. The other mods are kept as upstream has them, unused.

## Branches

- `main`: what Herdr loads. Upstream's `main` plus my changes, kept in sync by merging
  `upstream/main` into it.
- Changes for upstream: a branch cut from `upstream/main` (never from this `main`, which
  holds fork-only commits), opened as a PR to gsydler/herdr-cria and also merged into
  `main` to use it at once.
- Fork-only changes: committed to `main` directly (or merged from a branch cut from it).

## Syncing with upstream

```sh
git fetch upstream
git merge upstream/main   # on main
```

## Installed in Herdr

`~/.config/herdr-app/mods/cria-file-preview` is a symlink to
`file-preview/mods/cria-file-preview` in this checkout (or a worktree). After switching it:

```sh
herdr-mod-dev cria-file-preview <checkout>/file-preview/mods/cria-file-preview
herdr-app check ~/.config/herdr-app/mods/cria-file-preview
```

## Fork-only additions

- `file-preview/mods/cria-file-preview/image-view`: opens an image in the preview, split
  beside the calling Herdr terminal or in a tab (`--tab`); `--rule` prints the hint a
  Claude Code SessionStart hook gives agents. Linked as `~/.config/herdr-app/bin/image-view`;
  after changing the link, rerun `nono-update-herdr-bin`.
