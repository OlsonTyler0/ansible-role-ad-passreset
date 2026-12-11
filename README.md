# Active Directory Mass Password Reset Ansible Role

[![lint](https://github.com/OlsonTyler0/ansible-role-ad-passreset/actions/workflows/lint.yml/badge.svg)](https://github.com/OlsonTyler0/ansible-role-ad-passreset/actions/workflows/lint.yml)

An Ansible role that resets the passwords of many Active Directory users in one run. It works in one of two modes:

- **Credlist mode:** you supply a file of `username,password` lines and each user gets exactly that password. Or, the role can generate new ones and just grab the username.
- **Generate mode:** you supply a list of usernames, the role generates a password for each one, saves them to a file on the controller, and then applies them.

## What it does to each user

For every user in the list, the role uses [`microsoft.ad.user`](https://docs.ansible.com/ansible/latest/collections/microsoft/ad/user_module.html) to:

- create the account if it doesn't exist
- set the password
- set `password_never_expires: true`
- allow the user to change their own password
- unlock the account if it's locked out


## Requirements

- Ansible 2.16 or later
- A Windows domain controller (Server 2016, 2019, 2022 or 2025) that Ansible can reach, usually over WinRM
- The `ActiveDirectory` PowerShell module on that domain controller
- The [`microsoft.ad`](https://galaxy.ansible.com/ui/repo/published/microsoft/ad/) collection on the controller
- An account allowed to create users and reset their passwords, such as a Domain Admin

## Installation

Add the role and its collection to your `requirements.yml`:

```yaml
roles:
  - name: olsontyler0.ad_passreset
    version: 1.0.0

collections:
  - name: microsoft.ad
```

Then install both:

```bash
ansible-galaxy install -r requirements.yml
```

## Role variables

| Variable | Default | Description |
|---|---|---|
| `pass_reset_credlist` | `files/example.credlist` | The input file. In credlist mode, one `username,password` per line. In generate mode, one username per line. The default is an example only. |
| `pass_reset_generate_passwords` | `false` | Set to `true` to generate passwords instead of reading them from the credlist. |
| `pass_reset_password_format` | `%w%w[!@#$%^&*]%d%d` | The layout of generated passwords. See [Password format](#password-format). |
| `pass_reset_wordlist` | `files/exwordlist.txt` | The words used to build generated passwords, one per line. The default is a short example list. |
| `pass_reset_generated_credlist` | `{{ playbook_dir }}/generated_credentials.txt` | Where generated credentials are saved on the controller. |

## Usage

All AD changes go to the domain, so target a single domain controller.

### Credlist mode

Create a file with one `username,password` per line:

```text
jane.doe,MacroAngel^23
john.smith,RiverLantern!58
```

- Usernames and passwords can't contain commas.
- Blank lines aren't allowed.
- Every line is checked before any password is changed. If a line is invalid, the role stops and reports the line number, without printing the line.

```yaml
- name: Reset AD passwords
  hosts: dc01
  gather_facts: false
  roles:
    - role: olsontyler0.ad_passreset
      vars:
        pass_reset_credlist: "{{ playbook_dir }}/users.credlist"
```

### Generate mode

Create a file with one username per line. If a line already has a password after a comma, it's ignored:

```text
jane.doe
john.smith,OldPassword1!
```

```yaml
- name: Reset AD passwords with generated passwords
  hosts: dc01
  gather_facts: false
  roles:
    - role: olsontyler0.ad_passreset
      vars:
        pass_reset_credlist: "{{ playbook_dir }}/users.txt"
        pass_reset_wordlist: "{{ playbook_dir }}/eff_large_wordlist.txt"
        pass_reset_generate_passwords: true
        # Optional: the default is "%w%w[!@#$%^&*]%d%d", e.g. WalrusSaffron^40
        pass_reset_password_format: "%w-%w-%d%d%d[!?#]"    # e.g. River-Lantern-528?
        # pass_reset_password_format: "%l.%l.%l%d%d"       # e.g. river.lantern.macro52
        # pass_reset_password_format: "%c%c%c%c%d%d%d%d[!@#]"  # e.g. QxTb8301@
```

The new credentials are written to `pass_reset_generated_credlist` (mode `0600`)


## Generated passwords

### Password format

`pass_reset_password_format` sets how each password is built. By default it's two capitalized words, one character from `!@#$%^&*` and two digits, for example `WalrusSaffron^40`.

| Token | Becomes | Example |
|---|---|---|
| `%w` | A capitalized word from the wordlist | `Walrus` |
| `%l` | A lowercase word from the wordlist | `walrus` |
| `%d` | A digit, 0–9 | `4` |
| `%c` | A letter, a–z or A–Z | `Q` |
| `[...]` | One character picked at random from inside the brackets | `[!?#]` gives `?` |
| `%%` | A literal `%` | `%` |
| Anything else | Itself | `-`, `.`, `!` |

Some examples:

| Format | Example password |
|---|---|
| `%w%w[!@#$%^&*]%d%d` (default) | `WalrusSaffron^40` |
| `%w-%l-%w%d` | `River-lantern-Macro7` |
| `%c%c%c%c%d%d%d%d[!?]` | `QxTb8301?` |
| `%w.%w.%d%d%d` | `Meteor.Trumpet.528` |

## Testing

Linting runs on every push and pull request via GitHub Actions (`ansible-lint`).

## License

See [LICENSE](LICENSE).

## Author

[OlsonTyler0](https://github.com/OlsonTyler0)
