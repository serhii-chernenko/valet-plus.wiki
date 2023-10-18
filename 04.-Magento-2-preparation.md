# Configure GIT

> Skip this step if you have it already.

## Installation

```shell
brew install git
```

## Generate SSH keys

```shell
ssh-keygen
```

The generate keys have to be available in the directory: `~/.ssh/`.

## Add these keys to your GitHub account

Get the content of your public key:

```shell
# If the `pbcopy` command is available
cat ~/.ssh/id_rsa.pub | pbcopy
# Or just
cat ~/.ssh/id_rsa.pub
# and copy the output manually from your terminal
```

Create a new key in your GitHub account:

[SSH and GPG keys](https://github.com/settings/keys)

# Make `ngrok` command executable globally

Add:

```bash
export PATH="$HOME/.composer/vendor/serhiichernenko/valet-plus/bin:$PATH"
```

to `~/.zshrc` (for zsh) or `~/.bash_profile` (for bash).