<h1>
  DNS in Details
</h1>
<h2>
  Introduction
</h2>
<p>
  DNS <strong>Domain Name System</strong> provides a simple way to use 
  a human readable formatted alias instead of of IP address to connect 
  to a host on the internet.
</p>
<h2>
  Domain hierarchy
</h2>
<p>
  The domain system has a hierarchy as follows;
</p>
<ol>
  <li>
    Root doamin (.)
  </li>
  <li>
    Top-level domain (.edu, .com, .gov, .mil, .org, etc.)
  </li>
  <li>
    Second-level domain (facebook, NASA, Google, MIT, TryHackMe, etc.)
  </li>
</ol>
<h3>
  Top-level domain (TLD)
</h3>
<p>
  It is the most righthand part of a domain name, for instance the 
  <strong>.com</strong> in the google.com URL. There are two types of 
  TLD, gTLD (Generic Top-level comain), and ccTLD (country code top level 
  domain). Historically , gTLD was meant to show the purpose of the 
  domain name to the user, e.g., <q>.org</q> for organization, 
    <q>.gov</q> for government, <q>.edu</q> for education, etc. On the 
    other hand, ccTLD was used for geographical purposes, e.g., 
  <q>.ca</q> was for sites based in Canada, <q>.uk</q> for sites based 
  in the UK, and so on.
</p>
<h3>
  Second-level domain
</h3>
<p>
  Take <strong>tryhackme.com</strong> for an example, the <q>.com</q> is 
  the TLD, and <q>tryhackme</q> is the second-level domain. When a domain 
  name is registered, the second-domain level is limited to 63 characters 
  + TLD, and can only have a-z0-9 and hyphens (cannot start or end with 
  hyphens or have consecutive hyphens).
</p>
<h3>
  Subdomain
</h3>
<p>
  The subdomain sits at the left-hand side of the second-level domain in 
  the domain name cluster. In the term <strong>admin.tryhackme.com</strong>, 
  the term <q>admin</q>, it the subdomain and is separated by a period (.) 
  from the second-level domain. The subdomain name can be anything within 
  the restriction of having at most 63 characters and those characters can 
  only be a-z0-9 with hyphens (not start or end with hyphens nor have 
  consecutive hyphens). To extend the characters of a subdomain, more than 
  one subdomains could be created on their names used as a single subdomain 
  by joining them with a period, e.g, manager (subdomain 1), admin (subdomain 
  2), combined to form a single subdomain would be 
  <strong>manager.admin.tryhackme.com</strong>. However, when combined, the 
  subdomain characters may not exceed 253.
</p>
<h2>
  Record Types
</h2>
<p>
  DNS is not just for websites, multiple types of DNS record types exist, and 
  some are discussed below.
</p>
<h3>
  A Record
</h3>
<p>
  These records resolve IPv4 addresses, e.g., 104.26.10.229
</p>
<h3>
  AAAA Record
</h3>
<p>
  These records resolve IPv6 addresses, e.g., 2606:4700:20::681a:be5
</p>
<h3>
  CNAME Record
</h3>
<p>
  These records resolve other domain names, e.g., TrHackMe's online shop has 
  a subdomain name <strong>store.tryhackme.com</strong> which returns a CNAME 
  record <strong>shops.shopify.com</strong>. Another DNS request would then be 
  made to <strong>shops.shopify.com</strong>. to work out the IP address.
</p>
<h3>
  MX Record
</h3>
<p>
  These records resolve the addresses of the servers that handle the email for 
  the domain you are querying, e.g., an MX record response for <strong>
    trhackme.com</strong> would look something like <strong>
      altl.aspmx.l.google.com</strong>. These records also come with a priority 
  flag. This flag tells the client in which order to try the servers, this is 
  perfect for if the main server goes down and email needs to be sent to a 
  backup server.
</p>
<h3>
  TXT Record
</h3>
<p>
  They are free text fields where any text-based data can be stored. Common uses 
  include listing servers that have authority to send an email on behalf of the 
  domain (this type can help battle against spam and spoofed email). They can also 
  be used to verify ownership of the domain name when signing up for a third party 
  services. Here are some examples:
</p>
<ul>
  <li>
    _acme-challenge.example.com TXT "token_value_here"
  </li>
  <li>
    @ TXT "v=spf1 ip4:192.0.2.0/24 include:_spf.google.com include:amazones.com ~all"
  </li>
  <li>
    _dmarc.example.com TXT "v=DMARC1; p=reject; run=mailto:dmarc-reports@example.com; 
    adkim=s; aspf=s; pct=100"
  </li>
  <li>
    @ TXT "MS=ms12345678"
  </li>
</ul>
