## Homebrew (OS X package manager)
If you don't have [Homebrew](http://brew.sh/) or any other Mac OS X package manager:
- Install:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
```
---

## Virtualbox
If you don't have [Virtualbox](https://www.virtualbox.org/wiki/Downloads) it can be installed using Homebrew
- Open **Terminal** and execute:
```
brew cask install virtualbox
```
---

## Vagrant
[Vagrant](https://www.vagrantup.com/) is a DevOps tool that enables developers to stand-up & provision virtual machines with extreme ease. All you need is a `Vagrantfile` that describes the virtual machine (e.g. Guest OS, virtual CPUs, virtual RAM, what packages must be installed when the virtual machine is online ...etc) and `vagrant` will take care of the rest for you.

Vagrant installation can be done with Homebrew
- Open **Terminal** and execute:
```
brew cask install vagrant
```
- In **Terminal**, you should now have `vagrant` command-line utility available. Type `vagrant` or `vagrant version` to confirm.

### Launching the Vagrant Virtual Machine
```
vagrant plugin install vagrant-vbguest
vagrant up
```
- Depending on your hardware, this process may take 10 minutes to complete. Once complete, connect to the virtual machine:
```
vagrant ssh
```

If, after you SSH, you notice that
```
aws configure
```
has no output, you may need to run
```
vagrant provision
```
---
## Resources:
- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Vagrant: https://www.vagrantup.com/
- Ruby Environment Manager (`rbenv`): https://github.com/rbenv/rbenv
- AWS CLI: https://aws.amazon.com/cli/
- [Linux File System permissions for secret keys](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)