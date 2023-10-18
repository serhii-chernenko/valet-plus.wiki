# Install Homebrew

> Skip this step if you have it already.

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

# Uninstall unnecessary services

```shell
brew uninstall valet-php@7.4
brew uninstall valet-php@8.1
brew uninstall php
brew uninstall httpd
brew uninstall elasticsearch
brew uninstall elasticsearch-full
brew uninstall opensearch
brew uninstall ngrok
brew untap henkrehorst/php
brew cleanup
```

# Configure GIT

> Skip this step if you have it already.

# Installation

```shell
brew install git
```

# Generate SSH keys

```shell
ssh-keygen
```

The generate keys have to be available in the directory: `~/.ssh/`.

# Add these keys to your GitHub account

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

# Install PHP to macOS via Homebrew

```shell
brew update
brew tap shivammathur/php
brew install php@8.1
brew link php@8.1 --force --overwrite
```

Make sure that PHP is working correctly

```shell
php -v
```

It has to return something like:

```
PHP 8.1.22 (cli) (built: Aug  3 2023 17:09:58) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.1.22, Copyright (c) Zend Technologies
    with Zend OPcache v8.1.22, Copyright (c), by Zend Technologies
```

# Install Composer

```shell
brew install composer
```

Make `composer` command executable globally:

```bash
export PATH="$PATH:$HOME/.composer/vendor/bin"
```

to `~/.zshrc` (for zsh) or `~/.bash_profile` (for bash). 

Depends on your shell:

```shell
echo $SHELL
```

Check the result:

```shell
composer -V
```

It has to return something like:

```
Composer version 2.5.8 2023-06-09 17:13:21
```

# Install Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) or [OrbStack](https://orbstack.dev/).

> If you have macOS, you might try to have a look at [OrbStack](https://orbstack.dev/) instead of [Docker Desktop](https://www.docker.com/products/docker-desktop/). This tool has to be faster and easier to use than Docker Desktop. But it absolutely up to you.


# Require the composer package globally

You can run this command from any directory and any time, 'cause I'll be updating the package sometimes:

```shell
composer global require serhiichernenko/valet-plus:dev-feature/magento2-improvement
```

# Install Valet+ with MariabDB 10.4

Check for common issues preventing Valet+ from installing
```shell
valet fix
```

Install Valet+

```bash
# With Mariadb 10.4 (I recommend)
valet install --with-mariadb
# With Mysql 5.7
valet install
# With Mysql 8
valet install --with-mysql-8
```

# Make `ngrok` command executable globally

Add:

```bash
export PATH="$HOME/.composer/vendor/serhiichernenko/valet-plus/bin:$PATH"
```

to `~/.zshrc` (for zsh) or `~/.bash_profile` (for bash).