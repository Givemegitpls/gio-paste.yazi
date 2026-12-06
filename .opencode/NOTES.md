# gio-paste.yazi

- `gio mkdir -p <dir>` is NOT idempotent: glib 2.90 returns "File exists" (rc=1) when
  the final component already exists. `-p` only creates missing parents.
- `gio copy` flags (glib 2.90.1): `-p` = `--progress`, `--preserve` (long form only in
  practice, the GOptionEntry table also maps `p` to preserve), `-P` = `--no-dereference`,
  `-b` backup, `-i` interactive. Overwrite is the DEFAULT (`G_FILE_COPY_OVERWRITE` is set
  unless `-i`), so no `-f` exists and none is needed.
- `gio copy -p` prints one progress line per file, but the closing `"\n"` is emitted only
  while the invocation's retval is 0 (`if (progress && retval == 0) g_print("\n")`), so
  after the first failed file its progress text merges into the next line.
- A `file://` URI must be percent-encoded: `uri .. "/" .. raw_name` truncates at `#`
  (`gio move` created `ha` from `ha#sh.txt`) and errors on `%`.
- Walking a tree built as `find -P` + `is_dir(symlink)` has no visited set, so a symlink
  loop (`ln -s . loop`) recurses forever.
- `find -P <arg>` on a *symlinked* directory lists nothing (mindepth 1). Appending a
  trailing slash (`<arg>/`) makes find dereference it; `%f` of the entries is unchanged.
- Loop guard needs an ancestor stack (`seen[id] = nil` on exit), not a global visited set:
  two links to the same sibling directory are legitimate and must both be copied.
- `test -e` follows links: a dangling symlink reads as "absent", `test -L` is the probe
  for its existence.
- Pure-Lua check for this repo: `luac -p main.lua`.
- DBI (Switch homebrew MTP responder, mount `mtp:host=-_DBI_...`): renaming a
  *directory* with `gio move` succeeds (rc=0, listing shows the new name and correct
  sizes) but every child then fails to read: "libmtp error: Could not get file from
  device" / FUSE `Input/output error`. File renames are unaffected, and freshly
  uploaded files read back fine. Hence `is_mtp()` skips the rename shortcut for
  directories. Reproduce: `gio move <dir> <dir>_x` then `cat <dir>_x/<file>`.
- DBI's `N: SD Card install` / `N: NAND install` accept only .nsp/.nsz/.xci/...: an
  object is created for an .nsp and stays 0 bytes / unreadable (the responder consumes
  the stream), while other extensions fail with "Could not send object info". That is
  normal device behaviour, not a plugin bug — plain `gio copy` does the same.
- DBI logs live on the card at `1: SD Card/switch/DBI/logs` (and `DBILogs` at the mount
  root) but only cover update checks, not installs.
- Verifying device-side results: `gio list -a standard::size <dir>`, `gio cat <file>`,
  `sha256sum` through the FUSE path for read-back comparison.
- Switch ftpd (`ftp://192.168.1.123:5000`, root = SD card) serves **one session**: a
  leftover/abandoned client makes the next transfer fail with the server's own text
  `The FTP server is busy. Try again later`, and `gio` also reports
  `Unexpected end of stream`. Killing a hung `gio` drops the gvfs mount entirely, and
  remounting needs credentials (not anonymous) — a TTY-less `gio mount ftp://…` just
  prompts. So: never `| head` gio output (SIGPIPE leaves requests pending), never kill a
  transfer mid-flight, remount from a desktop/yazi before more tests.
- Anonymous mount works non-interactively: `gio mount ftp://anonymous@192.168.1.123:5000`
  and the mount dir becomes `ftp:host=…,port=5000,user=anonymous`; the URIs then must
  carry `anonymous@` (bare `ftp://host:port` is "not mounted").
- Recovery: unmounting the location while `gio` hangs closes the backend's sockets, the
  stalled `gio` then dies by itself and the server is released (user-verified with the
  `gvfs.yazi` unmount). NOT reachable from a shell: `gio mount -u <uri>` answers
  `File system is busy` during such a transfer, both before and after killing `gio`
  (measured twice), and killing `gvfsd-ftp` instead leaves ftpd dead (TCP accepts, no
  `220`) until it is restarted on the console.
- The stall is not about chunking: variant A (3 files in one `gio copy`) hung on round 2,
  and variant B (one file per call) uploaded 9 files fine and then hung on a 6-byte file.
  Signature in the ftpd log: `STOR` → `150` → `Принято соединение` → `Прекращение
  прослушивания` and then no `Закрытие соединения` / no `226` / no byte count.
- Recovering with `pkill -x gvfsd-ftp` leaves no mount (needs remount) and does **not**
  revive the server when it is already wedged.
- `gio` CLI invocations are cheap but each opens a control session; `gvfsd-ftp` can end up
  with several ESTAB connections to :5000, which is what triggers "server busy" on this
  single-session daemon.
- Plain FTP uploads do take `--preserve` (no retry observed), symlinks fall back to a
  regular file copy (server has no links), and a directory copy with `#`/`%`/spaces in the
  names round-trips byte-exactly.
- Device-free end-to-end harness: point `XDG_RUNTIME_DIR` at a fake tree
  `<root>/run/gvfs/smb-share:server=nas,share=media` so `is_gvfs()` matches, stub
  `ya`/`fs`/`cx`/`Url`/`Path` and `Command` (io.popen wrapper), then `dofile("main.lua")`
  and run `M:entry{args={force=...}}`. `gio` then operates on plain local paths, which
  exercises all plugin logic except backend-specific failures. Local-to-local pastes fall
  back to yazi's own `paste`, so at least one side must sit under the fake gvfs root.
- Test leftovers on the Switch are cleaned up (MTP `1: SD Card/gio-paste-test` and the
  FTP copy of it): nothing of mine is left on the card.
