<h1>
  Level 0 -> 1
</h1>
<h3>
 Task:
</h3>
<p>
 Find the password for the next level in a specified file and directory
</p>
<h3>
  Objective:
</h3>
<p>
  Navigate through the directories and read files
</p>
<h3>
 Problem:
</h3>
<ol>
  <li>
    How to navigate through directories
  </li>
  <li>
    How to read a file
  </li>
</ol>
<h3>
  Solution:
</h3>
<ol>
  <li>
    <h4>
      Navigating through directories
    </h4>                   
  </li>
  <code>
    pwd     /** print working (or current) directory, find out which directory you are currently in */ 
  </code>
  <code>
    ls -alps
  </code>
  <p>
    "ls" command lists the contents in the current directory according to the used options (-alps in
    this case)
  </p>
  <code>
    cd ~
  </code>
  <p>
    <q>cd</q> means change directory, and the squiggle <q>~</q> refers to home directory. Hence, 
    the command means change to home directory
  </p>
  <code>
    cd ..
  </code>  
  <p>
    <q>..</q> means change to the parent directory of the current directory
  </p>
  <code>
    cd ./path/directoryName
  </code>
  <p>
    <q>./path/directoryName</q> means go to the directory <q>directoryName</q> following the path
    <q>/path</q> (this moves from the highest parent directory to the destination directory,
    "directoryName" in this case), starting from the current directory (./)
  </p>
  <li>
    <h4>
      Reading a file
    </h4>
  </li>
  <code>
    cat fileName
  </code>
  <p>
    <q>cat</q> command is used to read or preview the contents of a file. If you are in the 
    directory of a file you want to read, you simply type the filename as the argument of the
    "cat" command, otherwise the path of the file you want to read must be typed as the
    argument of the command.
  </p>
</ol>
<h4>Shell command solution</h4>
<code>
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  pwd
  ls -alps
  cat readme
</code>
<h4>Password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR</h4>
