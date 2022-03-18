Welcome to the ansible-role-gitconfig wiki!

How to execute gitconfig command.

```yaml
---
- hosts: localhost
  remote_user: root
  gather_facts: true
  roles:
    - hemanth22.gitconfig
  vars:
    gituseremail: githubemail
    gitusername: usrname
    gittoken: tokenhere
```