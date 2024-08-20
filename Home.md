Welcome to the ansible-role-createuser wiki!

__disable_user.playbook__
```
---
- name: Create a new Linux user account
  hosts: localhost  # Replace with your actual target host or group
  remote_user: root

  tasks:
    - name: Add the robo user
      ansible.builtin.user:
        name: bitra
        shell: /sbin/nologin
        state: present
        create_home: false
        password: "!"  # Lock the password (disabled)
        comment: "bitra"
```

__create_user.playbook__

```
---
- name: Create a new Linux user account
  hosts: localhost  # Replace with your actual target host or group
  remote_user: root

  tasks:
    - name: Add the user
      ansible.builtin.user:
        name: bitra
        shell: /bin/bash
        state: present
        create_home: true
        password: "{{ 'hemanth' | password_hash('sha512') }}"  # Set the hashed password
        comment: "bitra"
```

__disable_user.playbook__
```
---
- name: Disable and remove a new Linux user account
  hosts: localhost  # Replace with your actual target host or group
  remote_user: root

  tasks:
    - name: Remove the user
      ansible.builtin.user:
        name: bitra
        state: absent
        remove: true

```