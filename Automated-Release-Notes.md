Automated release notes via [GitHub Changelog Generator](https://github.com/skywinder/github-changelog-generator).

# Installation

Followed installation instructions [provided by the repo](https://github.com/skywinder/github-changelog-generator#installation), with two caveats:

1.  I needed `sudo` (because of the draconian security restrictions on the laptop).
2.  I needed to update my version of Ruby (via https://stackoverflow.com/questions/38194032/how-to-update-ruby-version-2-0-0-to-the-latest-version-in-mac-osx-yosemite)
    - Downloaded RVM via `sudo \curl -sSL https://get.rvm.io | bash -s stable` (needed sudo for corporate security policy)
    - `rvm install ruby-2.4.2`
    - This seemed to set Ruby to 2.4.2, despite the S.O. article suggesting I would need to select it via `rvm use`.
3.  `sudo gem install github_changelog_generator`

## RVM installation response

For record.  Seems to work fine as is.

```
 sudo \curl -sSL https://get.rvm.io | bash -s stable
Password:
Downloading https://github.com/rvm/rvm/archive/1.29.3.tar.gz
Downloading https://github.com/rvm/rvm/releases/download/1.29.3/1.29.3.tar.gz.asc
Found PGP signature at: 'https://github.com/rvm/rvm/releases/download/1.29.3/1.29.3.tar.gz.asc',
but no GPG software exists to validate it, skipping.

Upgrading the RVM installation in /Users/brclemen/.rvm/
    RVM PATH line found in /Users/brclemen/.mkshrc /Users/brclemen/.profile /Users/brclemen/.bashrc.
    RVM PATH line not found for Zsh, rerun this command with '--auto-dotfiles' flag to fix it.
    RVM sourcing line found in /Users/brclemen/.profile /Users/brclemen/.bash_profile /Users/brclemen/.zlogin.
Upgrade of RVM in /Users/brclemen/.rvm/ is complete.

Upgrade Notes:


  * WARNING: '~/.profile' file found. To load it into your shell, add the following line to '/Users/brclemen/.bash_profile':

      source ~/.profile

  * No new notes to display.
```