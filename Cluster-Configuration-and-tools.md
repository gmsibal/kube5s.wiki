This list the tools/application used in the journey

Tools - Version 

* Oracle Virtual Box - v7.0
  - download the virtualbox and install in your windows PC
---
* Vagrant - v2.3.4, with [Eric's vagrantfile](https://github.com/ericpiros/cka-training/blob/feature/vagrant_file/vagrant/advance_networking/Vagrantfile), which creates 1 jumpbox, 1 master, 2 nodes (node1 and node2)
  - download the vagrant msi and install in your windows PC
  - create a folder and download the vagrantfile on that folder
  - start vagrant boxes
    > vagrant up jumpbox

    > vagrant up master

    > vagrant up node1 node2 
  - login to jumpbox
    > vagrant ssh jumpbox

    defaults to password as vagrant

  - halt vagrant boxes to retain configuration
    > vagrant halt jumpbox 

    > vagrant halt master node1 node2 

    or just 
    > vagrant halt
  - completely destroy the configuration 
    > vagrant destroy jumpbox  master node1 node2 
---

* tmux (terminal multiplexer)  - v3.0a-2
  - to install tmux if not yet
    > sudo apt-get install tmux

  - `tmux` helpful shortcut 
  - take note that `prefix` is `ctrl+ b` 