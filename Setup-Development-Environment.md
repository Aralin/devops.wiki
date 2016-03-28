# Setup of Development Environment

Legend:
* :# - Run in root shell or add 'sudo' to start of line
* :$ - Run as user
* :% - Run on host operating system
* -- - Comment

## Install Ubuntu 64-bit Server in VMWare Image:

1) Download: http://cdimage.ubuntu.com/ubuntu-server/daily/current/xenial-server-amd64.iso

2) VMWare:   New -> Install from disc or image -> Select xenial-server-amd64.iso -> Enter account info

3) Add fixed-address for virtual machine in dhcpd configuration - this is how to do it on Mac OS X / VMWare Fusion

    :% sudo vim /Library/Preferences/VMware\ Fusion/vmnet8/dhcpd.conf
    host ubus {
        hardware ethernet 00:0C:29:XX:XX:XX;
        fixed-address 192.168.225.129;
        option domain-name-servers 192.168.225.2 8.8.8.8;
    }

## DEVOPS Ubuntu Server Image Changelog:

0) Install VMWare Tools

    :# apt-get install open-vm-tools
    -- :# vmhgfs-fuse .host:/ /mnt/hgfs

1) Install editor

    :# apt-get install vim

2) Graphics: 1600x1200 = 796/798/799 ; 1280x1024 = 775/794/795 ; 1024x768 = 773/791/792

    :# vim /etc/default/grub:
    GRUB_CMDLINE_LINUX_DEFAULT="splash vga=792"
    #GRUB_GFXMODE=1600x1200x16
    :# update-grub2

3) Enable Mouse

    :# apt-get install gpm

4) Change hostname to ubus

    :# vim /etc/hosts
    127.0.1.1   ubus
    :# hostnamectl set-hostname ubus

5) Install SSHD - avoid python3 install through recommended packages

    :# apt-get install openssh-server --no-install-recommends

6) Install Docker

    :# apt-get install --no-install-recommends docker.io docker-registry

    :# systemctl enable docker
    :# systemctl start docker
    :# adduser devops docker

7) Snapshot VM

    :# shutdown -h now

## QW Development Changelog

0) Install Git

    :# apt-get install --no-install-recommends git

1) Install Postgresql Client

    :# apt-get install --no-install-recommends postgresql-client

2) Install DBD driver for PERL

    :# apt-get install --no-install-recommends libdbd-pg-perl

3) Pull sources from github

    -- :$ git clone ssh://git@github.com:Aralin/devops.git
    :$ git clone https://github.com/Aralin/devops.git

4) Start a database

    ;$ docker pull postgres
    :$ docker run --name qw-postgres -e POSTGRES_PASSWORD=postgres -d postgres
    :$ PG_CONTAINER_IP=$(docker inspect -f '{{ .NetworkSettings.IPAddress }}' qw-postgres)
    :$ QW_DB=qw:question@${PG_CONTAINER_IP}:5432/qw

5) Create the database

    :$ cd ~/devops/qw/db/pg
    :$ PGPASSWORD=postgres psql -h $PG_CONTAINER_IP -p 5432 -d postgres -U postgres create.sql

6) Test database connection

    :$ alias qw ~/devops/qw/bin/qw.pl
    :$ qw db now

7) Create application schema

    :$ qw db create

8) Test command

    :$ qw test Hello World
