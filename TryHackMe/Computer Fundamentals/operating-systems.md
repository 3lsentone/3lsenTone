<h1>
  The Operating System
</h1>
<h2>
  Introduction
</h2>
<p>
  When an electronic gadget is turned on, it just works. The music plays, internet connects, typing works, 
  everything works seamlessly. What makes all this possible?
</p>
<p>
  This room explores the invisible layer responsible for the operation of computers: the operating system 
  or OS. The intent is to develop an understanding of what an operating system actually is, to explain 
  it core duties, to identify common types of operating systems and their typical use cases, and 
  practice interacting with an OS to gather information.
</p>
<h2>
  What is an OS
</h2>
<p>
  It is the core software that coordinates everything happening on a computer. It sits between the user, 
  applications, and the system's physical hardware, acting as the invisible manager that keeps the entire 
  machine running as one unified system.
</p>
<h2>
  What does the operating system (OS) do?
</h2>
<h3>
  The analogy
</h3>
<p>
  Think of a computer as a busy airport, with all its components functioning together;
</p>
<ul>
  <li>
    <strong>Hardware (CPU, RAM, connected components): </strong>The runways, airplanes, fuel systems, 
    radar, and other physical infrastructure.
  </li>
  <li>
    <strong>Applications (Web browser, game launcher): </strong>Various airlines and their passengers, 
    all trying to take off, land, and request services.
  </li>
  <li>
    <strong>Operating system (Window, Linux, macOS): </strong>The entire traffic control system, 
    directing all of this activity. It schedules resources, manages traffic, resolves conflicts, and 
    ensures safety.
  </li>
</ul>
<p>
  OS provides an important job of coordination and structuring that makes modern computing possible. 
  Without OS, every application would individually need direct access to the RAM, CPU, ROM, or other 
  hardware components, and this would result in conflicts and crashing of the system.
</p>
<h3>
  How does the OS do what it does?
</h3>
<h4>
  System Privilege and Layers
</h4>
<p>
  Different parts of the system operate at different permission levels called privileges. Some can 
  communicate directly with the hardware while some like applications run in a safer, restricted 
  environment. This separation is intentional to prevent conflicts and security issues, among other 
  things.
</p>
<ol>
  <li>
    <strong>Kernel space :</strong>The privileged, locked-down core of the OS. This is where the 
    kernel, the part of the operating system that directly manages hardware and system resources, 
    runs. It has unrestricted access to the CPU, memory, storage, and all hardware components.
  </li>
  <li>
    <strong>User space: </strong>Where all the standard applications run. Directly restricted 
    from directly accessing the hardware components. When this space needs to carry out an 
    instruction, it must make a system call and request that the kernel act on its behalf.
  </li>
</ol>
<h4>Connecting the analogy</h4>
<p>
  The<strong> kernel space</strong> is like the control tower, a strictly secured area where 
  only trusted air-traffic controllers work. They alone can directly control the runways, radar, 
  and other hardware. <strong>Applications</strong> in the <strong>user space</strong> are like 
  airlines and passengers on the ground. They radio requests (system calls) to the tower, which 
  handles their requests safely. This separation keeps the OS reliable: one faulty app cannot 
  crash the whole system, just as no airline can operate safely without the control tower.
</p>
<h2>
  Duties of An OS
</h2>
<table>
  <thead>
    <tr>
      <th>
        OS Responsibiloity
      </th>
      <th>
        What the OS Does
      </th>
      <th>
        Example
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Process Management
      </td>
      <td>
        Creates, schedules, prioritizes, and terminates running programs. OS decides how much 
        CPU time each process gets, making multitasking seamless.
      </td>
      <td>
        Opening multiple apps, like your browser, music player, and social media, without computer 
        freezing.
      </td>
    </tr>
    <tr>
      <td>
        Memory Management
      </td>
      <td>
        Alloates RAM to processes, protects the app's memory from other processes, and reclaims 
        memory when apps are closed. When RAM runs low, OS uses virtual memory to keep the system 
        stable.
      </td>
      <td>
        Opening multiple apps at once, the OS allocates RAM to each one and keeps them isolated 
        so they do not interfere with each other.
      </td>
    </tr>
    <tr>
     <td>
       File System Management
     </td>
     <td>
       Organizes files into directories, handles naming, paths,permissions, metadata (name, size 
       type, timestamps)
     </td>
     <td>
       Creating a new folder, saving a photo, or setting file to 'read only'
     </td>
    </tr>
    <tr>
      <td>
        User Management
      </td>
      <td>
        Handles multiple user accounts, authentication, and permissions to determine who can 
        access what.
      </td>
      <td>
        Logging in with your password and keeping your files inaccessible to other accounts.
      </td>
    </tr>
    <tr>
      <td>
        Device Management
      </td>
      <td>
        Loads drivers and provides a universal interface (hardware abstraction layer), so apps 
        can say "print this" or "play this sound".
      </td>
      <td>
        Plugging in a new mouse, printer, of external hard drive and having it work immediately.
      </td>
    </tr>
  </tbody>
