# The Perl Conference in Pittsburgh 2019

This page has instructions for setting up CompleteShell for popular Perl commands.

## Installation

CompleteShell will support all modern shells, but for this talk we will just focus on Bash. Do these commands in a Bash shell:
```
# Clone the complete-shell repository to somewhere:
git clone git@github.com:complete-shell/complete-shell /path/to/complete-shell

# Source the `.rc` file to enable it. You can just enable in the current shell or
# add it to your Bash startup file (like `~/.bashrc`):
source /path/to/complete-shell/.rc
```

Try the `complete-shell` command to make sure it works:
```
complete-shell --help
```

Try tab completion on the complete-shell command itself:
```
complete-shell <tab><tab>
```

The command `complete-shell` is long and hard to type. Add a `cs` alias and then add
tab completion for it:
```
alias cs=complete-shell
complete-shell alias complete-shell cs
cs <tab><tab>
```

Try out the CompleteShell modern settings (like single_tab):
```
cs config
cs config modern_settings true
cs config
cs <tab>
```

Install completion for the `prove` command:
```
cs install prove
cs list
prove --<tab>
```

Install completion for all the Perl related commands:
```
cs search @perl
cs install @perl
cs list
```

Try `cpanm` completion:
```
cpanm <tab>
```