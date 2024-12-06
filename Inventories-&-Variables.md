# Inventories & Variables | Ansible

Ansible is very flexible with how you apply variables to groups or devices. This is the approach that has worked best of me, after much trail and error with alternatives.

Seperate vars from inheretence structure, Inventories provide our groups and inheretence, while group and host vars directories provide variables to that structure. Keeping these seperat will make things easier to troubleshoot when something isn't working.


## Inventory folder

Use inventory folder

```
project/inventory/inventory-prod.yml
project/inventory/inventory-test.yml
```

Add folder to ansible.cfg

```
inventory       = ./inventory/
```

> Note: if there is overlap between inventories, you must load them specificaly on command line, `--limit` command seems to apply **AFTER** flattening all the variables, this means you can pick up var configruration that doesn't match the limit, because it was applied to the host from another group, before the filtering occurred.

## Inventory files

All hirecical layout is managed in the inventory. Split out configurations that shouldn't be loaded together, `--limit` is not always reliable as per above.

**inventory/inventory-prod.yml**
```
all:
    hosts:
        host-one:
        host-two:
        host-three:
        host-four:
    children:
        production:
            hosts:
                localhost:
            children:
                prod-site1:
                    hosts:
                        host-one:
                        host-two:
                prod-site2:
                    hosts:
                        host-three:
                        host-four:
```
                      

## Group_vars

I have had hard to pinpoint issues with varibles applying to the wrong hosts, when trying to combine folders and vars files. So I recommend going with a completely flat structure only containing `group_name.yml` files with the vars in them. The group inheretence will be managed only by the inventory.

```
project/group_vars/all.yml
project/group_vars/production.yml
project/group_vars/prod-site1.yml
project/group_vars/prod-site2.yml
project/group_vars/test.yml
```

## Host_vars

Variable precendence follows the more specific the configuration. This means that host_vars will override all group variables. They should only be used in the case that no other device would share the same variable configuration, we don't want to have to update multiple places to apply a singe change, this will lead to missed configuration and errors.

```
project/host_vars/localhost.yml
project/host_vars/host-one.yml
project/host_vars/host-two.yml
project/host_vars/host-two.yml
project/host_vars/host-two.yml
```

Most of the time, this wont be needed, maybe with the exception of the `localhost.yml` which needs to be defined to save headaches in some usecases.

**project/host_vars/localhost.yml**
```
ansible_connection: local
ansible_python_interpreter: "{{ansible_playbook_python}}"
```