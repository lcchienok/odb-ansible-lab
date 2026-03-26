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
ansible-inventory -i inventory.yml --list --yaml
```

## Ping Linux Host
```
ansible -i inventory.yml -m ping all
```