<h1>
  OSI Model
</h1>
<h2>
  Introduction
</h2>
<p>
  The <strong>OSI</strong> model (Open System Interconnection Model) 
  is an essential model used in networking to provide a framework 
  dictating how all network devices will send, receive and 
  interpret data. It assigns different functions to different 
  networking devices within the OSI model, and how these device 
  interact to achieve the purpose of a network, which is to move 
  data from one host to another. There are seven layers of OSI model:
</p>
<ol>
  <li>
    Physical layer
  </li>
  <li>
    Data link
  </li>
  <li>
    Internet
  </li>
  <li>
    Transport
  </li>
  <li>
    Session
  </li>
  <li>
    Presentation
  </li>
  <li>
    Application
  </li>
</ol>
<p>
  At each of these layers, during data movement, there is a 
  specific process taking place where pieces of information are 
  added to or removed from this data. This addition of pieces of 
  information to the data happens when a host sends data, and it 
  is called <strong>encapsulation</strong>. The removal of pieces 
  of data is called <strong>de-encapsulation</strong>, and it 
  happens when a host receives data to process it. This room 
  expands on each of the seven layers of OSI model.
</p>
<h2>
  Layer 1 - Physical
</h2>
<p>
  This layer references the physical components of the hardware 
  used in networking and is the lowest layer. Devices use signals 
  to transfer data between each other in a binary number system. 
  Example devices that are considered to be layer 1 are ethernet 
  cables, or magnetic waves, repeaters all the platform devices 
  where the data in binary travels to get to the target host. 
</p>
<p>
  Data exists as bits in the perspective of this layer, meaning 
  it does not distinguish what bits are meant for what. The data 
  in this layer is the data that moves from one host or node to 
  another.
</p>
<h2>
  Layer2 - Data link
</h2>
<p>
  This layer focuses on the physical addressing of the 
  transmission. Physical addressing refers to the adding of MAC 
  addresses of the physical devices the data must move from, and 
  get to, in the process of transmission. Recall that MAC address 
  is burned on the <q>physical</q> hardware of the device from 
  the manufacture. MAC (Media Access Control) addresses are burned 
  on the NIC (Network Interface Card) of each computer and they 
  are unique for each device.
</p>
<p>
  When data is sent by a host, this layer gets data from layer 3, 
  and this data is called a <strong>packet</strong>. This layer 
  then adds the the MAC addresses on the packet received from layer 
  3. It is also this layer that is responsible to represent the 
  data in the format that is suitable for transmission. Lastly, 
  the purpose of this layer is to transmit data from one node to 
  another (Hop-to-hop).
</p>
<p>
  Example devices that fit in layer 2 are; NIC, switches, etc.
</p>
<h2>
  Layer 3 - Network
</h2>
<p>
  Routing and reassembly of data takes place on this layer. 
  Routing finds the most optimal path in which the data chunks 
  should be sent. Routing is done by Routers through the use of 
  routing tables, and routing protocols.
</p>
<p>
  Such protocols include, but not limited to, <strong>OSPF</strong> 
  (Open Shortest Path First), <strong>RIP</strong> (Routing 
  Information Protocol). Factors that decide what route is taken 
  are:
</p>
<ul>
  <li>
    What is the shortest path? I.e. has the least amount of devices 
    that the packet will travel across.
  </li>
  <li>
    What path is most reliable? I.e. have packets been lost in that 
    path before?
  </li>
  <li>
    What path has the fastest physical connection? I.e. one path 
    using copper connection (slower), another using fiber (fastest)
  </li>
</ul>
<p>
  This layer gets data from layer 4, and this data is called a 
  <strong>segment</strong>. Then this layer adds layer 3 information 
  to the data forming a data called a <strong>packet</strong>. From 
  the perspective of this layer, it only recognizes the the segment 
  as general data without any meaning to it. It only understands the 
  meaning of layer 3 after it has formed the packet.
</p>
<p>
  This layer is responsible for ensuring that the data moves from one 
  end (source) to the other end (destination), end-to-end. Everything 
  on this layer is dealt with using IP addresses. Example layer 3 
  devices include Routers.
</p>
