`fire-flake` is a **modular, opinionated Nix flake** tailored for software development environments (SDEs). It is not designed to be minimal or lightweight—instead, the focus is on delivering a **feature-rich, developer-optimized setup** that provides tools, integrations, and automation out of the box.

This wiki documents the design, structure, and usage of the fire-flake system, along with guides and configuration tips for its key components.

---

## ⚙️ Design Philosophy

> ℹ️ **Info**
>
> Currently I am more focused on user level configurations via Home Manager.

### Modular by Default

fire-flake is desingned around **high modularity**, making it easy to:

* Understand and navigate individual components (e.g., editors, shell, git).
* Extend with new tools or configurations.
* Reuse across systems or projects.

Each major tool or environment (like Neovim, Git, terminal, etc.) has its own module, typically under the [`/modules/home-manager/programs/`](https://github.com/adhityaravi/fire-flake/tree/main/fire-flake/modules/home-manager/programs) directory.

### Opinionated but Extensible

While fire-flake is modular, it also has **strong opinions**. Its mostly my personal preferences, as this is started a project to allow me to distro hop, maintain versions of my different user profile configurations (personal, work, etc), and switch between machines with as much ease as possible. So,

* It **selects specific tools** instead of offering a menu of interchangeable ones.
* For example, instead of supporting multiple editors or IDEs, it **adopts Neovim** as the primary environment and builds a robust setup around it.
* However, thanks to the modular structure, users can still introduce other tools cleanly if needed. Or atleast, it hopes to allow that.

This is not a do-it-yourself toolkit; it's a **framework** designed to get you up and running with battle-testedand feature-rich defaults, while still giving you room to grow.

### fire-flake-config: Personal Configuration Separation

To keep sensitive or personal information like your name, email, SSH keys, and certain allowed tweaks out of the public fire-flake repo, a companion repository was created:

> 🔗 [fire-flake-config](https://github.com/adhityaravi/fire-flake-config)

Use `fire-flake-config` to:

* Maintain your personal overlays and secrets.
* Version and reuse your customizations safely.

### Nix Version: Stable… for Now

Currently, fire-flake is built on **Nixpkgs 24.11 (stable)**. There's no deeply principled reason for this—yet. The eventual plan is to move to `nixpkgs-unstable` to stay ahead with modern tools and updates, once reliability concerns are addressed.

---

## 🚀 Installation

fire-flake only requires two base dependencies:

* **Nix** package manager (in multi-user mode)
* **Home Manager** (installed via `nix profile`)

You can install both with the provided `install.sh` script, or follow the manual steps below:

### 📜 Manual Installation Steps

#### 1. Install Nix Package Manager (multi-user mode)

```bash
curl -L https://nixos.org/nix/install | sh -s -- --daemon
```

#### 2. Enable Flakes and Nix Command

```bash
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

#### 3. Source the Nix Environment

```bash
# For most shells
. /nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh
# Fallback if above doesn't exist
. /etc/profile.d/nix.sh
```

#### 4. Install Home Manager

```bash
nix profile install github:nix-community/home-manager
```

## Usage

Currently only `home-manager` related stuff is being developed. And I plan to add 2 profiles out-of-the-box: 

* `default` — A general-purpose development environment with Neovim, Git, and other tools
* `omamori` — A very niche profile for my work which will be built on top of the default profile

To use fire-flake, you need to clone the repository using

```bash
git clone https://github.com/adhityaravi/fire-flake.git
```

Then, navigate to the cloned directory:

```bash
cd fire-flake/fire-flake
```

Then apply the profile that you want to use. For example, to apply the `default` profile, run:

```bash
home-manager --impure switch --flake .#default
```

The `--impure` flag is necessary because the `home-manager` command needs to access the `$USER` environment variable, which tarnishes the purity of the flake. But meh, I don't specifically care about purity as this allows some automation. You can read more about the `--impure` flage [here](https://nix-community.github.io/home-manager/index.html#sec-flakes-impure)

---

## Roadmap

- [x] Modular user-level Home Manager setup
- [x] fire-flake-config repository for private configuration
- [ ] Make flake accessible directly through github without local cloning
- [ ] Extend available programs for a ready-out-of-bag setup
    - [x] Git
    - [x] Neovim
    - [ ] kitty
    - [ ] fish
    - [ ] starship
- [ ] Devshells
- [ ] Secrets management with sops-nix
- [ ] NixOS full system configuration
- [ ] Bootstrap flow for system setup

---

## 📚 fire-flake Modules (default)

* [Neovim](./Neovim)
* [Git](./Git)
