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
  3. The resulting data from adding layer 2 information on the 
  packet is called a <strong>frame</strong>. It is also this 
  layer that is responsible to represent the data in the format 
  that is suitable for transmission. Lastly, the purpose of this 
  layer is to transmit data from one node to another (Hop-to-hop).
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
<h2>
  Layer 4 - Transport
</h2>
<p>
  In the view of this layer, when data is shared between two hosts it 
  follows one of the two protocols that are decided based on several 
  factors;
</p>
<ul>
  <li>
    TCP (Transmission Control Protocol)
  </li>
  <li>
    UDP (User Datagram Protocol)
  </li>
</ul>
<h3>
  TCP (Transmission ontrol Protocol)
</h3>
<p>
  Protocol is designed for reliability and guarantee. It reserves a 
  constant connection between the hosts that share data for the amount 
  of time it takes for the data to be sent and received. TCP also 
  incorporates error checking in its design which is how TCP guarantees 
  that data sent from the small chunks in the session layer (layer 5) 
  has then been received and reassembled in the same order.
</p>
<table>
  <thead>
    <tr>
      <th>
        TCP Advantages
      </th>
      <th>
        TCP Disadvantages
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Guarantees the accuracy of data.
      </td>
      <td>
        Requires a reliable connection between the two hosts. If a 
        a small chunk of data is not received, then the rest of the 
        chunk of data will not be useable/used.
      </td>
    </tr>
    <tr>
      <td>
        Capable of synchronizing two hosts to prevent each other from 
        being flooded with data.
      </td>
      <td>
        A slow connection can bottleneck another host as the connection 
        will be reserved on the receiving computer the whole time.
      </td>
    </tr>
    <tr>
      <td>
        Performs a lot more processes for reliability.
      </td>
      <td>
        TCP is significantly slower than UDP because more work has to be 
        done by hosts using this protocol.
      </td>
    </tr>
  </tbody>
</table>
<h4>
  UTC appplication
</h4>
<ul>
  <li>
    File sharing
  </li>
  <li>
    Internet browsing
  </li>
  <li>
    Sending emails
  </li>
  <li>
    Services that require the data to be accurate and complete.
  </li>
</ul>
<h3>
  UDP (User Datagram Protocol)
</h3>
<p>
  Data sent by UDP is never confirmed to have reached the receiving 
  host. There is no synchronization between hosts sharing data.
</p>
<table>
  <thead>
    <tr>
      <th>
        UDP Advantages
      </th>
      <th>
        UDP Disadvantages
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Much faster than TCP.
      </td>
      <td>
        Does not care whether or not the data is received.
      </td>
    </tr>
    <tr>
      <td>
        Leaves the responsibility to the application layer, to 
        decide if there is any control over how quickly packets are 
        sent.
      </td>
      <td>
        It is flexible to software developers in this case.
      </td>
    </tr>
    <tr>
      <td>
        Does not reserve a continuous connection on a host as TCP.
      </td>
      <td>
        Unstable connection results into terrible experience to the 
        users.
      </td>
    </tr>
  </tbody>
</table>
<h4>
  UDP applications
</h4>
<ul>
  <li>
    Applicable where small pieces of data are being sent.
  </li>
  <li>
    Application examples include; DHCP and ARP protocols, and video 
    stream downloads where some parts of the video can be pixelated.
  </li>
</ul>
<h2>
  Layer 5 - Session
</h2>
<p>
  Once data has been correctly translated or formatted by the 
  presentation layer (layer 6), layer 5 will begin to create and 
  maintain the connection to the other host for which the data is 
  destined. When the connection has been established, a session is 
  created. Whilst the connection is active, so is the session.
</p>
<p>
  The session is also responsible for closing the connection if it has 
  not been active for a while or has been lost. The session can also 
  contain checkpoints, where if the data is lost, only the newest 
  pieces of data are required to be sent, saving bandwidth.
</p>
<p>
  Each session is unique, data cannot travel over different sessions, 
  but in fact, only across each session instead.
</p>
<h2>
  Layer 6 - Presentation
</h2>
<p>
  This is the layer in which standardization starts to taka place. 
  Regardless of the software/ application that generates data, the 
  data still needs to be treated the same way. This is the implication 
  of standardization.
</p>
<p>
  This layer translates the data to and from the application layer, 
  layer 7. The receiving computer will understand data sent to a 
  computer in one format, destined for another format, e.g., am email 
  sent to a user with different email client, but the email will still 
  be displayed the same.
</p>
<p>
  Security features occur at this layer, such as data encryption (like 
  HTTPS when visiting a secure site)
</p>
<h2>
  Application
</h2>
<p>
  Most familiar because this is the layer in which protocols and rules 
  are in place to determine how the user should interact with the data 
  sent or received.
</p>
<p>
  Here, a software application provides a friendly, GUI (graphic user 
  interface) for users to interact with the data sent or received. Other 
  protocols include; DNS (Domain Name System), which is how website 
  addresses are translated into IP addresses.
</p>
