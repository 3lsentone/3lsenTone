<h1>
  Operating System Security
</h1>
<h2>
  Introduction
</h2>
<p>
  The operating system is the layer between the hardware and the programs that run in 
  the system. The programs cannot have direct access to the hardware, they run on top 
  of the operating system. The operating system allows these programs to have access 
  to the hardware according to specific rules.
</p>
<p>
  The operating systems also fires up the computer gadgets that are used on a day to 
  day basis. It is important that the operating systems are secured to prevent 
  unauthorized access to data and malicious intent. Three things that are concerned 
  when talking about operating system security are:
</p>
<ul>
  <li>
    Confidentiality: Ensure that secrete and private files and information are only 
    available to intended people.
  </li>
  <li>
    Integrity: No one can temper with the files stored on your computer or being 
    transferred over the network.
  </li>
  <li>
    Availability: The operating system and device is readily available for use at 
    any time of choice.
  </li>
</ul>
<p>
  This room will focus on three weaknesses targeted by malicious users:
</p>
<ul>
  <li>
    Weak authentication and weak passwords
  </li>
  <li>
    Weak file permissions
  </li>
  <li>
    Malicious programs
  </li>
</ul>
<h2>
  Weak Authentication and Weak Passwords
</h2>
<p>
  Authentication is proving your identity as a verified or recognized user in an 
  operating. Authentication can be done in the following ways:
</p>
<ul>
  <li>
    Password or pin code (what you know)
  </li>
  <li>
    Biometrics, e.g., fingerprint, facial-recognition, voice recognition (What you 
    are)
  </li>
  <li>
    Third-party, e.g., SMS, Email, calls (What you have)
  </li>
</ul>
<p>
  This room will focus on weak passwords or pins codes, which are referred to as 
  authentication codes that can be easily guessed by an adversary. These codes are 
  typically derived from keyboard patterns, dictionary words, personal information, 
  such as dates of birth, names of close people, e.t.c. Weak passwords and pin 
  codes can allow the adversary to attack, confidentiality, by allowing access to 
  private information to individuals not meant to access.
</p>
<h2>
  Weak File Permissions
</h2>
<p>
  Proper security demands the principle of least privilege. This means that files 
  must only be accessible to individuals that need them. Weak file permissions can 
  allow files to be accessible to individuals not intended. More over, they can 
  attack OS integrity by modifying files that they should not be able to edit.
  permissions to be altered
</p>
<h2>
  Malicious Pragrams
</h2>
<p>
  Depending on the type of malicious programs, these can attack confidentiality, 
  integrity, and availability. Programs like <q>Trojan Horse</q> give the 
  attacker access to the system, allowing the attacker to read and modify the 
  system files. Programs like ransomware attack the availability by incrypting 
  the user's files rendering them unreadable without knowing the encryption 
  password.
</p>
<h2>
  Weak Password Practical
</h2>
<p>
  This exercise focuses on showing the impact of a system being secured by a 
  weak password. This impact is portrayed by remotely connecting to persons 
  device suing <q>SSH</q> and guessing their password, using the most common 
  weak passwords. This task is done using Linux CLI. The following commands 
  will be used:
</p>
<code>
  ssh sammie@given_ip_address (then enter a guessed password)
  whoami (check the user currently logged in)
  ls /home (list home directory contents, also find other users that have accounts here)
  cat filename (read 'filename' file)
  su - usernametoswitchto
  history
</code>
