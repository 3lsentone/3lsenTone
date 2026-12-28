<h1>
  Port Forwarding
</h1>
<h2>
  Introduction
</h2>
<p>
  Port forwarding is an essential component in connecting applications 
  and services to the internet. Without it, applications and services 
  such as web servers are only available for devices directly connected 
  within the same network, this is called intranet. Intranet is the 
  connection of hosts within the same network that is isolated from 
  reach of other networks.
</p>
<p>
  For the intranet to be accessible by other foreign networks (using 
  internet), the administrator must implement port forwarding. By 
  implementing port forwarding, the administrator would be making the 
  intranet (private network) accessible to the internet hence available 
  to general public.
</p>
<p>
  Following this logic, it can be deduced that the internet is 
  basically the connection or interconnection of the intranets, and it 
  is achieved by port forwarding. Port forwarding opens specific ports. 
  It is similar to firewalls, however firewalls determine if traffic 
  can travel across these ports opened by port forwarding.
</p>
<p>
  <strong>Port forwarding is configured at the network router.</strong>
</p>
<h2>
  Firewall
</h2>
<p>
  A device within a network responsible for determining what traffic is 
  allowed to enter and exit a network. It can be thought of as a border 
  security for a network. A network administrator can configure a 
  firewall to <strong>permit</strong> or <strong>deny</strong> traffic 
  from entering or exiting a network based on a number of factors such 
  as:
</p>
<ul>
  <li>
    Where the traffic is coming from? (Has the firewall told to accept/
    deny traffic from a specific network?)
  </li>
  <li>
    Where is the traffic going to? (has the firewall been told to 
    accept/deny traffic destined to a specific network?)
  </li>
  <li>
    What port is the traffic for? (has the firewall been told to 
    accept/deny traffic destined for port 80 only?)
  </li>
  <li>
    What protocol is the traffic using? (has the firewall been told to 
    accept/deny traffic that is UDP, TCP or both?)
  </li>
</ul>
<p>
  Firewall come is different types. From dedicated pieces of hardware 
  (often found in large networks like businesses) that can handle a 
  magnitude of data to residential routers (like at your home!) or 
  software such as <q>Snort</q>. Firewall can be categorized into 2 -5 
  categories. Below are the two primary categories:
</p>
<table>
  <thead>
    <tr>
      <th>
        Firewall Category
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Stateful
      </td>
      <td>
        <p>
          This type uses the entire information from a connection; 
        rather than inspecting an individual packet, it determines the 
        behavior of a device <strong>based upon the entire connection
        </strong>.
        </p>
        <p>
          it consumes many resources in comparison to the stateless type 
          as the decision making is dynamic. E.g., the firewall could 
          allow the first parts of TCP handshake that will later fail.
        </p>
        <p>
          If a connection from a host is bad, it will block the entire 
          device.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        Stateless
      </td>
      <td>
        <p>
          Uses a static set of rules to determine whether or not 
          individual packets are acceptable or not. E.g., a device 
          sending a bad packet will not necessarily mean that the entire 
          device is then blocked.
        </p>
        <p>
          Uses much lesser resources than its counterpart, and is much 
          dumb. E.g., It is only effective as the rules that are defined 
          within it. If rule is not exactly matched, it is effectively 
          useless.
        </p>
        <p>
          They are great when receiving large amounts of traffic from a 
          set of hosts (such as a Distributed Denial-of Service attack 
          -DDOS) 
        </p>
      </td>
    </tr>
  </tbody>
</table>
<p>
  Firewalls operate on layer 3 and 4 of the OSI model.
</p>
<h2>
  VPN Basics
</h2>
<p>
  <strong>Virtual Private Network</strong> (VPN) is a technology that 
  allows hosts on separate networks to communicate securely by creating 
  a dedicated path between them over the internet. This path is called a 
  tunnel. Devices connected within this tunnel form their own private 
  network.
</p>
<p>
  E.g., Only devices within the same network can directly communicate 
  (intranet). However, a VPN allows two hosts from different networks to 
  be connected, and securely communicate <strong>(What about Port 
    forwarding?)</strong>. A VPN is connects two different networks 
  allowing devices within these different networks to directly 
  communicate through it, hence, the VPN forms a bigger network out of 
  the two networks.
