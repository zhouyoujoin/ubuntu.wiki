# Introduction

Sometimes I want to simulate the netboot with qemu, using localhost as DHCP&TFTP server.

# Step1: create iface 'tap0' for communication between localhost and qemu virtual machine.

    sudo apt-get install uml-utilities
    sudo tunctl -t tap0 -u root
    sudo ifconfig tap0 192.168.1.2 netmask 255.255.255.0

# Step2: configure DHCP service

    # install dhcp server if neccessary.
    sudo apt-get install isc-dhcp-server
    # configure "/etc/default/isc-dhcp-server"
     