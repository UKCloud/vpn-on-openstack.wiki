# VPN Endpoint on OpenStack
This repository contains a sample HEAT template and instructions for deploying a VM into your OpenStack project to function as a VPN end-point, allowing secure connections to be made to other projects, vCloud Director VDCs, or back to your own infrastructure in-house.

***
These instructions make use of a pfSense Firewall Appliance to provide the IPSEC VPN endpoint. UKCloud provide an image for the pfSense Appliance in the public catalog, however you are welcome to upload your own image if you prefer. These are the steps we used to prepare the public pfSense Appliance image on our Cloud Native Infrastructure.

* [Preparing the pfSense Image](https://github.com/UKCloud/vpn-on-openstack/wiki/Prepare-the-Image)

***
## [Pre-Requisite Infrastructure](https://github.com/UKCloud/vpn-on-openstack/wiki/Network-Infrastructure-Requirements)
This example configuration assumes that you have already deployed certain resources in your project:

 * A router connected to the 'internet' external network.
 * A network / subnet with an interface added to the router.
 * At least one linux VM running OpenSSH deployed on the subnet, having a floating IP address associated with it.
 * An ssh client on your local desktop that is capable of connecting to the linux VM in your project, and can setup an SSH tunnel over the connection.

If you have not already deployed any resources in your project, have a [look here](https://github.com/UKCloud/vpn-on-openstack/wiki/Network-Infrastructure-Requirements) for an example on how to get started.

## The VPN Stack
The pfSense appliance assumes that it will have at least 2 NICs attached to it, one attached to the WAN and one or more attached to internal networks. To fit this into an existing infrastructure deployed in your project, and to avoid any nasty routing loops, the HEAT template will create a new WAN network along with an interface on your existing router. This will provide the WAN interface for pfSense and will have a floating IP address associated with it for the internet-facing end-point of the VPN tunnel.
![Network Architecture](https://github.com/UKCloud/vpn-on-openstack/raw/master/images/pfSense-Architecture.png)
The LAN interface of the pfSense appliance will attach to your existing internal network. Both WAN and LAN interfaces in the pfSense appliance image in the public catalog are configured for DHCP. This will allow the instance to seamlessly configure against your existing infrastructure.

### Preparing Your Configuration

Clone or take a copy of this repository. You will need to update the `properties.yaml` file to suit your deployed infrastructure. If you used the `infrastructure.yaml` HEAT template in this repository to build your core infrastructure, the properties will look similar to below:
```
parameters:
  key_name: jumpbox_key
  pfsense_flavor: t1.tiny
  router: InternetGW
  internal_network: Internal
  internal_address: 192.168.1.254
  internal_net_cidr: 192.168.1.0/24
  remote_net_cidr: 10.1.1.0/24
```
where 'InternetGW' is the name of your router, 'Internal' is the name of your existing network, and internal_address is the address on your existing network that will be assigned to the LAN nic on the appliance.

_**Note that this HEAT template assumes that your VPN tunnel is only connecting to a single remote network. If you need to route to multiple remote networks, after completing the deployment you will need to follow a few more configuration steps.**_

### Launching The Stack
Using the OpenStack CLI tools, the stack can be launched by running:
```
openstack stack create --enable-rollback -t pfsense.yaml -e properties.yaml --wait VPNStack
```
The stack can also be launch through the Horizon Web UI by selecting the pfsense.yaml and properties.yaml files appropriately when prompted.
![Network Architecture](https://github.com/UKCloud/vpn-on-openstack/raw/master/images/deploy-vpn-template.png)

## Further Configuration
Once the HEAT template has finished deploying your vpn stack, you will need to connect to the pfSense appliance in order to configure the IPSEC Tunnel. While some configuration can be performed through the OpenStack console, or an SSH connection to the appliance, most configuration is via it's web UI. The pfSense UI only listens on it's LAN interface, so it cannot be used directly via the internet-facing floating IP address on it's WAN interface.

Connecting to the pfSense UI requires using SSH port forwarding to tunnel a connection through the jumpbox server connected to the internal network, onto the LAN interface of the pfSense appliance. With a command line ssh client, you would typically run:
```
ssh -i ~/.ssh/jumpbox.pem -l jumpboxuser -L 80:192.168.1.254:80 <jumpbox floating IP address>
```
where `192.168.1.254` is the address allocated to the LAN interface of the appliance. If you are using a windows desktop, you may want to try [using PuTTY for the SSH port forwarding](https://github.com/UKCloud/vpn-on-openstack/wiki/Port-forwarding-in-putty).