</table>
<h2>
  Practical
</h2>
<h3>
  Introduction
</h3>
<p>
  You friend intends to upgrade his laptop, he does not know much about computers, so he decides 
  to gift you his old laptop. Before you decide what to do with it, you decide to check the 
  device properties.
</p>
<p>
  This room uses a virtual machine to mimic the laptop gifted to you. To successfully complete 
  this challenge, you will need to setup the virtual environment by starting the Lab Machine, 
  ensuring you are equipped with the necessary tools and access to tackle the challenge.
</p>
<h2>
  Interacting with OS
</h2>
<p>
  Two ways; GUI <strong>(graphic user interface)</strong>, and CLI <strong>command-line interface</strong>
</p>
<h2>
  OS Landscape
</h2>
<table>
  <thead>
    <tr>
      <th>
        Operating System Type
      </th>
      <th>
        Primary Use Case
      </th>
      <th>
        Key Characteristics
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Desktop
      </td>
      <td>
        Personal computer, daily work, gaming, content creation
      </td>
      <td>
        Rich graphic interface, runs many apps at once, user-focused
      </td>
    </tr>
    <tr>
      <td>
        Server
      </td>
      <td>
        Web hosting, databases, cloud services, back-end
      </td>
      <td>
        Headless (no GUI), maximum uptime, multiple-user, remote access
      </td>
    </tr>
    <tr>
      <td>
        Mobile
      </td>
      <td>
        Smartphones and tablets
      </td>
      <td>
        Touch-based UI, power efficient, always connected, app sandboxing
      </td>
    </tr>
    <tr>
      <td>
        Embedded
      </td>
      <td>
        Appliances, cars, IoT devices, smart TVs, routers
      </td>
      <td>
        Tiny footprint, runs on limited hardware
      </td>
    </tr>
    <tr>
      <td>
        Virtual/ Cloud
      </td>
      <td>
        Lab machines, containers, cloud instances
      </td>
      <td>
        Lightweight, scalable, rapid deployment
      </td>
    </tr>
  </tbody>
</table>
<h2>
  Families of Operating Systems
</h2>
<h3>
  Desktop
</h3>
<ul>
  <li>
    <strong>Windows :</strong>Most widely used operating system on personal 
    computers
  </li>
  <li>
    <strong>macOS :</strong> Apple's desktop OS, known for its polished GUI 
    and integration with other Apple devices <i>Sonoma (14), Sequoia (15), 
    Tahoe (26)</i>     
  </li>
  <li>
    <strong>Linux: </strong>Not a single OS but a family of open-source 
    operating systems called distributions <i>Ubuntu, Debian, Fedora</i>
  </li>
</ul>
<h3>
  Server
</h3>
<ul>
  <li>
    <strong>Windows: </strong>Used in large networks, data centers, and 
    corporate environments
  </li>
  <li>
    <strong>Linux: </strong> The vast majority of servers, trusted for 
    reliability and open-source nature <i>Ubuntu Server, Debian, CentOS, 
      Red Hat</i>
  </li>
  <li>
    <strong>Unix: </strong>Large enterprises, finance, telecom, government 
    <i>IBM AIX, Oracle Solaris</i>
  </li>
</ul>
<h3>
  Mobile
</h3>
<ul>
  <li>
    <strong>Android :</strong>The most widely used mobile OS running on phones, 
    tablets, and smart devices
  </li>
  <li>
    <strong>iOS :</strong>Apple's mobile OS for iPhones, iPads, and other devices
  </li>
</ul>
<h3>
  Embedded and IoT Devices
</h3>
<ul>
  <li>
    <strong>Embedded Linux: </strong>Specialized OS built into devices with 
    dedicated functions <i>OpenWrt, Ubuntu Core, Yocto Project</i>
  </li>
  <li>
    <strong>Real-Time OS: </strong>Designed for apps where tasks need guaranteed 
    response times (aircraft controls) <i>FreeRTOS, VxWorks, QNX</i>
  </li>
</ul>
<h3>
  Virtual and Cloud
</h3>
<ul>
  <li>
    <strong>Cloud/VM :</strong>Massive data centers that host websites, apps, and 
    streaming services <i>Ubuntu LTS, Amazon Linux, Rocky Linux</i>
  </li>
  <li>
    <strong>Container-optimized :</strong>Lightweight alternatives to VMs that 
    package just the app and its dependencies <i>Alpine Linux, Bottlerocket AWS, 
    Flatcar Linux</i>
  </li>
</ul>
