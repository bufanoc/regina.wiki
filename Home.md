# Regina
Is a network virtualization platform with a web ui; based on Open Virtual Network (OVN), providing multi-tenant support with administration through a web interface. The platform will manage virtual networks using Open vSwitch (OVS) or another open-source virtual switch. It integrates with KVM and XCP-NG/Xen Orchestra hypervisors to provide fine-grained control over virtual machines (VMs) and their networks.

The primary goal is to offer dynamic network management for tenants, support advanced features such as Load Balancers as a Service (LBaaS), VPN as a Service (VPNaaS), Virtual Tunnel Endpoints (VTEPs), and Floating IPs with SNAT (Source Network Address Translation).

# Key Components:
## Backend (OVN and Open vSwitch integration):

* OVN-based virtual network orchestration: OVN (Open Virtual Network) manages logical network constructs such as logical switches, routers, and load balancers.
* Open vSwitch (OVS) for handling switching/routing: OVS handles packet forwarding, switching, routing, and tunneling between virtual network components.
* Multi-tenant support for isolated networks: Each tenant gets isolated networks, routers, and firewalls, ensuring tenant isolation.


