andrewrothstein.sudoers
===========================
![Build Status](https://github.com/andrewrothstein/ansible-sudoers/actions/workflows/build.yml/badge.svg)

A role for allowing sudo usage sans password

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

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
