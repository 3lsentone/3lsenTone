<h1>
  HTTP(S) in Details
</h1>
<h2>
  Introduction
</h2>
<P>
  HTTP (Hyper-Text Transfer Protocol) it is the set of rules used for 
  communicating with the web servers for the transmitting of webpage 
  data. whether it be HTML, Images, Videos, etc.
</P>
<p>
  HTTPS (Hyper-Text Transfer Protocol Secure) is the secure version 
  of HTTP. HTTPS data is encrypted so it not only stops people from 
  seeing the data you are receiving and sending, but also gives the 
  assurance that you are talking to the correct server, not something 
  imitating the correct server.
</p>
<h2>
  Requests and responses
</h2>
<p>
  When accessing a website, your browser sends requests to a web 
  server for assets such as HTML, Images, Videos, and downloads the 
  responses. Before that, you must tell the browser specifically how 
  and where to access these resources. This is where the URL will 
  help.
</p>
<h3>
  What is the <strong>URL (Uniform Resource Locatot)</strong>?
</h3>
<p>
  It is predominantly an instruction on how to access a resource in 
  the internet. Consider the format of a URL given below:
</p>
<code>
   http://user:password@tryhackme.com:80/view-room?id=1#task3
 </code>
<p>
  The URL has the following parts and their meaning as tabulated 
  below:
</p>
<table>
  <thead>
    <tr>
      <th>
        Part
      </th>
      <th>
        Example
      </th>
      <th>
        Purpose
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Scheme
      </td>
      <td>
        Can be anyone of the following; HTTP, HTTPS, FTP
      </td>
      <td>
        Instructs on what protocol to use for accessing the resources.
      </td>
    </tr>
    <tr>
      <td>
        User
      </td>
      <td>
        user:password
      </td>
      <td>
        For services that require authentication, you can put your 
        username and password on into the URL to log in.
      </td>
    </tr>
    <tr>
      <td>
        Host/Domain
      </td>
      <td>
        tryhackme.com
      </td>
      <td>
        The domain name or IP address of the server you want to access.
      </td>
    </tr>
    <tr>
      <td>
        Port
      </td>
      <td>
        80
      </td>
      <td>
        The port that you are going to connect to on the server you want 
        to access. Usually port 80 for HTTP, and 443 for HTTPS, but this 
        can be hosted on any port between 1-65535.
      </td>
    </tr>
    <tr>
      <td>
        Path
      </td>
      <td>
        view-room
      </td>
      <td>
        The file name or location of the storage you want to access.
      </td>
    </tr>
    <tr>
      <td>
        Query string
      </td>
      <td>
        ?id=1
      </td>
      <td>
        Extra bits of information that can be sent to the requested path, 
        E.g., /blog?<strong>?id=1</strong> would tell the blog path that 
        you wish to receive the blog article that has the <q>id</q> of 1.
      </td>
    </tr>
    <tr>
      <td>
        Fragment
      </td>
      <td>
        #task3
      </td>
      <td>
        It is a reference to a location on the actual page requested. 
        This is commonly used for pages with long content and can have a 
        certain part of the page directly linked to it, so it is 
        viewable to the user as soon as they access the page.
      </td>
    </tr>
  </tbody>
</table>
<h3>
  Making a request
</h3>
<p>
  It is possible to make a request to a web server just by one line; 
  <strong>GET/HTTP/1.1</strong>
</p>
<p>
  But for a much richer web experience, other data is needed. This other 
  data is sent in what is called headers. Headers contain extra 
  information to give to the web server you are communicating with.
</p>
<h3>
  Example request
</h3>
<code>
  GET/HTTP/1.1
  
  Host: tryhackme.com
  User-Agent: Mozilla/5.0 Firefox/86.0
  Reference: https://tryhackme.com/
  
</code>
<p>
  Let us break each line down.
</p>
<ul>
  <li>
    Line1 : The request is sending the GET method (an HTTP method), 
    request the home page with '/' and telling the web server to use 
    HTTP protocol version 1.1.
  </li>
  <li>
    Line 2: Tell the web server we want the website 'tryhackme.com'.
  </li>
  <li>
    Line 3: We tell the web server we are using Firefox version 87 
    browser.
  </li>
  <li>
    Line 4: We tell the web server that the web page that referred 
    us to this one is 'https://tryhackme.com'.
  </li>
  <li>
    Line 5: HTTP requests always end with a blank line to inform the 
    web server that  the request has finished.
  </li>
  <li></li>
</ul>
<h3>
  Example response
</h3>
<code>
  HTTP/1.1 200 OK

  Server: ngix/1.15.8
  Date: Fri, 09 April 2021 13:34:03 GMT
  Content-type: text/html
  Content-length: 98

  <html>
    <head>
      <title>
        TryHackMe
      </title>
    </head>
    <body>
      Welcome To TryHackMe.com
    </body>
  </html>
  
</code>
<p>
  Let us breakdown each line.
</p>
<ul>
  <li>
    Line 1: HTTP 1.1 is the version of the HTTP protocol the server 
    is using and then followed by the Status '200 OK' which tells us 
    that the request has completed successfully.
  </li>
  <li>
    Line 2: This tells us the web server software and version number.
  </li>
  <li>
    Line 3: The current date, time, and time zone of the web server.
  </li>
  <li>
    Line 4: The Content-Type header tells the client what sort of 
    information is going to be sent, such as HTML, images, videos, 
    pdf, XML, etc.
  </li>
  <li>
    Line 5: Content-Length header tells the client how long the 
    response is, this way we can confirm no data is missing.
  </li>
  <li>
    Line 6: HTTP response contains a blank line to confirm the end 
    of the HTTP response.
  </li>
  <li>
    Line 7-14: Information that has been requested, in this instance 
    the home page.
  </li>
</ul>
