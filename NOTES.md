## Git
git config --global user.email "liching.chien@gmail.com"
git config --global user.name "April Chien"

## Prepare Environment
```
source ~/venv/azure/bin/activate
export ANSIBLE_CONFIG=$(pwd)/ansible.cfg
. .env
```

## List Static Inventory
```
ansible-inventory --list --yaml
ansible-inventory --list --yaml | more
```

## Ping Linux Host
```
ansible -m ping all
ansible -m ping --limit has_attached_disks all
ansible -m ping --limit azure_rm_linux all
```

## Read file content using ad-hoc ansible command
```
ansible -m ansible.builtin.command -a "cat /tmp/ip.txt" all
```

## Run Ansible variables Playbook
```
ansible-playbook ansible-vars.yml
ansible-playbook ansible-vars.yml --check
ansible-playbook ansible-vars.yml --limit has_attached_disks