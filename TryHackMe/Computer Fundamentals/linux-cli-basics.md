<h1>
  Linux CLI Basics
</h1>
<h2>
  Introduction
</h2>
<p>
  Linux is everywhere. Before defending systems or investigating incidents, it is 
  imperative to know how to navigate the Linux OS using the <strong>command-line 
    interface (CLI)</strong>. This room explores the absolute basics of Linux CLI 
  with the intent to render understanding of what a terminal is, why it matters, 
  and it is used.
</p>
<h2>
  The Terminal?
</h2>
<p>
  It is a text-based interface for controlling a Linux system. Instead of using 
  graphic interface with icons, commands are used to tell the computer what to 
  do exactly.
</p>
<h3>
  Why cyber security professionals use the terminal?
</h3>
<ul>
  <li>
   It is faster than clicking around 
  </li>
  <li>
    It gives more control
  </li>
  <li>
    Many security tools run in the terminal
  </li>
</ul>
<h2>
  Using the terminal
</h2>
<p>
  This section makes use of an assessment to relay how the terminal is used. The 
  assessment brief is as follows;
</p>
<p>
  <q>
    Your supervisor left you few tasks in the document 'mission_brief.txt', 
    somewhere on the system. Do these tasks.
  </q>
</p>
<p>
  You need to find the assignment document first.
</p>
<h3>
  Step 1: Where are you in the terminal?
</h3>
<p>
  When opening the terminal, you might not know in which part of the system you 
  are currently in. To find out, use <q>pwd</q>. It stands for 'print working 
  directory', and it basically means 'show me the folder I am currently in'.
</p>
<h3>
 Step 2: What's around me?
</h3>
<p>
  When you want to know what is in the folder that you are currently in, you use 
  'ls'. This lists the contents in the current directory.
</p>
<p>
  Options of how the list should be displayed are available typed preceded by '-'. 
  The options include '-a' for also showing hidden files, '-l' for showing long 
  format of listing. The latter displays information such as dates, user 
  permissions, and size.
</p>
<h3>
  Step 3: Moving around
</h3>
<p>
  To walk through the file system, we use 'cd <directory>', e.g., 
    'cd documents' will move into documents directory from the current directory. 
    But this may return an error if the current directory does not contain a file 
    or directory that is called 'documents'.
</p>
<p>
  You can also use 'cd ..' to move from the current folder to its parent folder.
</p>
<h3>
  Step 4: Learn the power of 'find'
</h3>
<p>
  This is a built-in utility used to locate a files in a file system. The syntax 
  or synopsis is as follows:
</p>
<code>
  find <staring_point> -name <name_of_file>
</code>
<p>
  This is not the definite synopsis of find, a wide range of options is available 
  for more powerful use.
</p>
<h3>
  Step 5: Read the file
</h3>
<p>
  For reading a file 'cat <file_name>' is used.
</p>
<h3>
  Investigating the system
</h3>
<h4>
  Step 1: Who are you logged in as?
</h4>
<p>
  For this purpose 'whoami' is used to find out the user you are logged in as.
</p>
<h4>
  Step 2: What system are you using?
</h4>
<p>
  To see the details of the system; the version of the kernel, the operating 
  system, and architecture, use 'uname -a'. This gives a full line of the system 
  information, which is great for understanding the environment you are working 
  in
</p>
<h4>
  Step 3: Check disk and storage info.
</h4>
<p>
  For this purpose the command 'df' is used together with the option '-h'( df -h) 
  for the output to be displayed in human readable format.
</p>
