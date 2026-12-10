<h1>
  Windows CLI Basics
</h1>
<h2>
  Introduction
</h2>
<p>
  The <strong>command prompt</strong> (often called CMD) is a text-based interface for 
  interacting with the Windows operating system. This section will focus on how to use 
  the windows cli (CMD), particularly on the commands that are used on the windows 
  operating system. The reason why the CDM is used by cyber security professionals is 
  similar to that for Linux CLI.
</p>
<h2>
  Using CMD
</h2>
<h3>
  Step 1: Where Am I?
</h3>
<p>
  'cd' is used to print the current working directory just like 'pwd' is used on Linux 
  CLI. 'cd' can also be used to change directories when used with an argument, 
  exactly as used in Linux CLI.
</p>
<h3>
  Step 2: What's around me?
</h3>
<p>
  'dir' lists the contents of the current directory. It lists down the files and 
  folders present in the current directory.
</p>
<p>
  'dir /a' is used to show also any hidden files in the directory of interest.
</p>
<h3>
  Step 3: Searching for a file
</h3>
<p>
  'dir /s filename' is used to search for 'filename' in the file system. The '/s' 
  tells Windows to search for the file from all the subfolders, starting from the 
  current folder.
</p>
<h3>
  Step 4: Reading the file
</h3>
<p>
  'type filename' reads and displays the file 'filename'
</p>
<h3>
  Investigating the system
</h3>
<h4>
  Step 1: Who am I?
</h4>
<p>
  'whoami' returns the user name of the accout currently logged in.
</p>
<h4>
  Step 2: What is the name of the computer?
</h4>
<p>
  'hostname' will display the name of the system in the terminal
</p>
<h4>
  Step 3: 
</h4>
<p>
  'systeminfo' prints a lot of information which includes the name of the computer;
  OS name, OS version, and system type
</p>
<h4>
  Step 4: How is the machine connected to the Network?
</h4>
<p>
  'ipconfig' shows machine network configuration, and you must look for 'IPv4 Address' 
  and a 'Default gateway'. This machine helps in understanding how the machine 
  connects
</p>
