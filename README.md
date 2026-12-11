# Mycel plugins

A plugin is an ordinary Typst package with a `[tool.mycel]` section in its `typst.toml`. It declares
the hosts its functions may fetch from (through [`@mycel/sdk`](https://github.com/getmycel/mycel-core/tree/main/sdk)) and the commands it adds to
the editor's `#` menu:

```toml
[tool.mycel]
permissions = { http = ["api.github.com"] }

[[tool.mycel.commands]]
name = "github"              # what the menu matches
label = "GitHub repo card"   # what it shows
description = "A live card for a GitHub repository"
call = "repo-card"           # the package function a command inserts
args = [{ name = "repo", type = "string", positional = true, placeholder = "typst/typst" }]
```

`args` entries take `name`, `type` (`string`, `number`, `bool` or `content`: how the value is
written), `positional` and `placeholder`. Hosts are bare names (`api.github.com`), approved by the
user when the plugin is installed. A plugin that fetches nothing leaves `permissions` out.

## Layout

Like Typst's own package folders: `plugins/<name>/<version>/typst.toml`, so `@mycel/callouts:0.1.0` lives in
`plugins/callouts/0.1.0/`. The manifest's `name` and `version` must match the folders (`cargo test`
checks it). To change a plugin, copy its newest folder to a new version and edit that; leave
released versions alone, because pages that import them keep using them.

## How Mycel loads them

Each app takes this repository pinned to a tag, and the newest version of each plugin is always
installed and offered in the `#` menu:

- **Web app** (`getmycel/mycel-web`, a Bun dependency,
  `"mycel-plugins": "github:getmycel/mycel-plugins#v0.1.0"`): its build packs every version into
  its plugin catalog (`apps/web/plugin-catalog.ts`: one `<name>-<version>.tar.gz` each, plus
  `plugins/index.json`, which lists only each plugin's newest version), and the engine fetches
  `@mycel/<name>:<version>` from there the first time a document imports it. Browsers and the
  offline cache keep a version's files, so a published version must never change.
- **Desktop app** (`getmycel/mycel`, a cargo git dependency of its native crate): this crate builds
  every version into the binary (`mycel_plugins::specs`, `mycel_plugins::files`).

A new plugin or version reaches the apps with a new tag here and the apps' pins moved to it.

Other plugins are ordinary packages from Typst Universe (`@preview/…`) or the user's library
(`@local/…`), installed under Library → Plugins.

## Plugins here

- [`callouts`](plugins/callouts): note, tip, important, warning and caution boxes. No network access.
- [`github-card`](plugins/github-card): live cards for a GitHub repository (`repo-card`: description and
  stars) and, since 0.2.0, an issue or pull request (`issue-card`: state, title and labels).

Licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
