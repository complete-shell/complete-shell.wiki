NOTE: These instructions require that you have the [brew](https://brew.sh/) command installed on your Mac.

## Intro to Bash on Mac

MacOS ships with Bash 3.2 which was released in 2007. This is because of GPL license issues, so it will likely never be updated. This old version of Bash is lacking, especially in its completion features. But it does work, and CompleteShell will work with it.

These instructions show how to set up Bash completion and CompleteShell completion for stock Bash (3.2) and latest Bash (5.0).

## Bash 3.2 setup

Run the following commands one at a time. Pay close attention to the messages given by `brew install`.

```
# Make sure you are running Bash 3.2
[[ ${BASH_VERSINFO[0]} -eq 3 ]] && echo OK || echo 'Not Bash 3.2'

# Uninstall bash-completion@2 if present (unlikely)
brew ls | grep '^bash-completion@2$' && brew uninstall bash-completion@2

# Install bash-completion
brew ls | grep '^bash-completion$' || brew install bash-completion

# Enable Bash completion in your shell
source /usr/local/etc/bash_completion

# Check to make sure completion is really on
command -v _get_comp_words_by_ref >/dev/null && echo OK || echo 'NOT OK'

# Turn on CompleteShell (See https://github.com/complete-shell/complete-shell#installation)
source /path/to/complete-shell/.rc

# Try tab completion
complete-shell <TAB><TAB>
```

## Bash 5.0 setup

For the best possible Bash tab completion, you should be using Bash 5.0.

First make sure you have Bash 5 installed. See https://itnext.io/upgrading-bash-on-macos-7138bd1066ba for help on that.

Run the following commands one at a time. Pay close attention to the messages given by `brew install`.

```
# Make sure you are running Bash 5.0
[[ ${BASH_VERSINFO[0]} -eq 5 ]] && echo OK || echo 'Not Bash 5.0'

# Uninstall 'bash-completion' if present
brew ls | grep '^bash-completion$' && brew uninstall bash-completion

# Install bash-completion@2
brew ls | grep '^bash-completion@2$' || brew install bash-completion@2

# Enable Bash completion in your shell
source /usr/local/etc/profile.d/bash_completion.sh

# Check to make sure completion is really on
command -v _get_comp_words_by_ref >/dev/null && echo OK || echo 'NOT OK'

# Turn on CompleteShell (See https://github.com/complete-shell/complete-shell#installation)
source /path/to/complete-shell/.rc

# Try tab completion
complete-shell <TAB><TAB>
```

