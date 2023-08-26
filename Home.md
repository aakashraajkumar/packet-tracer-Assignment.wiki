## Create a network with:
4 Routers

4 switches 

Minimum of 4 PCs. (1 per network) 

Configure Static routing

The output should be - All the systems from different networks should be able to communicate with each other.

1.Initially End devices such as Laptop and Pc's are connected through copper - straight through cable to the switches and routers to routers connected through serial DTE cable.

![PKT1](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/5d118b3f-0a08-4355-a2db-8fb0e8cb221c)

In the above image we have created small various subnetwork and they don't interact with each other by default network principle unless and until
they are configured in the way to do so.

As you can see the address mentioned next to each network is network address (192.168.1.0,192.168.2.0 and so on). The network address always ends with the zero by default and it also changes in somecases.

These address cannot be assigned to any individual system or PC. So we are assigning something new to the end devices.

![pkt2](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/ba615f8a-8fa3-4959-bd17-c233e138e41f)

![pkt3](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/821ad912-196f-46cd-bcf8-af83c1f3ddf3)

Subnet doesn't make use of Ip address as it uses MAC address for communication.

Now to enable the communication between two networks (eg: 192.168.1.0 to 192.168.2.0) two things have to be done.
1. Assigning default gateway to the end device.
2. As the router's function is to transmit the packets and to find fastest route for the transmission.

![pkt4](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/4a842bdd-f1d9-44c0-85a0-cb3895dfb391)

Default gateway is the point which the packet has to pass over to enter the new network.

![pkt5](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/4332ed2d-e97f-47ca-bc6c-c62250fa59e2)

As the router's function is also finding the efficient path, we have to configure the respective path.

![pkt6](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/b5c29000-83c9-4de2-99c2-a09b196bb940)

In the above screenshot we have three components.

1.network(it denotes the destination network ,where the packet supposed to reach)

2.mask (it is decided based on the no of ip address needed in one subnet).

3.Next hop(it also works like the default gateway but the only difference is, default gateway is the one by which packet gets out of the network and hop is something through which packet gets into the network.)

This enables the communication between the immediate neighboring network.
![pkt7](https://github.com/aakashraajkumar/packet-tracer-Assignment/assets/73184652/6bcda462-4341-4418-8912-4b3abd434326)


