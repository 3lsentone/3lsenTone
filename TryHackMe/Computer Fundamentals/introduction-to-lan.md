<h1>
  Introduction To LAN Topologies
</h1>
<h2>
  Introduction
</h2>
<p>
  This room discusses three types of LAN topologies; start, bus, 
  and ring topologies. Networking devices will also be introduced 
  limited to switches and routers, with the intent to show their 
  purpose and function in the transfer of data in network communications. 
  The room further discusses subnetting, ARP, DHCP.
</p>
<h2>
  Network topologies
</h2>
<p>
  LAN stands for Local Area Network. Topology refers to the design, 
  layout of a network. 
</p>
<h3>
  Star topology
</h3>
<p>
  The main premise is that each individual host is connected a 
  central networking device such as a switch or hub.
</p>
<h4>
  Pros
</h4>
<ul>
  <li>
    Reliable in that if any connection failure of one host does 
    not affect the connection of other hosts on the network.
  </li>
  <li>
    Scalable in that adding hosts on the network only requires 
    that the hosts to be added be connected to the central 
    network device.
  </li>
</ul>
<h4>
  Cons
</h4>
<ul>
  <li>
    Costly due to more cabling used and dedicated networking 
    equipment required.
  </li>
  <li>
    While easy to increase the network, it leads to increased 
    maintenance demands
  </li>
  <li>
    When the central device fails, the network fails.
  </li>
</ul>
<h3>
  Bus topology
</h3>
<p>
  This type of connection relies on a single connection which 
  is know as the <q>backbone/ bus cable</q>. This backbone cable 
  could be thought to be a substitute of the central networking 
  device in the star topology. All communication data travels 
  along the same cable, and this introduces advantages and 
  disadvantages.
</p>
<h4>
  Advantages
</h4>
<ul>
  <li>
    Simple  and cost-effective design
  </li>
</ul>
<h4>
  Disadvantages
</h4>
<ul>
  <li>
    When all or many hosts request data simultaneously, the 
    backbone or bus cable is choked, and this is called 
    bottleneck, where data struggles to move with ease through 
    the bus cable.
  </li>
  <li>
    During bottleneck, the system can be very slow or crash
  </li>
  <li>
    Also during bottleneck troubleshooting gets difficult in 
    identifying which device is experiencing issues with all data 
    travelling along the same route.
  </li>
  <li>
    The backbone cable is a single point of failure.
  </li>
</ul>
<h3>
  Ring (token) topology
</h3>
<p>
  In this topology, hosts are directly connected to each other in a 
  sequence to form a closed ring-like loop to forward data. Data is
  sent across the loop until it reaches the destination, using other 
  devices along the loop to forward the data. Each intermediate 
  device that forwards data, only receive and forwards the data 
  meant to be forwarded and data forwarding occurs in one direction.
</p>
<h4>
  Advantages
</h4>
<ul>
  <li>
    Easy to troubleshoot due to single direction of data forwarding.
  </li>
  <li>
    Reduced reliance on cabling compared to counterparts.
  </li>
  <li>
    Less prone to bottleneck since rarely most data travels on the 
    same cable at a given time.
  </li>
</ul>
<h4>
  Disadvantages
</h4>
<ul>
  <li>
    No scalable
  </li>
  <li>
    Damage in a single cable shuts the whole network down.
  </li>
  <li>
    Not efficient way to transport data across a network.
  </li>
</ul>
<h2>
  Networking devices
</h2>
<p>
  These are devices used to form a functional network. Each device 
  has its own special purpose and function to achieve the goal of 
  a network.
</p>
<h3>
  Switches
</h3>
<p>
  A switch is a device that facilitates communication <strong>within
  </strong> a network. It is a layer 2 in the <strong>OSI</strong> 
  model. It implements what is called <q>hop-to-hop</q>, which is 
  forwarding data from one host to another within a network. It must 
  be noted that host refers to a device that has an IP address, and 
  that can send and receive data according to IP-V 4
</p>
<p>
  They are dedicated devices within a network that are designed to 
  aggregate multiple other devices such as computers, printers, or 
  any other networking-capable device using ethernet. These various 
  other devices plug into switch's port. Switches are usually used 
  in large networks where many devices connect to the network, since 
  they can connect a large number of devices by having ports of 4, 8, 
  16, 24, 32, and 64 for devices to plug into. Switches also learn 
  which device is connected to which port. They are basically a 
  combination of <a href=''_blank>hubs</a> and 
  <a href='' _blank>bridges</a>.
</p>
<h3>
  Routers
</h3>
<p>
  They are devices that facilitate communication <strong>between 
  networks</strong>. They connect networks and allow data to pass 
  through them from one network to another using routing table. 
  This is called routing. The routing table contains routs that a 
  switch has learned, it is basically a map of all network a router 
  knows about. A rout is a set of instructions a router has to 
  execute in order to forward data from itself to another network. 
  The routing table is filled with routers, though it usually starts 
  empty.
</p>
<h2>
  Subnetting
</h2>
<p>
  It is the splitting up of a network into smaller, miniature networks 
  within itself. It is analogous to slicing a cake for friends. There 
  is only a certain amount of cake to go around, but everyone wants a 
  piece. Subnetting is you deciding who gets what slice and reserving 
  such a slice of this metaphorical cake.
