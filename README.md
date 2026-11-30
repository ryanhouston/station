# Station

Station is a _most triumphant_ Ansible based declarative configuration for my
work**station**(s).

![Station](https://static.wikia.nocookie.net/billandted/images/8/8c/Station_II.jpg)

It's aim is to _be excellent to each other_ in order to document the tools I
consistently use on my workstation with configuration as code.

_Party on, dudes!_

![Bill & Ted](https://static01.nyt.com/images/2020/08/31/us/31xpbillted/31xpbillted-jumbo-v2.jpg)

## Setting up the Station

Install ansible on your system. On a Debian base system I use

`sudo apt install ansible-core`

Just installing `sudo apt install ansible` had issues with using the community
based modules.

There is a `debug.yml` playbook that will ensure ansible is working and print
out the current OS distribution and version.

```sh
ansible-playbook debug.yml`
```

First install any requirements from ansible galaxy collections.

```sh
ansible-galaxy install -r requirements.yml`
```

The following command is idempotent and will ensure the current system is in
sync with the station config.

```sh
ansible-playbook --ask-become-pass station.yml`
```

## Repository layout

`station.yml` applies one role per concern:

- `base` – common CLI packages and tools
- `dotfiles` – clones and installs the dotfiles repositories
- `docker` – Docker Engine repository, package and group
- `fingerprint` – fingerprint reader authentication through PAM

Roles live under `roles/`.

## Fingerprint authentication

The `fingerprint` role installs `fprintd` and `libpam-fprintd`, then writes a
`pam-auth-update` profile at `/usr/share/pam-configs/fprintd`:

```text
[success=end default=ignore]  pam_fprintd.so max-tries=3 timeout=30
```

`max-tries=3` and `timeout=30` are the `pam_fprintd` defaults (the timeout
minimum is 10 seconds). The role enables the profile and regenerates the PAM
stack with `pam-auth-update`, rather than editing `/etc/pam.d/common-auth`
directly. Enrollment stays per user and manual:

```sh
fprintd-enroll
```

The profile is applied to every PAM service that includes `common-auth`, which
includes `sudo`, so the warning below still applies. It is the last role in
`station.yml` so the rest of the play can finish before fingerprint is
re-enabled.

> [!NOTE] COSMIC starts the PAM conversation when the session locks, so the
> fingerprint window can expire while the station sits unattended. The password
> prompt then handles the unlock. Waking from suspend resumes the same
> fingerprint attempt because `pam_fprintd` times the wait with a monotonic
> clock.

> [!WARNING] If fingerprint reader authentication is enabled you may experience
> ansible hanging when running commands. If this happens, disable fingerprint
> authentication temporarily with `sudo pam-auth-update --disable fprintd`
> and re-enable it later with `sudo pam-auth-update --enable fprintd`.
