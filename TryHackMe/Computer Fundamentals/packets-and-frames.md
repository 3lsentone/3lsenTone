<h1>
  Packets and Frames
</h1>
<h2>
  Introduction
</h2>
<p>
  Based on the OSI model, these are different concepts. A packet is 
  the data that is formed by layer 3 of the OSI model by combining 
  the data from layer 4 (this data is called a segment) and the 
  layer 3 information (which is IP addressing scheme). Together, 
  these are called a <strong>packet</strong>. A Frame on the other 
  hand is formed by layer 2, by combining layer 2 information (MAC 
  addressing scheme) with layer 3 data (packet).
</p>
<p>
  Packets are an efficient way of moving data across networking 
  devices. Data is sent in small pieces to reduce the chance of 
  bottlenecking across a network than when large data is sent at 
  once. E.g., When an image is loaded from a website, this image 
  is not sent as a whole to the computer at once, but in small 
  pieces where it is reconstructed when it reaches the computer to 
  form a final image.
</p>
<p>
  Packets have different structures depending on the type of a packet 
  that is being sent. A packet that is using IP (internet protocol) 
  will have a set of headers that contain additional information to 
  the data being sent across the network.
</p>
<table>
  <thead>
    <tr>
      <th>
        Header
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Time to Live
      </td>
      <td>
        This field sets an expiry time for the packet to not clog up 
        the network if it never manages to reach a host or escape!
      </td>
    </tr>
    <tr>
      <td>
        Checksum
      </td>
      <td>
        Provides integrity checking for protocols such as TCP/IP. If 
        any data is changed, this value will be different from what was 
        expected and therefore corrupt.
      </td>
    </tr>
    <tr>
      <td>
        Source Address
      </td>
      <td>
        The IP address of the source host <strong>from</strong> which the 
        packet is transmitted. This address IP address is also used in 
        case there is a response meant for the source host in the event 
        the source host issued a request.
      </td>
    </tr>
    <tr>
      <td>
        Destination Address
      </td>
      <td>
        The IP address of the host the packet is being <strong>sent 
          to</strong>.
      </td>
    </tr>
  </tbody>
</table>
<h3>
  TCP/IP (Three-way Handshake)
</h3>
<P>
  TCP/IP (Transmission Control Protocol/ Internet Protocol) consists of 
  three layers:
</P>
<ul>
  <li>
    Application
  </li>
  <li>
    Transport
  </li>
  <li>
    Internet
  </li>
  <li>
    Network interface
  </li>
</ul>
<p>
  Similar to the OSI model, pieces of information are added to each layer 
  of the TCP model as the piece of data (or packet) traverses through it. 
  This is called <strong>encapsulation</strong>, the inverse of this is 
  called <strong>decapsulation</strong>.
</p>
<p>
  One defining feature of TCP is that it is <strong>connection-based
  </strong>. This means that TCP must establish connection between both a 
  client and a server hosts <strong>before</strong> data is sent.
</p>
<p>
  Because of this, TCP guarantees that if data is sent, it will be received 
  on the other end. This process is called <strong>Three-way handshake
  </strong>.
</p>
<h3>
  Advantages and Disadvantages of TCP
</h3>
<table>
  <thead>
    <tr>
      Advantages
    </tr>
    <tr>
      Disadvantages
    </tr>
  </t
    head>
  <tbody>
    <tr>
      <td>
        Guarantees data integrity
      </td>
      <td>
        Requires reliable connection. When a small chunk of data 
        has not been sent, the entire chunk of data cannot be used 
        and must be re-sent.
      </td>
    </tr>
    <tr>
      <td>
        Capable of synchronizing two hosts to prevent each host from 
        being flooded with data in the wrong order.
      </td>
      <td>
        Slow connection can cause bottlenecking on another host when 
        the connection is reserved on the other host for too long.
      </td>
    </tr>
    <tr>
      <td>
        Performs or focuses on process reliability.
      </td>
      <td>
        Significantly slower than UDP because more work has to be done 
        by the devices that use this protocol.
      </td>
    </tr>
  </tbody>
</table>
<p>
  TCP packets contain various sections of information known as headers 
  that added from encapsulation:
</p>
<table>
  <thead>
    <tr>
      <th>
        Header
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Source Port
      </td>
      <td>
        This value is the port opened by the sender to send TCP packet from. 
        This value is chosen randomly (out of 0-65535 that are not currently 
        allocated for another service).
      </td>
    </tr>
    <tr>
      <td>
        Destination Port
      </td>
      <td>
        This value is the port number that an application or service is 
        running or accessible on, on the remote server host (the host 
        receiving data). E.g., Facebook application accessible on port 80 
        on a server. This value is not chosen randomly.
      </td>
    </tr>
    <tr>
      <td>
        Source IP
      </td>
      <td>
        The IP address of the client host or the host that is currently 
        sending a packet.
      </td>
    </tr>
    <tr>
      <td>
        Destination IP
      </td>
      <td>
        The IP address of the server host or the target host to receive the 
        packet that is being sent.
      </td>
    </tr>
    <tr>
      <td>
        Sequence Number
      </td>
      <td>
        A random number given to the first piece of data that is sent when 
        a connection has been established.
      </td>
    </tr>
    <tr>
      <td>
        Acknowledgement Number
      </td>
      <td>
        After a piece of data has been given a sequence number, the number 
        for the next piece of data will have that sequence number + 1.
      </td>
    </tr>
    <tr>
      <td>
        Checksum
      </td>
      <td>
        This value is what gives TCP integrity. A mathematical calculation is 
        made where the output is remembered. When the receiving host performs 
        the mathematical calculation, it must get a number that corresponds to 
        the first calculation, otherwise the data is corrupt.
      </td>
    </tr>
    <tr>
      <td>
        Data
      </td>
      <td>
        The bytes of a file that is being transmitted is stored in this header.
      </td>
    </tr>
    <tr>
      <td>
        Flag
      </td>
      <td>
        Determines how the data must be handled during each handshake process. 
        Specific flags determine specific behaviours.
      </td>
    </tr>
  </tbody>
