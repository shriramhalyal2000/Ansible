# Ansible playbooks with server configurations.

- no need to write bashscripts for install, update, maintain and destroy tools on servers with ssh and required perms.

- Ansible configuration syntax
  - It is a configuration as a code platform, that bypasses mannualy loggin in servers and mantaining tools version, update/upgrade, and removal or change.
  - setting up the configuratins as the need.

What was before Ansible?
 - s/w development had system admins who  managed server configurations and tools installed on them.
 - the tools were versioned and maintained by the admins over the period of time, and updated with mannually loggin in with remote tolles like winre, ssh on to the servers mannually and installed, updated and removed them.
 - this process is slow and overly complicated as it takes time and effort more along wiwth debugging problem with different os distributions.
 - so admins switched to scripts shell scripts but there were also ubnreliable as different distributions of linux had different package managerse apt, yum etc for centos, debian and ubuntu.
 - configuration management tool puppet, chef, salt and ansible
 - Apart from ansible all are agentic architecture which needs s/w installed on target servers, with profound compledx code/configuration syntax.
 - But ansibl eis agentless architecture which needs none of that. written in yaml and called playbooks.
 - Ansible architedcture:
   - control nodes and managed nodes.
     - machine where ansible installed: controlled node.
     - managed nodes : target nodes on which s/w tool are installed by control node.(any and all vms which need to have tools installed on them.)
       - managed node can be any kind of os/distribution. indiscriminant of os.
       - pre-requisite python installed on them.
  - started as configuration management, now its highly recomended automation platform, can also do provisioning.
  - used for CI/CD deployment

  - sudo apt install ansible -y

  -- passowrd less auth with ansible.
    - ansible Adhoc commands.
    - ansible inventory
    - understanding adhoc commands and usage.
    - understand adhoc comamnds and management tasks.
    - exploring power of adhoc commands for quick tasks.

    - passwordless authntication is key for automation , thought it required one time mannual intervention, but once set up it wont ask repeatedly.
      - ssh-copy-id -f "-o IdentityFile <PATH TO PEM FILE>" ubuntu@<INSTANCE-PUBLIC-IP> to set up passowrd less auth usin gpublic key of remote vm/instances
    - Ansible inventory:
      - to tell ansible its managed nodes, to which all vms it needs to monitor to install/configure tools, it needs check of its inventory.
      file.ini needs to be created to store vm with its ip, that can be used in ansible configuration files to use them as target nodes. and considering passwordless auth is set up for it so ansible can control them. 
      - /etc/ansible/hosts for default hosts for ansible.
  - ansible adhoc commands:
    - $ ansible -i inventory.ini -m ping all
      - pings all hosts within inventory files.
    - $ ansible -i inventory.ini -m shell -a "apt install openjdk" all
    - $ ansible -i inventory.ini -m ping app # db to ping specific set of servers with inventory configured.   
    - Reboot servers:
      - $ ansible -i inventory.ini -m shell -a "/sbin/reboot" -f 10 # to allow simultaneous nodes to have execute commands 
      ansible has a cap over 5
    - $ ansible -i inventory.ini -m ansible.builtin.copy -a "src=/directory/file dest=/dst/file" # to coyp files within the nodes ansible.builtin.copy
    - $ ansible -i inventory.ini -m ansible.builtin.file -a "src=/directory/file mode=0600" to set file permission using ansible.builtin.file.
    - $ ansible -i inventory.ini -m ansible.builtin.file -a "src=/directory.file mode=0400 owner=user group=group"
    - Check a package is present on servers
      -$ ansible -i inventory.ini -m ansible.builtin.yum -a "name=<package-name>.<version>  state=present"
    - check a server is present on server:
      - $ ansible -i inventory.ini -m ansible.builtin.service -a "name=httpd state=present"
    - ansible adhoc commands modules anre arguments with parameters.
      - ansible.builtin.
        - yum for RPM based OS - amzn linux(Redhat package Module)
          - name: <package-name:version>
          - state: <present/latest>
          - update_cache: <ye/no> refreshes cache
          - upgrade_cache: <yes/no> upgrades cache
          - update: <dist> updates distribution of package
        - apt debian based OS
        - package # OS independent
         // shares same prameters and arguments as yum
        - file
          - src: <source> of the file to be copied
          - dst: <destination> of the ffile to be copied on to
          - owner: < user> which os user of group should have acess 
          - group: <group name >
          - mode: 0755/0400/0644 file permission modes on which the file has to be set on the server
          - become_user: execute task as which user
          - state: directory if to create directory, or touch to create file

        - copy // shares same parameters and arguments as file module
        - service
          - name: name of the installed service that has to be started
          - state: <started/stopped/restarted> to start stop the service
        - user/group
          - name: name of the user/group to be created
          - password: password set to user
    
  - while consifguring the ini for ansible inventory, give ansible_ssh_private_key_file=<ABSOLUTE_FILE_PATH>, not ~, /home/<user-name>/directory.
   - ansible cant parse it if it cant read it
  
  - Ansible playbooks:
    -  Ansible playbooks is combined plays of each endividual plays to be executed by the ansible.
    - Ansible playbooks written in YAML files to be executed.
    - playbook starts with "---"  and "-" any indiavidual play to be defined with it.
    -  in the ansible playbook written in YAML format, 
      - define playbook name, hosts, execute as either using become, or remote_user
      - define tasks, the tasks have names, and ansible modules -m like ansible.builtin.apt, yum, service, copy and others,
        ans arguments win those modules like name, src dest become update_cache etc.
    - to execute playbook use cmd:
      $ ansible-playbook <hostname> -i inventory.yaml playbook.yaml -f <number of hosts> # max is set to 5, if there are more than 5 hjosts, to concurrently execute on all of them use that number   
    - ansible-playbook --check playbook.yaml # allows you to check playbook without actually executing the plabook
  - Ansible roles