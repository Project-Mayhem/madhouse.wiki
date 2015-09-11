## Git Setup
https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup

## Notes
Started from Vagrant project:
https://github.com/theasta/vagrant-nodejs-dev

cloned this to ~/dev/vagrant/

cloned this repo to ~/dev/project-mayhem/

~/dev/vagrant/vagrant-nodejs-dev/Vagrantfile mod:
config.vm.synced_folder "~/dev/project-mayhem/madhouse", "/srv/madhouse"

Use for example app....
http://www.raywenderlich.com/61078/write-simple-node-jsmongodb-web-service-ios-app

Further reference...
https://thinkster.io/mean-stack-tutorial/

## Dependencies

## Install vagrant

## Install the vagrant-salt plugin
vagrant plugin install vagrant-salt

## Config DNS (for Precise64 - ubuntu box)
### go interactive
%vagrant ssh
### edit the interfaces file 
%sudo /etc/network/interfaces
(add the following)

dns-nameservers <your host dns server>
 - find this out on the host - for instance, on centos, run nslookup google.com.  Note the IP Address of the DNS server used to supply the answer.

### restart the interface
%sudo ifdown eth1 && sudo ifup eth1

### restart the VM
%exit

%vagrant reload --provision