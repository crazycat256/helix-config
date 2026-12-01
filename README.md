# Helix configuration

Personal configuration for [Helix](https://helix-editor.com/).

## Install

Clone this repository directly into Helix's configuration directory:

```sh
git clone https://github.com/crazycat256/helix-config.git "${XDG_CONFIG_HOME:-$HOME/.config}/helix"
```

The destination directory must not exist before cloning. To get updates later, run `git -C "${XDG_CONFIG_HOME:-$HOME/.config}/helix" pull`.

The Python configuration uses `basedpyright-langserver`; install it separately to enable its features.
