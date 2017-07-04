Hello! This playbook enroll client to ipa domain and make changes to sssd.conf file. 
There are three roles: install ipa client, enroll host do domain and changes to sssd.conf file. 

The playbook expected to work on Ubuntu or RHEL systems.

### Before deploying

You probably don't wanna keep your user\pass in config and for sure you don't wanna have an admin account to do the host enrollment right? 

First of all, you need to create the user and the Role on the IPA server with two privileges: 

1) Create local user.

2) On the IPA server go to IPA Server -> Role Based Access Control. Click on Add and name it somehow. 

3) After that select this role and add to user tab the user you created on the first step.

4) Then select Privileges tab and add two types of privileges: Host Administrators and Host Enrollment.

After that would be great to hide all information about user\pass in vars.yml file. You can do it by vault: 

`ansible-vault encrypt vars.yml` - to encrypt the file

`ansible-vault decrypt vars.yml` - to decrypt

Also make sure that you type to the variables all needed information:

### Variables

`./group_vars/all.yml `

Here is domain and subdomain vars which will be included in ipa-client-install installation. 
Vars like `u_domain` will be used for sssd.conf changes. 

`./roles/package_install/vars`

Debian and RedHat packages are having different names.

`./roles/ipa-client/vars`

Here is username\pass vars. Should be salted by vault.


### Let's get started

Now when you fill up all variables you can start deploying your chosen host: 

`ansible-playbook installation.yml -i hosts --ask-vault-pass`

