# Give Claude Code its own Git identity

This runbook sets up a machine so that Claude Code's commits are signed with a key made for that machine, and its pushes use a GitHub token limited to the repos you choose. Your own commits and pushes, from your terminal, keep your own keys. Use it on any machine where you let Claude Code commit and push.

GitHub then marks each commit *Verified* by the key that signed it, so you can tell Claude Code's commits from yours at a glance.

> [!NOTE]
> Steps 1 and 2 are tested on Arch Linux with git 2.56, and so is step 3's include, with the variables set by hand. Steps 4 to 7 aren't tested yet.

## Prerequisites

- git 2.34 or later, for SSH commit signing
- OpenSSH's `ssh-keygen`
- Claude Code, with its user settings in `~/.claude/settings.json`
- The GitHub CLI, `gh`. On Arch, install it with `sudo pacman -S github-cli`
- Admin access to the GitHub repos Claude Code may push to

## 1. Create the machine's signing key

1. Create the key and the file git checks signatures against:

   ```bash
   ssh-keygen -t ed25519 -N '' -C "machine-signing@$(uname -n)" -f ~/.ssh/id_ed25519_machine_signing
   mkdir -p ~/.config/git
   printf '%s %s\n' "machine-signing@$(uname -n)" "$(cut -d' ' -f1,2 ~/.ssh/id_ed25519_machine_signing.pub)" > ~/.config/git/machine-allowed-signers
   ```

   The key has no passphrase, so Claude Code can sign without anyone at the keyboard. It grants no access to anything: it only proves which machine made a commit.

2. Print the public key. You add it to GitHub in step 5:

   ```bash
   cat ~/.ssh/id_ed25519_machine_signing.pub
   ```

## 2. Write the machine's git settings

Create `~/.config/git/machine.gitconfig`:

```ini
# Sign every commit and tag with this machine's key.
[gpg]
    format = ssh
[gpg "ssh"]
    allowedSignersFile = ~/.config/git/machine-allowed-signers
[user]
    signingkey = ~/.ssh/id_ed25519_machine_signing.pub
[commit]
    gpgsign = true
[tag]
    gpgsign = true

# Use HTTPS for GitHub, so pushes use the machine's token.
[url "https://github.com/"]
    insteadOf = git@github.com:
    insteadOf = ssh://git@github.com/

# Read GitHub logins from the machine's own gh login. The empty
# value clears any helper set in ~/.gitconfig.
[credential "https://github.com"]
    helper =
    helper = "!GH_CONFIG_DIR=\"$HOME/.config/gh-machine\" gh auth git-credential"
```

Nothing loads this file yet, so your own git is unchanged.

## 3. Load the settings in Claude Code sessions

1. Add an `env` block to `~/.claude/settings.json`, beside the settings already there:

   ```json
   {
     "env": {
       "GIT_CONFIG_COUNT": "1",
       "GIT_CONFIG_KEY_0": "include.path",
       "GIT_CONFIG_VALUE_0": "~/.config/git/machine.gitconfig"
     }
   }
   ```

   Every git command Claude Code runs now includes `machine.gitconfig`. Restart Claude Code to pick up the change.

2. Add this line to `~/.zshenv`:

   ```bash
   [[ -n $CLAUDECODE && -d $HOME/.config/gh-machine ]] && export GH_CONFIG_DIR="$HOME/.config/gh-machine"
   ```

   Every `gh` command Claude Code runs, such as opening a pull request, now uses the machine's login from step 4. `gh` in your own terminal keeps your own login.

If your shell isn't zsh, add `"GH_CONFIG_DIR": "/home/<your-username>/.config/gh-machine"` to the `env` block instead. See [why the gh setting comes from the shell](#why-the-gh-setting-comes-from-the-shell).

You can deploy the same `settings.json` and `.zshenv` to machines without this setup. git skips a missing include file without an error, and the `.zshenv` line does nothing when the login folder is missing.

## 4. Log in to GitHub with a limited token

1. On GitHub, open *Settings > Developer settings > Personal access tokens > Fine-grained tokens* and click **Generate new token**.
2. Fill in the token:

   | Field | Value |
   | --- | --- |
   | *Token name* | **The machine's name**, so you can tell tokens apart |
   | *Expiration* | **90 days** |
   | *Repository access* | **Only select repositories**, then the repos Claude Code may push to |
   | *Permissions* | **Read and write** for *Contents* and *Pull requests* |

3. Click **Generate token** and copy it.
4. On the machine, log in to `gh` in the machine's own config folder, and paste the token when it asks:

   ```bash
   GH_CONFIG_DIR=~/.config/gh-machine gh auth login --hostname github.com --git-protocol https
   ```

5. Check the login:

   ```bash
   GH_CONFIG_DIR=~/.config/gh-machine gh auth status
   ```

   The output names your GitHub account and says it's logged in to github.com.

