# kickstart.nvim (personal web-dev fork)

> This is a personal fork of [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim)
> tracking upstream's `vim.pack` single-file architecture. All personal customisations live in
> `lua/custom/` (the upstream-promised conflict-free zone); the section below documents them.
> Upstream content is preserved verbatim from the `## Introduction` heading onward, so future
> merges only touch the body of this file.

## Personal customisations (fork-specific)

Everything below this header is fork-specific; everything above (`## Introduction` onward) is upstream
content kept verbatim for clean merges.

### Plugin management

Plugins are managed via Neovim's built-in **`vim.pack`** (requires Neovim 0.12+), not `lazy.nvim`.
Plugin specs live inline in `init.lua` (base) and in `lua/kickstart/plugins/*.lua` (upstream examples).
The lock file `nvim-pack-lock.json` is **tracked** in this fork (upstream ignores it for maintenance
convenience; a fork benefits from committing it for reproducible installs — see `.gitignore`).

### Layout

```text
lua/
├── custom/                      # Fork-specific (upstream-promised conflict-free zone)
│   ├── webdev.lua               # Extra LSP servers, mason tools, formatters/linters by ft + setup()
│   └── plugins/
│       └── init.lua             # Loads `require('custom.webdev').setup()` (vim.pack escape-hatch)
└── kickstart/
    ├── health.lua               # Upstream's `:checkhealth kickstart` (kept verbatim)
    └── plugins/                 # Upstream OPTIONAL example files (enabled via init.lua SECTION 10)
        ├── autopairs.lua, debug.lua, gitsigns.lua,
        ├── indent_line.lua, lint.lua, neo-tree.lua
```