</p>
<p>
  For example, a business has three different departments; accounting, 
  finance, and human resource. The main business network is then split 
  into these departments, with each department having its dedicated 
  subnetwork, this is subnetting. It helps network administrators to 
  categorize and assign specific parts of a network to know where to 
  send the information for a specific destination host to receive the 
  sent information.
</p>
<p>
  Subnetting is achieved by splitting up the number of hosts that can 
  fit within the network, represented by a number called a subnet mask.
</p>
<p>
  For example, we have the IP address (32 bits divided into four groups 
  of 8 bits) 192.168.1.1, with each octet that could be anything from 0 
  to 255 (0- 255). The same with subnet mask, it is represented as a 
  number of four bytes (32 bits) each from 0-255. Subnetting uses IP 
  address in three different ways;
</p>
<ul>
  <li>
    Identify the network address
  </li>
  <li>
    Identify the host address
  </li>
  <li>
    Identify the default gateway
  </li>
</ul>
<p>
  Below, these three uses of IP address by subnetting are discussed in the 
  table.
</p>
<table>
  <thead>
    <tr>
      <th>
        Type Of Use
      </th>
      <th>
        Purpose
      </th>
      <th>
        Explanation
      </th>
      <th>
        Example
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Network Address
      </td>
      <td>
        This address identifies the start of the actual network and is 
        used to identify a network's existance
      </td>
      <td>
        For example, a device with the IP address of 192.168.1.100 will 
        be on the network identified by 192.168.1.0
      </td>
      <td>
        192.168.1.0
      </td>
    </tr>
    <tr>
      <td>
        Host Address
      </td>
      <td>
        IP address is used to identify a device on the subnetwork (subnet)
      </td>
      <td>
        For example, a device will have the network address of 192.168.1.1
      </td>
      <td>
        192.168.1.100
      </td>
    </tr>
    <tr>
      <td>
        Default Gateway
      </td>
      <td>
        The default gateway address is a special address assigned to a 
        device on the network that is capable of sending information to 
        another network.
      </td>
      <td>
        Any data that needs to go to a device that is not on the same 
        network address (subnetwork 192.168.1.0) will be sent to this 
        this device that acts as an access point to hosts within the 
        subnetwork.
      </td>
      <td>
        192.168.1.254 as .254
      </td>
    </tr>
  </tbody>
</table>
<p>
  Now in reference to the table default gateway, in a home network all 
  the devices are probably in the same subnet since it is unlikely that 
  the home network has more than 254 devices.
</p>
<h3>
  Benefits of subnetting
</h3>
<ul>
  <li>
    Efficiency
  </li>
  <li>
    Security
  </li>
  <li>
    Full control
  </li>
</ul>
<p>
  For security reasons, consider an example of a cafe' that has two 
  networks;
</p>
<ol>
  <li>
    One for employees, cash registers, and other devices for the facility
  </li>
  <li>
    One for the general public to use as a hotspot
  </li>
</ol>
<p>
  Subnetting allows you to separate these two use cases from each other 
  whilst having the benefits of a connection to larger networks such as 
  the internet.
</p>
<h2>
  ARP (Address Resolution Protocol)
</h2>
<p>
  A device capable of networking has two network identifiers; the MAC and 
  IP addresses. ARP is the technology that is responsible for such devices 
  to identify themselves on a network.
</p>
<p>
  ARP simply allows a device to associate its MAC with an IP on a network. 
  A device does not have a fixed IP address but it is assigned to it once 
  that device connects to the network. A MAC address on the other hand is 
  burned on the hardware of the device from production, it is a physical 
  identifier on the network.
</p>
<h3>
  How ARP works
</h3>
<p>
  Each networking device has a ledger to store information on, called 
  cache. This cache stores the identifiers of other devices on the network. 
  In order to map these two identifiers together (IP and MAC addresses), 
  ARP sends two types messages:
</p>
<ul>
  <li>
    ARP Request
  </li>
  <li>
    ARP reply
  </li>
</ul>
<p>
  <strong>ARP request</strong> is sent as a broadcast on the network to 
  other hosts asking, <q>What is the mac address that owns this IP address 
  "---.---.----.---"?</q>
</p>
<p>
  When the other devices receive the ARP request, they will only respond if 
  they have own the cited IP address on the request, and they will reply 
  with the requested mac address. Once the host that requested the mac 
  address receives the mac address, it populates the its cache mapping the 
  cited IP address to the response MAC address. All the mappings in the 
  cache are called maps.
</p>
<h2>
  DHCP
</h2>
<p>
  IP addresses can be assigned either manually by entering them physically 
  into a device, or automatically an most commonly by using <strong>DHCP
  </strong> (Dynamic Host Configuration Protocol) server. When a device 
  connects to a network, if it has not been manually assigned an IP address, 
  it sends out a request (DHCP Discover) to see if any DHCP servers are in 
  the network. The DHCP server them replies back with an IP address the 
  device could use (DHCP offer). The device then sends a reply confirming 
  it wants to use the offered IP address (DHCP Request), and then lastly, 
  the DHCP server sends a reply acknowledging this has been completed, and 
  the device can start using the IP Address (DHCP ACK).
</p>