The token stays in `gh`'s login, never in a file you commit. When it expires, generate a new one and repeat steps 4 and 5.

## 5. Add the signing key to GitHub

1. On GitHub, open *Settings > SSH and GPG keys* and click **New SSH key**.
2. Set *Key type* to **Signing Key**, paste **the public key from step 1**, and click **Add SSH key**.
3. On the same page, under *Vigilant mode*, select **Flag unsigned commits as unverified**.

Vigilant mode marks every unsigned commit made under your name as *Unverified*, so a commit that skipped signing stands out.

## 6. Require pull requests on main

Do this on each repo the token can push to.

1. Open the repo's *Settings > Rules > Rulesets* and click **New ruleset > New branch ruleset**.
2. Name the ruleset, set *Enforcement status* to **Active**, and under *Target branches* click **Add target > Include default branch**.
3. Select **Require a pull request before merging** and click **Create**.

Nobody bypasses the ruleset unless you add them to its bypass list, so Claude Code can push branches but can't change `main` directly. GitHub Free enforces rulesets only on public repos. Private repos need GitHub Pro or a paid organization plan.

## 7. Check the setup

1. In a Claude Code session, ask Claude Code to run:

   ```bash
   git config --get commit.gpgsign
   git log -1 --show-signature
   gh auth status
   ```

   The first command prints `true`. After Claude Code's next commit, the second shows a good signature from `machine-signing@` and the machine's name. The third names your GitHub account and says it's logged in to github.com.

2. In your own terminal, run:

   ```bash
   git config --get commit.gpgsign
   ```

   It prints nothing, unless you sign your own commits.

## Automate it with dfutil

The [dotfiles repo](https://github.com/myah-mitchell/dotfiles) has a `machine-git` preset for [dfutil](https://github.com/myah-mitchell/dfutil) that does steps 1 to 3. It deploys `machine.gitconfig` and the `settings.json` include, creates the key if it's missing, and prints the public key. It never replaces an existing key. The `.zshenv` line from step 3 is in the dotfiles' own `.zshenv`, which every host gets.

```bash
dfutil preset select machine-git
dfutil apply
```

Steps 4 to 7 stay manual, because they need GitHub and a token that never goes in the repo.

## Troubleshooting

### Commits fail with "Couldn't load public key"

The signing key from step 1 is missing. Create it again with step 1, then add the new public key to GitHub with step 5.

### Pushes fail with "could not read Username"

git found no GitHub login. Either `gh` isn't installed, or the machine's `gh` login is missing. Check it with `GH_CONFIG_DIR=~/.config/gh-machine gh auth status`, and log in with step 4.

### Pushes fail with "Authentication failed"

The token expired or was revoked. Generate a new one and repeat steps 4 and 5 of [Log in to GitHub with a limited token](#4-log-in-to-github-with-a-limited-token).

### Pushes fail with "Permission denied" or "403"

The token can't reach that repo, or lacks *Contents* write access. Edit the token on GitHub and add the repo or the permission.

### Claude Code says the GitHub CLI isn't signed in

Claude Code's `gh` commands can't find the machine's login, so it can push a branch but can't open the pull request. Ask Claude Code to run `echo $GH_CONFIG_DIR`. If it prints nothing, the line from step 3 is missing from `~/.zshenv`, or the login from step 4 doesn't exist yet.

## Background

### Why a separate key, not a YubiKey

A security key needs a touch for every signature. Claude Code often commits with nobody at the keyboard, and a commit waiting for a touch stalls the session. The machine key proves which machine made a commit without that wait, and access stays limited by the token, not the key.

### Why SSH URLs turn into HTTPS

GitHub accepts tokens only over HTTPS. Over SSH it checks SSH keys, so an SSH remote would send Claude Code's push to your own key. The `insteadOf` lines rewrite GitHub SSH URLs for Claude Code's git commands only, and leave every repo's stored remote alone.

### Why the settings come from environment variables

Claude Code passes its `env` settings to every command it runs. git reads `GIT_CONFIG_COUNT` and its numbered keys as command-line settings, which take priority over `~/.gitconfig`. That's what lets `machine.gitconfig` replace the global credential helper for Claude Code without touching your terminal.

### Why the gh setting comes from the shell

`gh` reads its login from the folder named in `GH_CONFIG_DIR`, and takes the value as written. Claude Code passes `env` values on without expanding `~` or `$HOME`, so `settings.json` would need the full path with your user name in it. That breaks a settings file shared between machines or kept in a public repo.

zsh reads `~/.zshenv` for every command Claude Code runs, and Claude Code sets `CLAUDECODE` for those commands. The line sets `GH_CONFIG_DIR` only there, so `gh` in your terminal never sees it.
