## 1_createuser.yml
```yaml
---
- name: create user account
  hosts: localhost
  roles:
    - hemanth22.createuser
```

```shell
ansible-playbook 1_createuser.yml -e "usern=bitroidsupp"
ansible-playbook 1_createuser.yml -e "usern=bitroidprod"
ansible-playbook 1_createuser.yml -e "usern=bitroidrel"
```

## 2_createssh.yml

```yaml
---
- name: Ensure SSH directory and files exist
  hosts: localhost
  remote_user: "{{ usern }}"
  tasks:
    - name: Create SSH directory
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: directory
        mode: '0700'

    - name: Create empty known_hosts file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh/known_hosts"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'

    - name: Create empty authorized_keys file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh/authorized_keys"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'

    - name: Create empty .bashrc file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.bashrc"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'
```

```shell
ansible-playbook 2_createssh.yml -e "usern=bitroidsupp"
ansible-playbook 2_createssh.yml -e "usern=bitroidprod"
ansible-playbook 2_createssh.yml -e "usern=bitroidrel"
```

## 3_generatessh.yml

```yaml
---
- name: Generate SSH key declaratively using the user module
  hosts: localhost
  remote_user: "{{ usern }}"
  tasks:
    - name: Ensure the user's SSH key is present and configured correctly
      ansible.builtin.user:
        name: "{{ ansible_user | default(omit) }}" # Uses the current SSH user
        generate_ssh_key: true
        ssh_key_type: rsa
        ssh_key_bits: 2048
        ssh_key_file: .ssh/id_rsa
        ssh_key_passphrase: "" # Empty string for no passphrase
        state: present
      become: false # This task runs as the remote user, not root
```

```shell
ansible-playbook 3_generatessh.yml -e "usern=bitroidsupp"
ansible-playbook 3_generatessh.yml -e "usern=bitroidprod"
ansible-playbook 3_generatessh.yml -e "usern=bitroidrel"
```

## 4_vault_public.txt

```
cat /home/bitroidpss/.ssh/id_rsa.pub
ansible-vault create pss_ssh_key.yml
public_key: "ssh-rsa TestTestTestTes... bitroidpss@host"
```

## 5_