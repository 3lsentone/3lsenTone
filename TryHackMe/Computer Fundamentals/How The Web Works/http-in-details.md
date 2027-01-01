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
<h2>
  HTTP Methods
</h2>
<p>
  These methods are a way for the client to show their intended 
  action when making an HTTP request. Most common HTTP methods are 
  discussed below.
</p>
<ul>
  <li>
    GET Request: It gets information from a web server.
  </li>
  <li>
    POST Request: It submits data to the web server and potentially 
    creating new records.
  </li>
  <li>
    PUT Request:  Used for submitting data to a web server and to 
    update information.
  </li>
  <li>
    DELETE Request: Deletes information and records from a server.
  </li>
</ul>
<h2>
  HTTP status codes
</h2>
<p>
  When a HTTP server responds, the first line always contains a status 
  code informing the client of the outcome of their request and also 
  potentially how to handle it. These status codes can be broken into 
  5 ranges:
</p>
<table>
  <thead>
    <tr>
      <th>
        Range
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <strong>100-199 - Information Response</strong>
      </td>
      <td>
        These tell the client that the first part of their request is 
        accepted and they should continue sending the rest of their 
        request. These codes are somewhat deprecated.
      </td>
    </tr>
    <tr>
      <td>        
        <strong>200-299 - Success</strong>
      </td>
      <td>
        This range tells the client their request was successful.
      </td>
    </tr>
    <tr>
      <td>        
        <strong>300-399 - Redirection</strong>
      </td>
      <td>
        These redirect the client's request to another source. This 
        can be either to a different page or different website.
      </td>
    </tr>
    <tr>
      <td>        
        <strong>400-499 - Client Errors</strong>
      </td>
      <td>
        Inform the client that there was an error with their request.
      </td>
    </tr>
    <tr>
      <td>        
        <strong>500-599 - Server Errors</strong>
      </td>
      <td>
        These are reserved for errors happening on the server-side and 
        usually indicate quite a major problem with the server handling 
        the request.
      </td>
    </tr>
  </tbody>
</table>
<h3>
  Common HTTP status codes
</h3>
<table>
  <thead>
    <tr>
      <th>
        Status Code
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        200 - OK
      </td>
      <td>
        The request was completed successfully.
      </td>
    </tr>
    <tr>
      <td>
        201 - Created
      </td>
      <td>
        A resource has been created successfully (e.g., a new user)
      </td>
    </tr>
    <tr>
      <td>
        301 - Moved Permanantely
      </td>
      <td>
        Redirects the client's browser to a new webpage or tells the search 
        engine that the webpage has moved somewhere else and to look there 
        instead.
      </td>
    </tr>
    <tr>
      <td>
        302 - Found
      </td>
      <td>
        This resembles code 301, but based on its name, and it is temporal 
        it can change in future.
      </td>
    </tr>
    <tr>
      <td>
        400 - Bad Request
      </td>
      <td>
        Tells the browser that something was either wrong or missing in the 
        request. Can also be used if the web server resource that is being 
        requested expected a certain parameter that the client did not send.
      </td>
    </tr>
    <tr>
      <td>
        401 - Not Authorized
      </td>
      <td>
        Tells the client that the resources they are requesting, they are 
        currently not allowed to view them. Most common with user accounts 
        that are not logged in yet.
      </td>
    </tr>
    <tr>
      <td>
        403 - Forbidden
      </td>
      <td>
        You do not have permission to view this resource whether logged in 
        or not.
      </td>
    </tr>
    <tr>
      <td>
        404 - Not Found
      </td>
      <td>
        The page/ resource you requested does not exist.
      </td>
    </tr>
    <tr>
      <td>
        405 - Method Not Allowed
      </td>
      <td>
        The resource does not allow this method request, e.g., a get method 
        sent to the resource /create-account when it is expecting POST 
        request instead.
      </td>
    </tr>
    <tr>
      <td>
        500 - Internet Service Error
      </td>
      <td>
        The server has encountered some kind of error with your request that 
        it does not know how to handle it properly.
      </td>
    </tr>
    <tr>
      <td>
        503 - Service Unavailable
      </td>
      <td>
        Server cannot handle your request as it is either overloaded or down 
        for maintenance.
      </td>
    </tr>
  </tbody>
</table>
<h2>
  Headers
</h2>
<p>
  They are optional additional bits of data sent to the web server when making 
  a request. Without them, it is commonly difficult to view a website properly.
</p>
<h3>
  Common request headers
</h3>
<p>
  These headers are sent from client host to the server host.
</p>
<ul>
  <li>
    <strong>Host:</strong> Some web servers host multiple websites so by 
    providing the host headers you can tell it which one you require, otherwise 
    you will just receive the default website for the server.
  </li>
  <li>
    <strong>User-Agent:</strong> This is your browser software and its version 
    number, telling the webserver helps it format the website properly for your 
    browser and also some elements of HTML, JavaScript and CSS are only available 
    in certain browsers.
  </li>
  <li>
    <strong>Content-Length:</strong> When sending data to the web server such as 
    in a form, the content length tells the web server how much data to expect in 
    the web request. This way the web server can ensure it is not missing any data.
  </li>
  <li>
    <strong>Accept-Encoding:</strong> Tells the web server what types of 
    compression methods the browser supports so the data can be made smaller for 
    transmitting over the internet.
  </li>
  <li>
    <strong>Cookie:</strong> Data sent to the webserver to help it remember your 
    information.
  </li>
</ul>
<h3>
  Common response headers
</h3>
<p>
  These are headers that are returned to the client from the server after a request.
</p>
<ul>
  <li>
    <strong>Set-Cookie:</strong> Information to store which gets sent back to the 
    web server on each request.
  </li>
  <li>
    <strong>Cache-Cookie:</strong> How long to store the content of the response in 
    the browser's cache before it requests it again.
  </li>
  <li>
    <strong>Content-Type:</strong> This tells the client what type of data is being 
    returned, i.e., HTML, CSS, JavaScript, Images, PDF, etc. This help the serve to 
    know how to process the data.
  </li>
  <li>
    <strong>Content-Encoding:</strong> What method has been used to compress the 
    data to make it smaller for data transmission over the internet.
  </li>
</ul>
<h2>
  Cookies
</h2>
<p>
  They are a small piece of data that is stored on your computer. They are saved when 
  you receive a <q>Set-Cookie</q> header from a web server. Then any further requests 
  you make will be sent back together with the cookie data to the web server. Because 
  HTTP is stateless (doesn't keep record of your previous requests), cookies can be 
  used to remind the web server who you are, some personal settings for the website 
  or whether you have been to the website before.
</p>
<p>
  Cookies can be used for many purposes but are mostly used for website authentication. 
  The cookie value is a unique token that is a secret code that is not easily human 
  readable or guessable.
</p>
<h3>
  Viewing cookies
</h3>
<p>
  You can view the cookies your browser is sending by viewing developer tools > network 
  > You will see List of resources your browser requested, click on each or any, if it 
  has cookies, you will see a cookie tab to view.
</p>