`lua/kickstart/default/` (this fork's pre-migration modular split) is **deleted** — its content was
folded back into upstream's single-file `init.lua`.

`init.lua` SECTION 6 merges `require('custom.webdev').servers` into the base `servers` table and
extends `ensure_installed` with `require('custom.webdev').tools`. SECTION 10's
`require 'custom.plugins'` triggers `webdev.setup()`, which injects formatters/linters into the
already-initialised `conform.formatters_by_ft` and `lint.linters_by_ft` runtime tables.

### Enabled example plugins (uncommented in `init.lua` SECTION 10)

`indent_line`, `lint`, `autopairs`, `neo-tree`, `gitsigns`, `debug` — all upstream examples
are enabled.

### Inline preferences applied to `init.lua`

- `vim.g.have_nerd_font = true`
- `vim.o.relativenumber = true`
- `underline = { severity = { min = vim.diagnostic.severity.ERROR } }` (less noisy than upstream's `WARN`)
- Diagnostic `jump.on_jump` adopted verbatim from upstream (cursor-scoped, non-focusing float).
- `c_sharp` added to the pre-installed Treesitter parsers list.

### Web-dev LSP servers (added in `lua/custom/webdev.lua`)

- `ts_ls` — TypeScript/JavaScript (installed via `typescript-language-server`)
- `cssls` — CSS
- `html` — HTML
- `jsonls` — JSON

(`lua_ls` + `stylua` are in upstream's base `servers` table and are not re-listed here.)

### Mason tools (auto-installed via `lua/custom/webdev.lua`)

- `typescript-language-server`, `css-lsp`, `html-lsp`, `json-lsp` — LSP server binaries
- `oxlint` — JavaScript/TypeScript linter (high performance)
- `oxfmt` — JavaScript/TypeScript formatter
- `markdownlint` — Markdown linter

### Formatters by filetype (`conform.nvim`)

- `lua` → `stylua`
- `javascript` / `typescript` / `javascriptreact` / `typescriptreact` → `oxfmt`

### Linters by filetype (`nvim-lint`)

- `markdown` → `markdownlint`
- `javascript` / `typescript` / `javascriptreact` / `typescriptreact` → `oxlint`

### Markdown plugins (`lua/custom/plugins/markdown.lua`)

- `tadmccorkle/markdown.nvim` — editing toolkit: surround styles (`gs`/`ds`/`cs`),
  links (`gl`/`gx`), heading navigation (`]]`/`[[`, `]h`/`]H`), list/task editing
  (`<M-l><M-o>`, `<M-L><M-O>`, `<leader>mt`), `:MDInsertToc` / `:MDToc`
- `MeanderingProgrammer/render-markdown.nvim` — in-place viewing: styled
  headings, code blocks, tables, checkboxes, callouts. `:RenderMarkdown toggle`
- `cavanaug/render-markdown-mermaid.nvim` — renders fenced ```mermaid``` blocks
  as Unicode diagrams (virtual lines above the block, via the `bm` CLI);
  source is revealed when the cursor enters the block. Any terminal works —
  no image protocol required

---

### .NET development (`easy-dotnet.nvim`)

Added in `lua/custom/plugins/dotnet.lua`. Brings common .NET IDE workflows into Neovim:
Roslyn LSP, debugging via `nvim-dap`, test runner, package management, solution/project
commands, Entity Framework helpers, and more.

#### What it provides

- **Roslyn LSP** — official .NET language server, auto-starts for C# / Razor / CSHTML
- **Debugger** — `netcoredbg` integration via `nvim-dap` (configured in `kickstart/plugins/debug.lua`)
- **Test runner** — Rider-like floating test runner (`:Dotnet testrunner`)
- **Project actions** — run, build, test, watch, clean, restore via `:Dotnet ...`
- **Package management** — add/remove packages, show outdated versions inline
- **Solution management** — add/remove projects, select solutions
- **Entity Framework** — migration and database commands
- **User secrets** — edit .NET user secrets from within Neovim
- **Auto bootstrap namespace** — auto-insert namespace + class when opening new `.cs` files
- **Project file keymaps** — `<leader>ar` to add references inside `.csproj` / `.fsproj`

#### .NET-specific prerequisites

> These are **in addition** to the base prerequisites listed below.

- [.NET SDK 10.0 (LTS)](https://dotnet.microsoft.com/download/dotnet/10.0) — required; easy-dotnet's Roslyn LSP needs the .NET 10 SDK
- `EasyDotnet` global tool (required server for advanced features):
  ```bash
  dotnet tool install -g EasyDotnet
  ```
- `roslyn-language-server` global tool (LSP server; the plugin can auto-install it on first
  C# file open, but pre-installing avoids the wait):
  ```bash
  dotnet tool install -g roslyn-language-server --prerelease
  ```
- *(Optional)* `vscode-langservers-extracted` npm package (for Razor HTML support):
  ```bash
  npm install -g vscode-langservers-extracted
  ```
- *(Optional)* `dotnet-ef` global tool (for Entity Framework commands):
  ```bash
  dotnet tool install --global dotnet-ef
  ```

Run `:checkhealth easy-dotnet` inside Neovim to verify the setup.

#### .NET keymaps (leader: `<Space>`)

All live under `<leader>d` (registered as a which-key group "[D]otnet"):

| Keymap | Action |
|--------|--------|
| `<leader>dr` | Run project (picker) |
| `<leader>dR` | Run default project |
| `<leader>dd` | Debug project (picker) |
| `<leader>dD` | Debug default project |
| `<leader>db` | Build project |
| `<leader>dB` | Build solution |
| `<leader>dq` | Build + open quickfix |
| `<leader>dt` | Test project |
| `<leader>dT` | Test solution |
| `<leader>dtr` | Toggle test runner |
| `<leader>dp` | Add NuGet package |
| `<leader>do` | Show outdated packages |
| `<leader>ds` | Manage user secrets |
| `<leader>dn` | Create from `dotnet new` template |
| `<leader>drr` | Restore packages |
| `<leader>dc` | Clean build artefacts |
| `<leader>dem` | Add EF migration (prompts for name) |
| `<leader>deu` | Update EF database |
| `<leader>dw` | Watch project |
| `<leader>dX` | Reset persisted state |

Full command list: run `:Dotnet` inside Neovim.

### Prerequisites

- Neovim >= 0.12 (vim.pack floor)
- A [Nerd Font](https://www.nerdfonts.com/) (recommended for icons)
- `git`, `make`, `unzip`
- `ripgrep` (required for Telescope live grep)
- `fd-find` (Telescope dependency)
- A C compiler (`gcc` / `clang`) for Treesitter parsers
- Clipboard tool (`xclip` / `xsel` / `win32yank` depending on platform)
- Node.js 26 LTS & npm (required for web-dev LSPs/formatters/linters and optional Razor support)
- `bm` — Beautiful Mermaid CLI (npm global `beautiful-mermaid-cli`, renders mermaid diagrams)
- `tree-sitter` CLI (for some Treesitter parsers)
- .NET SDK 10.0 LTS (for `easy-dotnet.nvim`; Roslyn LSP requires it)
- `EasyDotnet` global .NET tool (for `easy-dotnet.nvim` server)

> **Tip:** A convenience script `install-prereqs.sh` is included in this repo. Run it to
> automatically install the base system dependencies and .NET tools (see
> [Install Prerequisites Script](#install-prerequisites-script)).

### Keymap highlights

Leader is `<Space>`. Upstream's keymaps (see upstream README's "Introduction" + `init.lua`) apply
unchanged. Fork-relevant additions:

- `\` — Neo-tree reveal (and `\` inside the tree to close it; from the enabled `neo-tree` example)
- `<leader>f` — Format buffer (`conform.nvim`)
- gitsigns example: `<leader>h*` hunk actions (`hs` stage, `hr` reset, `hp` preview, `hb` blame,
  `hd`/`hD` diff, `hQ`/`hq` quickfix), `]c`/`[c` hunk navigation, `ih` text object
- LSP (Neovim 0.11+ defaults wired through Telescope): `grr` references, `gri` implementation,
  `grd` definition, `grt` type definition, `gO` document symbols, `gW` workspace symbols,
  `grn` rename, `gra` code action

### Health check

Run `:checkhealth kickstart` to verify Neovim version and base requirements (upstream's
`lua/kickstart/health.lua`, kept verbatim).

---

## Introduction

A starting point for Neovim that is:

* Small
* Single-file
* Completely Documented

**NOT** a Neovim distribution, but instead a starting point for your configuration.

## Installation

### Install Neovim

Kickstart.nvim targets *only* the latest
['stable'](https://github.com/neovim/neovim/releases/tag/stable) and latest
['nightly'](https://github.com/neovim/neovim/releases/tag/nightly) of Neovim.
If you are experiencing issues, please make sure you have at least the latest
stable version. Most likely, you want to install neovim via a [package
manager](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package).
To check your neovim version, run `nvim --version` and make sure it is not
below the latest
['stable'](https://github.com/neovim/neovim/releases/tag/stable) version. If
your chosen install method only gives you an outdated version of neovim, find
alternative [installation methods below](#alternative-neovim-installation-methods).

### Install External Dependencies

External Requirements:
- Basic utils: `git`, `make`, `unzip`, C Compiler (`gcc`)
- [ripgrep](https://github.com/BurntSushi/ripgrep#installation),
  [fd-find](https://github.com/sharkdp/fd#installation)
- [tree-sitter CLI](https://github.com/tree-sitter/tree-sitter/blob/master/crates/cli/README.md#installation)
- Clipboard tool (xclip/xsel/win32yank or other depending on the platform)
- A [Nerd Font](https://www.nerdfonts.com/): optional, provides various icons
  - if you have it set `vim.g.have_nerd_font` in `init.lua` to true
- Emoji fonts (Ubuntu only, and only if you want emoji!) `sudo apt install fonts-noto-color-emoji`
- Language Setup:
  - If you want to write Typescript, you need `npm`
  - If you want to write Golang, you will need `go`
  - etc.

> [!NOTE]
> See [Install Recipes](#Install-Recipes) for additional Windows and Linux specific notes
> and quick install snippets

### Install Kickstart

> [!NOTE]
> [Backup](#FAQ) your previous configuration (if any exists)

Neovim's configurations are located under the following paths, depending on your OS:

| OS | PATH |
| :- | :--- |
| Linux, MacOS | `$XDG_CONFIG_HOME/nvim`, `~/.config/nvim` |
| Windows (cmd)| `%localappdata%\nvim\` |
| Windows (powershell)| `$env:LOCALAPPDATA\nvim\` |

#### Recommended Step

Create your own copy of this repo using GitHub's
["Use this template"](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
button so that you have your own copy that you can modify, then install by
cloning your new repo to your machine using one of the commands below,
depending on your OS.

Alternatively, you can [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
this repo if you prefer an easy upstream sync path (e.g., keeping your config
on a separate branch and fast-forwarding `master` from upstream). See the
[discussion in #1740](https://github.com/nvim-lua/kickstart.nvim/issues/1740)
for the tradeoffs between the two approaches.

> [!NOTE]
> Your repo's URL will be something like this:
> `https://github.com/<your_github_username>/kickstart.nvim.git`

You likely want to remove `nvim-pack-lock.json` from your repo's `.gitignore`
file too - it's ignored in the kickstart repo to make maintenance easier, but
it's recommended to track it in version control (see `:help vim.pack-lockfile`).

#### Clone kickstart.nvim

> [!NOTE]
> If following the recommended step above (i.e., creating your own repo from
> the template or fork), replace `nvim-lua` with `<your_github_username>`
> in the commands below

<details><summary> Linux and Mac </summary>

```sh
git clone https://github.com/nvim-lua/kickstart.nvim.git "${XDG_CONFIG_HOME:-$HOME/.config}"/nvim
```

</details>

<details><summary> Windows </summary>

If you're using `cmd.exe`:

```
git clone https://github.com/nvim-lua/kickstart.nvim.git "%localappdata%\nvim"
```

If you're using `powershell.exe`

```
git clone https://github.com/nvim-lua/kickstart.nvim.git "${env:LOCALAPPDATA}\nvim"
```

</details>

### Post Installation

Start Neovim

```sh
nvim
```

That's it! `vim.pack` will install all the plugins from your config. Use
`:lua vim.pack.update(nil, { offline = true })` to inspect plugin state and
`:lua vim.pack.update()` to fetch updates (`:write` applies updates, `:quit`
cancels them).

#### Read The Friendly Documentation

Read through the `init.lua` file in your configuration folder for more
information about extending and exploring Neovim. That also includes
examples of adding popularly requested plugins.

> [!NOTE]
> For more information about a particular plugin check its repository's documentation.


### Getting Started

[The Only Video You Need to Get Started with Neovim](https://youtu.be/m8C0Cq9Uv9o)

### FAQ

* What should I do if I already have a pre-existing Neovim configuration?
  * You should back it up and then delete all associated files.
  * This includes your existing init.lua and the Neovim files in `~/.local`
    which can be deleted with `rm -rf ~/.local/share/nvim/`
* Can I keep my existing configuration in parallel to kickstart?
  * Yes! You can use [NVIM_APPNAME](https://neovim.io/doc/user/starting.html#%24NVIM_APPNAME)`=nvim-NAME`
    to maintain multiple configurations. For example, you can install the kickstart
    configuration in `~/.config/nvim-kickstart` and create an alias:
    ```
    alias nvim-kickstart='NVIM_APPNAME="nvim-kickstart" nvim'
    ```
    When you run Neovim using `nvim-kickstart` alias it will use the alternative
    config directory and the matching local directory
    `~/.local/share/nvim-kickstart`. You can apply this approach to any Neovim
    distribution that you would like to try out.
* What if I want to "uninstall" this configuration:
  * Remove your config directory and local data directory (for example,
    `~/.config/nvim` and `~/.local/share/nvim`).
* Why is the kickstart `init.lua` a single file? Wouldn't it make sense to split it into multiple files?
  * The main purpose of kickstart is to serve as a teaching tool and a reference
    configuration that someone can easily use to `git clone` as a basis for their own.
    As you progress in learning Neovim and Lua, you might consider splitting `init.lua`
    into smaller parts. A fork of kickstart that does this while maintaining the
    same functionality is available here:
    * [kickstart-modular.nvim](https://github.com/dam9000/kickstart-modular.nvim)
  * Discussions on this topic can be found here:
    * [Restructure the configuration](https://github.com/nvim-lua/kickstart.nvim/issues/218)
    * [Reorganize init.lua into a multi-file setup](https://github.com/nvim-lua/kickstart.nvim/pull/473)

### Install Prerequisites Script

A `install-prereqs.sh` script is provided at the repo root to automate installation of
**all** prerequisites for this fork (base + web-dev + .NET). It detects your OS
(Ubuntu/Debian, Fedora, Arch, or macOS) and uses the appropriate package manager.

What it installs:
- Neovim (latest stable), git, make, unzip, gcc, ripgrep, fd-find, tree-sitter-cli, xclip
- Node.js 26 LTS & npm (via NodeSource on Debian/Ubuntu/Fedora, pacman on Arch, Homebrew on macOS; upgrades via nvm if `~/.nvm` exists)
- .NET SDK 10.0 LTS (Ubuntu archive or `dotnet/backports` PPA, Microsoft repo on Debian, `dotnet-sdk@10` cask on macOS)
- .NET global tools: `EasyDotnet`, `roslyn-language-server`, `dotnet-ef`
- npm global packages: `vscode-langservers-extracted`, `beautiful-mermaid-cli` (provides `bm`)

Usage:
```bash
chmod +x install-prereqs.sh
./install-prereqs.sh
```

> The script is idempotent — safe to re-run. It skips items already at the target version,
> upgrades Node.js / .NET when an older major is found, and runs `dotnet tool update` on
> already-installed .NET global tools so they track the current SDK.

### Install Recipes

Below you can find OS specific install instructions for Neovim and dependencies.

After installing all the dependencies continue with the [Install Kickstart](#install-kickstart) step.

#### Windows Installation

<details><summary>Windows with Microsoft C++ Build Tools and CMake</summary>
Kickstart's default config is make-only for `telescope-fzf-native.nvim`.
If `make` is unavailable, the plugin is skipped.

Recommended: install `make` (see the chocolatey section below).

If you want a CMake-only setup, customize `init.lua` in two places:

1. Include `telescope-fzf-native.nvim` when `cmake` is available:

```lua
if vim.fn.executable 'make' == 1 or vim.fn.executable 'cmake' == 1 then
  table.insert(plugins, gh 'nvim-telescope/telescope-fzf-native.nvim')
end
```

2. In the `PackChanged` hook, use CMake when `make` is unavailable:

```lua
if name == 'telescope-fzf-native.nvim' then
  if vim.fn.executable 'make' == 1 then
    run_build(name, { 'make' }, ev.data.path)
  elseif vim.fn.executable 'cmake' == 1 then
    run_build(name, { 'cmake', '-S.', '-Bbuild', '-DCMAKE_BUILD_TYPE=Release' }, ev.data.path)
    run_build(name, { 'cmake', '--build', 'build', '--config', 'Release', '--target', 'install' }, ev.data.path)
  end
  return
end
```

See `telescope-fzf-native` documentation for [build details](https://github.com/nvim-telescope/telescope-fzf-native.nvim#installation).
</details>
<details><summary>Windows with gcc/make using chocolatey</summary>
Alternatively, one can install gcc and make which don't require changing the config,
the easiest way is to use choco:

1. install [chocolatey](https://chocolatey.org/install)
either follow the instructions on the page or use winget,
run in cmd as **admin**:
```
winget install --accept-source-agreements chocolatey.chocolatey
```

2. install all requirements using choco, exit the previous cmd and
open a new one so that choco path is set, and run in cmd as **admin**:
```
choco install -y neovim git ripgrep wget fd unzip gzip mingw make tree-sitter
```
</details>
<details><summary>WSL (Windows Subsystem for Linux)</summary>

```
wsl --install
wsl
sudo add-apt-repository ppa:neovim-ppa/unstable -y
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip neovim
```
</details>

#### Linux Install
<details><summary>Ubuntu Install Steps</summary>

```
sudo add-apt-repository ppa:neovim-ppa/unstable -y
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip neovim
```
</details>
<details><summary>Debian Install Steps</summary>

```
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip curl

# Now we install nvim
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo rm -rf /opt/nvim-linux-x86_64
sudo mkdir -p /opt/nvim-linux-x86_64
sudo chmod a+rX /opt/nvim-linux-x86_64
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz

# make it available in /usr/local/bin, distro installs to /usr/bin
sudo ln -sf /opt/nvim-linux-x86_64/bin/nvim /usr/local/bin/
```
</details>
<details><summary>Fedora Install Steps</summary>

```
sudo dnf install -y gcc make git ripgrep fd-find tree-sitter-cli unzip neovim
```
</details>

<details><summary>Arch Install Steps</summary>

```
sudo pacman -S --noconfirm --needed gcc make git ripgrep fd tree-sitter-cli unzip neovim
```
</details>

### Alternative neovim installation methods

For some systems it is not unexpected that the [package manager installation
method](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package)
recommended by neovim is significantly behind. If that is the case for you,
pick one of the following methods that are known to deliver fresh neovim versions very quickly.
They have been picked for their popularity and because they make installing and updating
neovim to the latest versions easy. You can also find more detail about the
available methods being discussed
[here](https://github.com/nvim-lua/kickstart.nvim/issues/1583).


<details><summary>Bob</summary>

[Bob](https://github.com/MordechaiHadad/bob) is a Neovim version manager for
all platforms. Simply install
[rustup](https://rust-lang.github.io/rustup/installation/other.html),
and run the following commands:

```bash
rustup default stable
rustup update stable
cargo install bob-nvim
bob use stable
```

</details>

<details><summary>Homebrew</summary>

[Homebrew](https://brew.sh) is a package manager popular on Mac and Linux.
Simply install using [`brew install`](https://formulae.brew.sh/formula/neovim).

</details>

<details><summary>Flatpak</summary>

Flatpak is a package manager for applications that allows developers to package their applications
just once to make it available on all Linux systems. Simply [install flatpak](https://flatpak.org/setup/)
and setup [flathub](https://flathub.org/setup) to [install neovim](https://flathub.org/apps/io.neovim.nvim).

</details>

<details><summary>asdf and mise-en-place</summary>

[asdf](https://asdf-vm.com/) and [mise](https://mise.jdx.dev/) are tool version managers,
mostly aimed towards project-specific tool versioning. However both support managing tools
globally in the user-space as well:

<details><summary>mise</summary>

[Install mise](https://mise.jdx.dev/getting-started.html), then run:

```bash
mise plugins install neovim
mise use neovim@stable
```

</details>

<details><summary>asdf</summary>

[Install asdf](https://asdf-vm.com/guide/getting-started.html), then run:

```bash
asdf plugin add neovim
asdf install neovim stable
asdf set neovim stable --home
asdf reshim neovim
```

</details>

</details>
