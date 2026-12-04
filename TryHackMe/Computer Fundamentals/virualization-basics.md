<h1>
  Objective
</h1>
<ul>
  <li>
  Understand how companies optimize the computer components to reduce costs and build flexible, scalable systems that power 
  the modern internet through a concept called <strong>virtualization</strong>.
  </li>
  <li>
    Understand why managing applications on individual physical server is inefficient.
  </li>
  <li>
    Learn how virtualization addresses hardware utilization and scalability changes.
  </li>
  <li>
    Understand the components of a lab machine.
  </li>
  <li>
    Learn how containers have further optimization hardware utilization for applications.
  </li>
</ul>
<h2>
  Introduction
</h2>
<p>
  It would be very expensive and inefficient for each device to have its own software or each website its own physical server, 
  virtualization was created to solve this problem. The concept of virtualization is explored in this room.
</p>
<h3>
  Virtualization Overview
</h3>
<p>
  Initial IT rule of thumb said "One server = One application"
</p>
<p>
  This meant the following:
</p>
<ul>
  <li>
    Each machine had a single clear purpose
  </li>
  <li>
    With each service added by an organization, the respective machine was also added to host the new service to be added.
  </li>
  <li>
    One job per box improved reliability.
  </li>
  <li>
    High cost due to multiple servers each serving a different purpose
  </li>
  <li>
    High energy and maintenance cost due to multiplied machines.
  </li>
  <li>
    Low utilization of each server since each application typically uses about 5-20% of its capacity, wasting CPU, memory
    and storage resources
  </li>
  <li>
    Slow deployment since setting up of a new server could take days or weeks.
  </li>
  <li>
    Hard to scale. If an application needed more resources, often a new server would need to be purchased.
  </li>
</ul>
<h3>
  Virtualization Solution
</h3>
<p>
  Virtualization introduced an idea of multiple applications sharing the same physical server safely using a layer called 
  <strong>hypervisor</strong> as a reference between lab machines and allow each virtual computer to act independently 
  like a physical computer.
</p>
<h4>
  Virtualization building analogy
</h4>
<h5>
  Scenario 1
</h5>
<p>
  Imagine a person living in a 10-floor building alone
</p>
<ul>
  <li>
    He uses only one floor but maintains the whole building; electricity, cleaning, water, and security.
  </li>
  <li>
    Most of the building is empty and wasted.
  </li>
  <li>
    Its expensive, inefficient, and unnecessary for his needs.
  </li>
</ul>
<h4>
  Scenario 2
</h4>
<p>
  The same building introduced in scenario 1 is now separated into <strong>separate apartments</strong>
</p>
<ul>
  <li>
    Each apartment has its own door, walls, kitchen, and privacy.
  </li>
  <li>
    Different people can live independently without bothering each other.
  </li>
  <li>
    They all share the building's main structure; electricity, water, elevator, making it <strong>cheaper 
    and more efficient</strong> for everyone.
  </li>
</ul>
<p>
  <strong>This is virtualization</strong>;
</p>
<ul>
  <li>
    Building = physical server
  </li>
  <li>
    The apartments = lab machines
  </li>
  <li>
    The tenants = applications or operating systems
  </li>
  <li>
    The building manager = the hypervisor ( the software that safely divides the physical server)
  </li>
</ul>
<p>
  Each virtual computer, known as a Lab Machine (VM), <strong>acts as an independent system</strong> with 
  its own operating system, apps, and settings, even though they all share the same physical hardware.
</p>
<p>
  The hypervisor also manages the resources for each lab machine.
</p>
<h2>
  Virtualization Components
</h2>
<h3>
  Hypervisor
</h3>
<p>
  The core technology behind virtualization. It creates and manages lab machines. It also does the following;
</p>
<ul>
  <li>
    Divide a physical computer into multiple virtual ones.
  </li>
  <li>
    Gives each lab machine its own share of CPU, memory, and storage.
  </li>
  <li>
    Keeps everything isolated and safe.
  </li>
  <li>
    Manages the lifecycle of lab machines (start, stop, pause, clone, delete).
  </li>
</ul>
<p>
  Has two types of implementation, with each having its own specific scenario, from home lab to large data centers;
</p>
<ul>
  <li>
    <strong>Type 1:</strong> hypervisor runs directly on the physical hardware, making them fast, efficient, and 
    ideal for servers and professional environments.
  </li>
  <li>
    <strong>Type 2:</strong> hypervisor runs within an existing operating system, making them easier to install and 
    sideal for learning, tesing, or small setups.
  </li>
</ul>
<p>
  The following table shows the use cases of the hypervisor and the category of that use case;
</p>
<table>
  <thead>
    <tr>
      <th>
        Use Case
      </th>
      <th>
        Type 1
      </th>
      <th>
        Type 2
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Test Malicious Files
      </td>
      <td></td>
      <td>
        X
      </td>
    </tr>
    <tr>
      <td>
        Production Server
      </td>
      <td>
        X
      </td>
      <td></td>
    </tr>
    <tr>
      <td>
        Database Server
      </td>
      <td>
        X
      </td>
      <td></td>
    </tr>
    <tr>
      <td>
        Software Testing
      </td>
      <td></td>
      <td>
        X
      </td>
    </tr>
    <tr>
      <td>Kali Linux</td>
      <td></td>
      <td>
        X
      </td>
    </tr>
    <tr>
      <td>
        Data Center
      </td>
      <td>
        X
      </td>
      <td></td>
    </tr>
  </tbody>
</table>
<p>
  When using virtualization to test for malicious files, care should be taken to ensure that the host machine does not 
  become infected by the malware being tested in the guest machine. One way is to use different operating systems for 
  the guest and host machines, or to isolate the guest machine so that it does not communicate with the host.
</p>
<h3>
  Lab Machines (The Apartments)
</h3>
<p>
  A Lab Machine is a virtual computer created by the hypervisor. It behaves like a real machine.
</p>
<ul>
  <li>
    It has virtual CPU, RAM, storage, and network.
  </li>
  <li>
    It can run any operating system.
  </li>
  <li>
    It is completely isolated from other VMs
  </li>
</ul>
<p>
  VMs could be deployed into your machine using Oracle VirtualBox or VMware Workstation in order to use a different 
  operating system than the native hardware operating system, and also to use isolated lab machine be able to test 
  malicious files without your real computer being infected.
</p>
<h3>
  Containers (The rooms inside the apartment)
</h3>
<p>
  A kernel is a part of the operating system that operates with the hardware and manages resources such as memory 
  and running programs. A container is a lightweight, isolated environment that runs a single application and all 
  necessary components to support it. Instead of bringing a whole operating system, a container borrows the core 
  of the existing system running on the kernel.
</p>
<p>
  Because containers share the kernel, they start quickly and use fewer resources than full lab machines. 
  Containers must match the host's type, e.g., a windows container runs on a windows host (machine)
</p>
<ul>
  <li>
    They package the application and its dependencies (libraries, tools, versions)
  </li>
  <li>
    They share the operating system, so they start almost instantly.
  </li>
  <li>
    They remain isolated from each other, they do not affect each other.
  </li>
  <li>
    They can run consistently on any computer, making them perfect for development, testing, and scalable deployments.
  </li>
</ul>
<p>
  The easiest way to deploy  container in a VM is to use Docker
</p>
