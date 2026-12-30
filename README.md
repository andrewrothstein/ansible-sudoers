andrewrothstein.sudoers
===========================
![Build Status](https://github.com/andrewrothstein/ansible-sudoers/actions/workflows/build.yml/badge.svg)

Installs sudo and controls who can use it, with or without a password

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.sudoers
  src: https://github.com/andrewrothstein/ansible-sudoers.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-sudoers/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.sudoers
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

On Alpine and Arch Linux, `ansible.builtin.package` installs `sudo` with the
`community.general.apk` and `community.general.pacman` modules. These modules
are not part of ansible-core. The `ansible` community package includes them.
If you use ansible-core only, install the collection before you run the role:

    ansible-galaxy collection install community.general

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

By default, members of `wheel` and `sudo` can run anything as anyone without a password. Every file is checked with `visudo` before it is installed.

On EL 9 and newer, `sudo` fails in containers unless SSSD is taken out of PAM. The role does that only in containers, because on a server it would break SSSD logins. Set `sudoers_container_fixes` to `true` or `false` to decide yourself.

Session recording (`sudoreplay_enabled`) needs the original sudo. Ubuntu 25.10 and newer default to sudo-rs, which cannot record, so the role stops with an error there.

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.sudoers
```

Limiting who can do what:

```yml
- hosts: servers
  vars:
    sudoers_groups:
      - wheel
      - name: deployers
        commands:
          - /usr/bin/systemctl restart app
      - name: operators
        nopasswd: false
    sudoers_users:
      - alice
  roles:
    - andrewrothstein.sudoers
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
