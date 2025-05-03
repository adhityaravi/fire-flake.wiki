
## Git

This is an **pilot module** within the `fire-flake` system, providing basic Git configuration via [Home Manager](https://nix-community.github.io/home-manager/). While it is currently available for use, it is not expected to add significant value in its current form due to the following reasons:

1. **Git is already required** to use fire-flake (e.g., for fetching flakes).
2. The module is **minimal and not deeply integrated**, as I primarily use [LazyGit](https://github.com/jesseduffield/lazygit) via Neovim instead of the CLI.

However, it **does provide a set of useful Git aliases** and lays groundwork for future remote or automated Git configurations. In the future, this module will likely be **moved to a system-level NixOS module**.

---

### Features

* Basic Git user identity configuration (`userName`, `userEmail`)
* Optional GPG signing key (`signingKey`)
* Standard Git config overrides (`extraConfig`)
* Handy command-line Git aliases (`aliases`)

---

### Example Configuration

To enable Git configuration using this module, add the following to your `home.nix` file located under `/profile/user`:

```nix
# Git
custom.git = {
  enable = true;
  userName = userVars.git.name;
  userEmail = userVars.git.email;
};
```

This will apply the configuration defined in `git.nix`. It requires that `userVars.git.name` and `userVars.git.email` are securely set (see [`Home.md`](./Home.md) for guidance on securely storing and versioning personal information).

---

### Git Aliases Provided (Defaults)

These default Git command aliases are available:

| Alias     | Command                                  |
| --------- | ---------------------------------------- |
| `co`      | `checkout`                               |
| `br`      | `branch`                                 |
| `cm`      | `commit -m`                              |
| `st`      | `status`                                 |
| `lg`      | `log --graph --oneline --decorate --all` |
| `last`    | `log -1 HEAD`                            |
| `amend`   | `commit --amend --no-edit`               |
| `unstage` | `reset HEAD --`                          |
| `undo`    | `reset --soft HEAD~1`                    |

---

### Future Plans

* Will be ported to a system-level NixOS module for more universal applicability.
* Potential support for **remote Git configuration**, e.g., automating signing, pushing, or secure SSH setup.

---

### Related Resources

* [`.Neovim.md`](./.Neovim.md) – for git integrations in Neovim.
* [`Home.md`](./Home.md) – instructions for setting secure user variables like Git name/email.

