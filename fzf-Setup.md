Bash completion is much better for large completions by using complete-shell's `fzf` support. Read about fzf [here](https://github.com/junegunn/fzf#readme).

You can enable it with: `complete-shell config use_fzf true`.

The `use_fzf` option is true by default if you set `modern_settings` to `true`.

**The `use_fzf` option requires that the `fzf` program is installed.**

### Quick fzf Installation
```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
export PATH=~/.fzf/bin:$PATH    # Add this line to your shell startup file.
```

Note: If you don't want to use fzf with complete-shell just:
```
complete-shell config use_fzf false
```