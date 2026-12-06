# gio-paste.yazi

A [Yazi](https://github.com/sxyazi/yazi) plugin that pastes through **GIO** (`gio copy` / `gio move`) instead of writing through the gvfs FUSE mount.

It complements [gvfs.yazi](https://github.com/boydaihungst/gvfs.yazi): that plugin mounts and unmounts GVFS locations (MTP, SMB, SFTP, NFS, FTP, WebDAV, …), and this one makes transfers to and from those mounts actually work.

## Why

GVFS mounts are exposed as FUSE paths under `/run/user/<uid>/gvfs/`. Reading through them is fine, but **writing** is not:

- MTP: writes fail with `EIO` and may leave a 0-byte object behind (`cp`, `rsync`, `touch` — all unusable).
- SMB/SFTP/NFS: works, but goes through an extra FUSE layer.

`gio` talks to the GVFS daemon over D-Bus and bypasses FUSE entirely, so it uses the native backend for each protocol.

`gio copy` also refuses directories outright:

```console
$ gio copy some-dir /run/user/1000/gvfs/mtp:host=.../dest
gio: file:///…/some-dir: Can’t recursively copy directory
```

So the source tree is walked here and rebuilt with `gio mkdir -p` (batched) plus one `gio copy` per destination directory (batched). Merge then falls out naturally: existing directories are kept and files are overwritten.

## Requirements

- Yazi **26.9.1** (tested with this version; uses `ya.sync`, `cx.yanked`, async `Command`)
- Linux
- `glib2` / `gvfs` with the protocol packages you need (`gio` in `PATH`)
- `find` (findutils), `test` and `stat` (coreutils) — used to walk the FUSE view

## Installation

```console
$ ya pkg add Givemegitpls/gio-paste.yazi:gio-paste
```

The `:gio-paste` suffix is required: `ya pkg add` only accepts kebab-case package names, while this repository is named `gio-paste.yazi`.

Manual alternative:

```console
$ git clone https://github.com/Givemegitpls/gio-paste.yazi ~/.config/yazi/plugins/gio-paste.yazi
```

## Keybindings

Bind `p` / `P` in `~/.config/yazi/keymap.toml` — they replace Yazi's default `paste` so that GVFS destinations are handled by `gio`:

```toml
[mgr]
prepend_keymap = [
  { on = "p", run = "plugin gio-paste", desc = "Paste yanked files (gio for GVFS mounts)" },
  { on = "P", run = "plugin gio-paste -- --force", desc = "Paste yanked files, overwrite (gio for GVFS mounts)" },
]
```

Note the `--` separator: plugin flags must come as a separate positional argument string (`plugin <name> -- --force`), not as `plugin <name> --force`.

## Behaviour

Semantics mirror Yazi's own paste:

| Action | Name conflict | Directories |
| --- | --- | --- |
| `p` (no flag) | renamed to `_1`, `_2`, … (`dir_1`, `file_1.txt`), as Yazi does |
| `P` (`--force`) | overwritten (files) or merged (directories) |

- Applies when the current directory **or** at least one yanked file lives under `$XDG_RUNTIME_DIR/gvfs/`.
- Everything else — including an empty yank — falls back to Yazi's native `paste`, so local workflows are unaffected.
- Copy: the tree is planned first (`gio mkdir -p` for the directories that are missing), then files are copied per destination directory with `gio copy -p`.
- Cut: a same-mount move is done with `gio move` (a rename, instant); cross-storage moves are copy + recursive delete, because `gio remove` is not recursive. Directories on MTP always take the copy + delete route: the responder emulates a directory rename by re-creating the object, after which the children are still listed but every read fails with `Could not get file from device` (reproduced with DBI's MTP responder; the data itself stays intact on the card). Renaming a *file* on the same mount is still a plain `gio move`.
- After a successful run the new entries are pushed into Yazi's model as a `FilesOp::Upsert` patch. A plain `refresh` is not enough: Yazi re-reads a directory only when its own stat changes, and GVFS backends such as MTP keep the directory mtime and size frozen, so the refresh is skipped and the listing stays stale. For a cut, `unyank` is emitted as well.
- Mount URIs are resolved once per mount with `gio info` on the mount root, then the percent-encoded relative path is appended. The FUSE directory name (`mtp:host=…`, `smb-share:server=…,share=…`) is not a reversible URI encoding, so it cannot be parsed directly.
- Failures are reported as notifications with `gio`'s own stderr.

## Progress and cancellation

`gio copy -p` prints one line per finished file, so the plugin reports progress through notifications at roughly 25 %, 50 %, 75 % and 100 % of the files, plus a summary at the end.

Progress is per file: a single huge file produces no intermediate updates, because `gio` does not stream byte-level progress. After the first failed file inside one `gio copy` invocation the counter stalls: GLib emits the line-ending newline only while the invocation is still successful, so the remaining files merge into the last line.

To cancel, open the task manager (`w` by default), **select the `Run plugin 'gio-paste'` task** (`j`/`k`) and press `x`. The list may contain other long-running plugin tasks — for example `gvfs.yazi` keeps `Run plugin 'gvfs'` there — and `x` only cancels the task under the cursor.

Yazi drops the plugin's future and the running `gio` child is killed with it (`kill_on_drop`), so no orphan processes are left. The cancellation is abrupt: the file being written is discarded, nothing is rolled back, and for a cut the source of an unfinished item is not deleted. On MTP an interrupted transfer can leave the device responder stuck (`ls` on the mount hangs, `gio mount -u` reports "File system is busy"); replugging the device is the way out, so prefer letting large transfers finish.

The plugin has no timeout of its own: a `gio` that stops making progress keeps the task alive until something breaks the transfer. If a run shows no progress for a long time, **unmount the location** (in `gvfs.yazi` or your file manager). Unmounting closes the backend's sockets, the stalled `gio` then fails on its own, the plugin reports that error and the task ends — no need to cancel it. Killing `gio` first instead leaves the transfer half-open and can leave a single-session server (some MTP responders, `ftpd` on a Switch) refusing new connections until it is restarted. Note that `gio mount -u <uri>` from a shell may refuse with "File system is busy" while such a transfer is in flight; the unmount from the mount UI is the one that works.

## Limitations

- An error in the middle of a run leaves a partially copied tree (the rest of the items still run; the summary names the first failure).
- Symlinks are copied as links; a link to a directory is dereferenced and its contents are copied into a real directory, because the GVFS backends that matter (MTP) cannot store links. A link pointing at one of its own ancestors aborts that item with `symlink loop at …`.
- Special files (FIFOs, sockets, device nodes) are not supported by `gio` and will fail the run.
- Only copy/move. Remove/trash still goes through Yazi's own remover, which writes through FUSE and therefore fails on MTP.
- Only GVFS paths are special-cased; other Yazi VFS engines are left to Yazi.
- Renaming *inside* the current directory (cut + paste into the same folder) cannot be reported as a removal: Yazi's plugin `fs.op` has no delete operation, so the old name stays in the listing until the directory is re-read for another reason.
- On MTP a directory cut is a real re-upload, not a rename (see above), so it is as slow as a copy and needs the source to stay readable until the copy finishes.

## License

MIT