</p>
<table>
  <thead>
    <tr>
      <th>
        Benefit
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Allows networks in different geographical locations to be 
        connected.
      </td>
      <td>
        E.g., A business with multiple offices across the country 
        would use resources like servers that are located at a 
        different remote location from some of the offices.
      </td>
    </tr>
    <tr>
      <td>
        Offers privacy.
      </td>
      <td>
        <p>
          VPN uses encryption to protect data. Therefore, it can 
          only be understood between the devices it was sent from 
          and destined for. This means that the data is not 
          vulnerable to <q>sniffing</q>.
        </p>
        <p>
          This encryption is useful in places with public WiFi, 
          where no encryption is provided by the network. VPN can 
          protect traffic from being viewed by other people.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        Offers anonymity.
      </td>
      <td>
        <p>
          Journalists and activists depend on VPNs to safely report 
          on global issues in a country where freedom of speech is 
          controlled.
        </p>
        <p>
          Usually, traffic can be viewed by your Internet Service 
          Provider (ISP) and other intermediaries, therefore, tracked.
        </p>
        <p>
          The level of anonymity provided by VPNs is as low as how 
          other devices on the network respect privacy. E.g., a VPN 
          that logs all your data/history is essentially the same as 
          not using a VPN in this regard.
        </p>
      </td>
    </tr>
  </tbody>
</table>
<h3>
  VPN practical example
</h3>
<p>
  TryHackMe uses VPNs to connect users to their (THM) vulnerable 
  machines without making these machines directly accessible on the 
  internet! This means:
</p>
<ul>
  <li>
    Users can securely interact with these machines
  </li>
  <li>
    Service providers such as ISPs don't think users attack other 
    machines on the internet (which could be against terms of services)
  </li>
  <li>
    The VPN provides security to THM as vulnerable machines are not 
    accessible using the internet
  </li>
</ul>
<p>
  Some of the VPN technologies are given on the table:
</p>
<table>
  <thead>
    <tr>
      <th>
        VPN Technology
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <thbody>
    <tr>
      <td>
        PPP
      </td>
      <td>
        <p>
          Used by PPTP (explained below) to allow for authentication 
          and provide encryption of data. VPNS work by using private 
          key and public certificate (similar to SSH). A private key 
          & certificate must match for there to be a connection.
        </p>
        <p>
          This technology is not capable of leaving the network by 
          itself(non-routable).
        </p>
      </td>
    </tr>
    <tr>
      <td>
        PPTP
      </td>
      <td>
        <p>
          <strong>Point-to-Point Tunneling Protocol</strong> allows the 
          data from PPP to travel and leave a network.
        </p>
        <p>
          Very easy to set up and is supported by most devices. It is,
          however, weakly encrypted in comparison to alternatives.
        </p>
      </td>
    </tr>
    <tr>
      <td>
        IPSec
      </td>
      <td>
        <strong>Internet Protocol Security</strong> encrypts data using 
        Internet Protocol (IP) framework. It is difficult to set up 
        compared to other alternatives, but it has strong encryption and 
        is supported by many devices.
      </td>
    </tr>
  </thbody>
</table>
<h2>
  LAN networking devices
</h2>
<p>
  These devices have been discussed in the ISO model room, they will be 
  further discussed to supplement information that otherwise was not 
  covered in the mentioned room.
</p>
<h3>
  Router
</h3>
<p>
  It connects different networks together and passes the data between 
  them. It does this by routing.
</p>
<p>
  Routing is the process of data travelling across networks. It 
  involves creating paths between networks so that this data can be 
  successfully delivered. Routers operate at layer 3 and 4 of the OSI 
  model, but for simplicity they are considered to operate at layer 3. 
  They often feature am interactive interface (such as a website or a 
  console) that allows an administrator to configure various rules as 
  port forwarding and firewalling.
</p>
<p>
  Routing is useful when devices are connected by many paths, meaning 
  there are a number of possible routing paths that could be used for 
  a single packet of data to reach its destination from a source. 
  Routing determines the best path for the packet in such cases based 
  on factors that include:
</p>
<ul>
  <li>
    What is the shortest path? (How many devices will the data go 
    through?)
  </li>
  <li>
    What is the most reliable path? (Is there history of lost data?)
  </li>
  <li>
    What is the optimal connection? (is the cable copper or fiber?)
  </li>
</ul>
<h3>
  Switch
</h3>
<p>
  A device responsible for providing a means of connecting to 
  multiple host/devices. They facilitate communication in a network. 
  Can operate on both layer 2 and 3 of the OSI model. But for 
  simplicity they are regarded as layer 2 devices.
</p>
<p>
  A technology can be used on a switch to virutually split it up 
  into groups of smaller switch ports. This technology is called 
  <strong>VLAN</strong> Virtual Local Network Area. E.g., different 
  departments in a company could be allocated their respective 
  networks from the split.
</p>