</table>
<p>
  <strong>Three-way handshake</strong> refers the process used to establish a 
  connection between two devices. It communicates using special messages 
  tabulated  below;
</p>
<table>
  <thead>
    <tr>
      <td>
        Step
      </td>
      <td>
        Message
      </td>
      <td>
        Description
      </td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        1
      </td>
      <td>
        SYN
      </td>
      <td>
        The initial client sent by a client host during the handshake. 
        This packet is used to initiate a connection and synchronize the 
        two hosts together.
      </td>
    </tr>
    <tr>
      <td>
        2
      </td>
      <td>
        SYN/ACK
      </td>
      <td>
        The packet sent by the receiving host (server) to acknowledge the 
        synchronization attempt from the client.
      </td>
    </tr>
    <tr>
      <td>
        3
      </td>
      <td>
        ACK
      </td>
      <td>
        The acknowledgement message can be used by either the client or 
        server to acknowledge that a series of messages/packets have been 
        successfully received.
      </td>
    </tr>
    <tr>
      <td>
        4
      </td>
      <td>
        DATA
      </td>
      <td>
        Data/ files sent via DATA message
      </td>
    </tr>
    <tr>
      <td>
        5
      </td>
      <td>
        FIN
      </td>
      <td>
        This packet is used properly close the connection after it has been 
        complete.
      </td>
    </tr>
    <tr>
      <td>
        #
      </td>
      <td>
        RST
      </td>
      <td>
        This packet abruptly ends all communication. It is a last resort 
        indicating there was some problem during process.
      </td>
    </tr>
  </tbody>
</table>
<p>
  In normal terms, the three-way handshake between two hosts (Alice and Bob) 
  would look like this;
</p>
<ul>
  <li>
    Alice attempts to synchronize with Bob by sending the SYN message
  </li>
  <li>
    Bob receipts the SYN message from Alice and responds by acknowledging 
    the synchronization attempt using SYN/ACK message.
  </li>
  <li>
    If the synchronization is successful, then both these host would be 
    connected to each other. Any data/message that is shared successfully 
    between these hosts will be acknowledged by the receiving host using the 
    ACK message.
  </li>
</ul>
<p>
  Any sent data between the synchronized hosts is given a random number 
  sequence, and all the subsequent data sent will be given number sequences 
  derived from this initial one by adding on the preceeding number sequence 
  of the previous message. Both hosts must agree on the same number sequence 
  for data to be sent in the correct order. This order is agreed on during 
  these three steps of Three-way handshake:
</p>
<ol>
  <li>
    SYN - client: Here's my Initial Sequence Number (ISN) to 
    <strong>SYN</strong>chronise with (0)
  </li>
  <li>
    SYN/ACK - Server: Here's my Initial Sequence Number (ISN) to 
    <strong>SYN</strong>chronise with (5000), and I acknowledge your initial 
    number sequence (0)
  </li>
  <li>
    ACK - Client: I <strong>ACK</strong>knowledge your Initial Sequence Number 
    of (5000), here is some data that is my ISN+1 (0 + 1)
  </li>
</ol>
<p>
  This example is tabulated below:
</p>
<table>
  <thead>
    <tr>
      <th>
        Device (host)
      </th>
      <th>
        Initial Number Sequence (ISN)
      </th>
      <th>
        Final Number Sequence
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Client (sender)
      </td>
      <td>
        0
      </td>
      <td>
        0+1=1
      </td>
    </tr>
  <tbody>
    <tr>
      <td>
        Client (sender)
      </td>
      <td>
        1
      </td>
      <td>
        1+1=2
      </td>
    </tr>
  <tbody>
    <tr>
      <td>
        Client (sender)
      </td>
      <td>
        2
      </td>
      <td>
        2+1=3
      </td>
    </tr>
  </tbody>
</table>
<h3>
  TCP Closing a Connection:
</h3>
<p>
  TCP normally closes a connection once a host determines that the 
  other host has received all the data successfully. To initiate 
  closure of TCP connection, a host will send a <q>FIN</q> packet 
  to the other host. The other host will acknowledge this packet 
  and together with the acknowledgement also send a <q>FIN</q> 
  packet to notify the initial host of the intentions of closing the 
  connection. The initial host will also acknowledge the later <q>
    FIN</q> packet. At this point the connection will be closed.
</p>
