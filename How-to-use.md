There are some key files to point out:

```
KVMSetup.yml - This is a playbook to call the KVM_SETUP role to deploy KVM and packages needed to build environment
InitalizeSREnv.yml - Sets up Networking, creates and copies required files and setup XML files for VM deployment
Lab-Setup.yml - Combines KVM_SETUP and SR-Lab-Init roles
DestroyEnv.yml - Destroys and deletes all VMs, files created and all defined network bridges.  Reboots server when completed
```

In `~/group_vars/` directory there are two files where the ansible orchestration username is hardcoded.  Changes should be done at the following:
```
> all.yml
>>target_server_username
>>target_server should be changed to the server you targeted for this script to run on
----
> KVMHosts.yml
>>ansible_ssh_user
```

In `~/group_vars/SRHosts.yml` the variable `remote_user` should also be changed to your ansible orchestration username.  There are tasks that will pull this variable in when creating folders and copying information.

in `~/host_vars/` each router has their BoF address defined with the gateway {vsr_mgmt} and {vsr_mgmt_gw}. Be sure to modify those fields for your specific BoF configuration