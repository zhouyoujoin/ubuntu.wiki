# Introduction

Sometimes I want to simulate the netboot with qemu, using localhost as DHCP&TFTP server.

# Step1: create iface 'tap0' for communication between localhost and qemu virtual machine.

    sudo apt-get install uml-utilities
    sudo tunctl -t tap0 -u root
    sudo ifconfig tap0 192.168.1.2 netmask 255.255.255.0

# Step2: configure DHCP service

    # install dhcp server if neccessary.
    sudo apt-get install isc-dhcp-server
    
    # vim '/etc/default/isc-dhcp-server', using 'tap0' for service ethernet
    INTERFACES=tap0

    # configure the subnet for dhcp server in file "/etc/dhcp/dhcpd.conf", here is an example
    subnet 192.168.1.0 net mask 255.255.255.0 {
    range 192.168.1.2 192.168.1.254;
    option routers 192.168.1.2;
    option broadcast-address 192.168.1.255;
    option domain-name-servers 192.168.1.2;
    filename "pxelinux.0";
    allow booting;
    allow booth;
    }

    # start dhcp service
    sudo /etc/init.d/isc-dhcpd-server restart
        
# Step3: configure TFTP service

    # install tftp server if neccessary.
    sudo apt-get install tftpd-hpa
    sudo apt-get install tftp-hpa
    sudo apt-get install inetutils-inetd

    # modify "/etc/default/tftpd-hpa", 
    RUN_DAEMON="yes"
    OPTION="-l -s /var/lib/tftpboot"
    
    # modify "/etc/inetd.conf"
    tftp dgram udp wait root /usr/sbin/in.tftpd /usr/sbin/in.tftpd -s /var/lib/tftpboot

    # start tftp service
    sudo /etc/init.d/tftpd restart

# Step4: prepare netboot files and boot qemu from network

    # copy the netboot files from canonical CD
    sudo cp -rf /cdrom/install/netboot/* /var/lib/tftpboot

    # booting qemu from tap0, the '-vnc x.x.x.x:0' is the localhost's ip for vnc connect, it's optional 
    qemu-system-x86_64 -m 1024 -boot n -net nic,vlan=1 -net tap,vlan=1,ifname=tap0,script=/bin/true -vnic x.x.x.x:0
   
    Remark: we can using command 'sudo apt-get install qemu qemu-kvm libvirt-bin' to install qemu.
 