# aux4/system-installer-zypper

An aux4 system installer for zypper-based Linux distributions, including openSUSE.

## Installation

```bash
aux4 aux4 pkger install aux4/system-installer-zypper
```

## Install a package

```bash
aux4 aux4 pkger system zypper install <package>
```

The installer runs zypper non-interactively and disables recommended-package expansion so tenant dependencies remain explicit and reproducible.

## Remove a package

```bash
aux4 aux4 pkger system zypper uninstall <package>
```

The same commands are available through the `linux` alias:

```bash
aux4 aux4 pkger system linux install <package>
```

## Requirements

- Linux with zypper available.
- `aux4/pkger` installed.
- Package operations must run with root privileges.
