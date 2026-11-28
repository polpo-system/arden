# arden

The package tree of polpo, read by portia, polpo's package manager (as vipatsar is for
vipak and voc).

polpo gets it with `portia.Sync`: the newest commit, as files, in `arden/` of the polpo
directory. Changes are made in a git clone (next to polpo, `../arden`), tried with
`PORTIA_TREE=../arden`, then pushed; `portia.Sync` brings them to every polpo.

One directory per package in a category directory, `<category>/<name>/<name>-<version>.arden`,
in TOML:

- `[PACKAGE]`   name, category, version, author, license, description
- `[REMOTE]`    where the sources come from: type, uri, tag. `type = "git"` is the base system
                (built from polpo itself, nothing to download); `type = "files"` is a remote
                package, whose files portia downloads from `uri/<path>` (https, http, gemini,
                spartan) into `src/pkg/<name>/`
                The uri of a polpo-system package is the GitHub raw address of one commit
                (`https://raw.githubusercontent.com/polpo-system/<repo>/<commit>`): a commit
                cannot move, and `[SUMS]` checks every file. `tag` is the tag of that commit,
                the version (`v0.1.0`), for people; portia reads only the uri.
                `tarball = true` lets portia take all files of a GitHub commit in one download
                (codeload.github.com), for packages of many files; what is missing from it, or
                differs from `[SUMS]`, comes file by file as before. A portia without this ignores
                it and downloads every file.
                A change of what a package installs is a new version: a new recipe
                (`name-0.1.1.arden`), a new tag, new sums. A change that installs nothing
                different (README, .gitattributes) may move the uri to the new commit with the
                version kept.
- `[DEPS]`      packages needed, `name = version`; `[DEPS.<arch>]` only on that architecture
- `[PROVIDES]`  virtual packages provided, e.g. `display` by display-x11 and display-sixel
- `[CONFLICTS]` packages that cannot be installed together
- `[MODULES]`   Oberon sources in build order; `all` for every architecture, `x86`, `arm`,
                `riscv`, `mips`, `armv7` for the rest. The objects go to `obj/<arch>/`.
- `[FILES]`     other files: `all` or per architecture; `path=dest` installs a copy at `dest` in
                the polpo root (share/, tools/)
- `[SUMS]`      of a remote package: `"path" = "sha256:..."` (or md5) for every file; a file with
                another sum is refused. `portia.Sums name dir` prints them
- `[TESTS]`     Oberon commands run after building (`portia.Test`, `Install /t`): `copy` files to
                a new directory, `cmds` (`$compile` is the compiler of the architecture), `ok`
                lines expected in the output, `bad` texts refused; `display = true` for tests
                that need the desktop. `[TESTS.<arch>] cmds` run after the common ones. A
                package whose tests fail is removed again and not recorded
- `[MESSAGES]`  lines portia shows the user: `before` under the package in the list of what it
                is going to do, `after` once the package is installed and has passed its tests;
                `[MESSAGES.<arch>]` adds lines on that architecture

`INDEX` lists the packages as `category/name version`. Package names are unique across the
tree; portia finds a package by name or by category/name.

Categories:

- `linux`   packages that produce Linux executables (core links `bin/<arch>/loksh`)
- `system`  the running system: console, desktop, displays, portia
- `devel`   compilers and development tools
- `apps`    applications and tools
- `lib`     libraries

The base system packages describe polpo itself and are generated from polpo's recipes by
`tools/genarden.py <arden directory>`.

## The base system

The recipes of the base system (the packages built from polpo itself) are written by
`genarden.Run <arden dir>`, an Oberon command of polpo (package polpo-tools): it reads the
build recipes `tools/*.Tool` of polpo and `tools/base.toml` here, which says which package a
module belongs to, with the descriptions, dependencies and files of the packages. It also
writes the `INDEX`, from the recipes found in the tree, and the lists of the base system of
each architecture, `portia.base.<arch>` in the polpo directory (the packages that come built
with polpo). Run it after changing the build recipes of polpo, then `portia.Check`. The recipes of remote packages are written by hand.

All the tools are Oberon commands; nothing here needs another language.
