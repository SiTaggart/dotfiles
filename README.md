# Dotfiles (Simon Taggart)

My dotfiles for macOS and [Omarchy](https://omarchy.org) Linux.

## How to install

The same command installs on both systems. It may overwrite existing dotfiles
in your HOME. macOS also requires the [XCode Command Line
Tools](https://developer.apple.com/downloads).

```bash
$ bash -c "$(curl -fsSL https://raw.githubusercontent.com/SiTaggart/dotfiles/main/bin/dotfiles)"
```

N.B. If you wish to fork this project and maintain your own dotfiles, you must
substitute my username for your own in the above command and the 2 variables
found at the top of the `bin/dotfiles` script.

## How to update

You should run the update when:

- You make a change to `~/.dotfiles/git/gitconfig` (the only file that is
  copied rather than symlinked).
- You want to pull changes from the remote repository.
- You want to update Homebrew formulae and global packages (macOS).

Run the dotfiles command:

```bash
$ dotfiles
```

Options:

<table>
    <tr>
        <td><code>-h</code>, <code>--help</code></td>
        <td>Help</td>
    </tr>
    <tr>
        <td><code>-l</code>, <code>--list</code></td>
        <td>List of additional applications to install</td>
    </tr>
    <tr>
        <td><code>--no-packages</code></td>
        <td>Suppress package updates</td>
    </tr>
    <tr>
        <td><code>--no-sync</code></td>
        <td>Suppress pulling from the remote repository</td>
    </tr>
</table>

## macOS and Linux

Most files are shared. Each system has one file for its shell settings and one
for its installation steps:

- `shell/bash_macos` and `shell/bash_linux` give the same commands the right
  meaning on each system. `open`, `pbcopy`, `pbpaste`, `myip`, `localip` and
  `flushdns` work on both.
- `lib/macos` and `lib/linux` define the same four functions, which
  `bin/dotfiles` calls in order.
- `git/gitconfig_macos` holds the Keychain, Kaleidoscope and VS Code settings.
  Only macOS links it.

On Linux, the installer works with Omarchy and does not replace its files:

- `~/.bashrc` stays in place. The installer adds one line that opens zsh in new
  terminals. Run `bash` to use Omarchy's own shell and shortcuts.
- Omarchy provides the apps, fonts and default editor. Use `omarchy update` to
  update packages.
- `curlrc` and `inputrc` are not linked. `curlrc` identifies curl as a browser,
  and services such as `wttr.in` then return a web page instead of text.

To go back to bash, delete the `zsh_handoff` line from `~/.bashrc`.

## Features

## Inspiration / modernization notes

See `docs/inspiration.md` for a menu of common dotfiles patterns and settings you may want to adopt.

### Automatic software installation

Homebrew formulae (macOS):

- Managed by `lib/brew` (formulae + casks), including: coreutils, git, bash, node, fnm, gh, mas, postgresql, zsh, ripgrep.

Global packages (macOS):

- Managed by `lib/bun` (global packages installed with bun).

Arch packages (Linux):

- Managed by `lib/linux`, which adds only what Omarchy does not include.

### Custom macOS defaults

Custom macOS settings can be applied during the `dotfiles` process. They can
also be applied independently by running the following command:

```bash
$ osxdefaults
```

### Bootable backup-drive script

These dotfiles include a script that uses `rsync` to incrementally back up your
data to an external, bootable clone of your computer's internal drive. First,
make sure that the value of `DST` in the `bin/backup` script matches the name
of your backup-drive. Then run the following command:

```bash
$ backup
```

For more information on how to setup your backup-drive, please read the
preparatory steps in this post on creating a [Mac OS X bootable backup
drive](http://nicolasgallagher.com/mac-osx-bootable-backup-drive-with-rsync/).

### iTerm Color Theme

Use Oceanic Next iTerm port, found here: [https://github.com/mhartington/oceanic-next-iterm](https://github.com/mhartington/oceanic-next-iterm)

### ZSH and Oh My Posh

Oh My Zsh continues to provide plugins and shell behavior, while Oh My Posh
owns the prompt. Homebrew installs the binary on macOS, and mise installs it on
Linux. `zsh/oh-my-posh.omp.json` is the tracked local theme used by `zsh/zshrc`;
shell startup does not download a theme. Terminals should use a Nerd Font:
`lib/fonts` provides them on macOS, and Omarchy includes one.

Claude Code renders its status line with the same palette. Its settings point
`statusLine` at `bin/claude-statusline`, which forwards the session payload to
the Orca agent hook when present and then renders `zsh/claude.omp.json` with
`oh-my-posh claude`.

During the migration soak, the previously installed Powerlevel10k clone is
left in place as a first-update fallback when Oh My Posh is not yet available.
To roll back, remove the Oh My Posh initializer and restore the Powerlevel10k-
owned lines in `zsh/zshrc`. Do not restore the complete file because it may
contain unrelated local settings.

### Local/private Bash

Any private and custom Bash commands and configuration should be placed in a
`~/.bash_profile.local` file. This file will not be under version control or
committed to a public repository. If `~/.bash_profile.local` exists, it will be
sourced for inclusion in `bash_profile`.

Here is an example `~/.bash_profile.local`:

```bash
# PATH exports
PATH=$PATH:~/.gem/ruby/1.8/bin
export PATH

# Git credentials
# Not under version control to prevent people from
# accidentally committing with your details
GIT_AUTHOR_NAME="Simon Taggart"
GIT_AUTHOR_EMAIL="simon@example.com"
GIT_COMMITTER_NAME="$GIT_AUTHOR_NAME"
GIT_COMMITTER_EMAIL="$GIT_AUTHOR_EMAIL"
# Set the credentials (modifies ~/.gitconfig)
git config --global user.name "$GIT_AUTHOR_NAME"
git config --global user.email "$GIT_AUTHOR_EMAIL"

# Aliases
alias code="cd ~/Code"
```

N.B. Because the `git/gitconfig` file is copied to `~/.gitconfig`, any private
git configuration specified in `~/.bash_profile.local` will not be committed to
your dotfiles repository.

### Custom location for Homebrew installation

If your Homebrew installation is not in `/usr/local` then you must prepend your
custom installation's `bin` to the PATH in a file called `~/.dotfilesrc`:

```bash
# Add `brew` command's custom location to PATH
PATH="/opt/acme/bin:$PATH"
```

## Acknowledgements

Inspiration and code was taken from many sources, including:

- [@mathiasbynens](https://github.com/mathiasbynens) (Mathias Bynens)
  [https://github.com/mathiasbynens/dotfiles](https://github.com/mathiasbynens/dotfiles)
- [@tejr](https://github.com/tejr) (Tom Ryder)
  [https://github.com/tejr/dotfiles](https://github.com/tejr/dotfiles)
- [@gf3](https://github.com/gf3) (Gianni Chiappetta)
  [https://github.com/gf3/dotfiles](https://github.com/gf3/dotfiles)
- [@cowboy](https://github.com/cowboy) (Ben Alman)
  [https://github.com/cowboy/dotfiles](https://github.com/cowboy/dotfiles)
- [@alrra](https://github.com/alrra) (Cãtãlin Mariş)
  [https://github.com/alrra/dotfiles](https://github.com/alrra/dotfiles)
