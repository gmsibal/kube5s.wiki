This list the tools/application used in the journey

Tools - Version 

## Oracle Virtual Box - v7.0
  - download the virtualbox and install in your windows PC
---
## Vagrant - v2.3.4, with [Eric's vagrantfile](https://github.com/ericpiros/cka-training/blob/feature/vagrant_file/vagrant/advance_networking/Vagrantfile)
  - download the vagrant msi and install in your windows PC
  - create a folder and download the vagrantfile on that folder, file creates 1 jumpbox, 1 master, 2 nodes (node1 and node2)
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

## tmux (terminal multiplexer)  - v3.0a-2
  - to install tmux if not yet
    > sudo apt-get install tmux

  - `tmux` helpful shortcut 
  - take note that `prefix` is `ctrl+ b` 

    - create a new pane
      > tmux

    - create a horizontal pane
      > `prefix` + %

    - create a vertical pane
      >  `prefix` + "

    - shift to each panes pane
      >  `prefix` + q + 

      >  `prefix` + q + select number
      or 
      > `prefix` +  arrowkeys

    -  detach the pane
       >  `prefix` + d

    -  attach to sessions
       >  `tmux ls`  

       >  `tmux attach-session -t + target in previous output`  
     - kill the sessions
       >  `tmux kill-session -t + target in previous output`  
