<h2>
  Introduction to client-server model
</h2>
<p>
  Computers initially operated in isolation, with each computer running its own program, and having its own 
  files without communicating with other computers. Organizations started with the idea to interconnect these 
  systems to facilitate information exchange and resource sharing regardless of the distance.
</p>
<p>
  This room introduces the idea of interconnecting these systems and how their communication is achieved. This 
  will be broken down into client-server, request-response, protocol, port, and DNS.
</p>
<p>
  An analogy will be used to in an attempt to give an effective description to accomplish the understanding 
  this room intends relay.
</p>
<h2>
  Pizza Analogy
</h2>
<p>
  <q>
    Alice sends Bob to order a pizza at Luigi's Pizza shop. He enters the Pizza shop's address on the GPS and goes 
    there. He orders pepperoni pizza and coke. The employee acknowledges the order and starts making the pizza. 
    Once the order is ready, Bob returns home with the pizza and gives it to Alice.
  </q>
</p>
<h3>
  Service, Client, Server
</h3>
<p>
  Alice is the client who passes her order to Bob, who then passes it to the Server at Luigi's Pizzas. In computer 
  terms, Alice could be thought of using a web browser (Bob) to brows to a website. The browser is the client that 
  requests the webpage, and the server (employee) is the system that serves it (web browser).
</p>
<p>
  Note that the client is the one that always initiates a request.
</p>
<h3>
  Request and Response
</h3>
<p>
  Alice requested a pepperoni pizza from Luigi's using Bob. If the request is not formatted correctly (pepperoni pizza) 
  or the request resource is not available (Bob), Alice will get an error response, e.g. the server did not cunderstand
   the order.
</p>
<h3>
  Protocol
</h3>
<p>
  Alice sends Bob to order using a language understood by Luigi's. She also used a menu to know which orders are 
  available to place. Bob understood the request (language and order) and went to Luigi's to bring it bring it; he 
  received a response he understood and brought it back to Alice.
</p>
<p>
  Bob could be thought to be the protocol that the computer systems use to communicate. A protocol defines how a 
  client can communicate with a server. This definition includes;
</p>
<ul>
  <li>
    Which command do the client and server understand. E.g., the <strong>get</strong> command.
  </li>
  <li>
    How a request is structured. E.g., first the command then the order.
  </li>
  <li>
    What syntax is used. E.g., Alice uses english language.
  </li>
  <li>
    What response should be given to what type of request. E.g., a request for pizza results in receiving the 
    requested pizza.
  </li>
  <li>
    What response to give to a faulty request. E.g., the server at Luigi's says: No pepperoni pizza available
  </li>
</ul>
</ul>
<h3>
  Port
</h3>
<p>
  A port is used to identify a specific service running on a system. When a client wants to access a service 
  on a system, it must connect the correct port.
</p>
<p>
  If Luigi's has a special door for takeaways, everyone ordering takeaways must use that door. In the same 
  way a service on a server uses a specific port to listen for requests.
</p>
<p>
  Luigi's can offer multiple services, such as takeaways, dining in, and delivery. Each service uses a 
  different door: door A for takeaway, door B for dining in, door C for delivery. Similarly, a single 
  server can run multiple services at the same time with each service identified by a different port.
</p>
<h3>
  DNS
</h3>
<p>
  Bob could not go to Luigi's knowing only the name of the place without knowing the address, using the GPS 
  he got the address of the place. 
</p>
<p>
  DNS stands for Doman Name Service. It works similarly to the GPS. When you enter the name of the intended 
  destination (website), DNS resolves it to the server's location. The location address is called IP address 
  (Internet Protocol address). 
</p>
<h3>
  Web Communication In Practice
</h3>
<p>
  Protocols are the main elements that facilitate communication in computer systems. The HTTP(s) protocol 
  is discussed is this section.
</p>
<p>
  Hyper-text Transfer Protocl (Secure), or http(s), is a stateless client-server protocol used for the World 
  Wide Web. This means that each request is processed without the server retaining information about previous 
  requests.
</p>
<p>
  Modern websites and web applications implement mechanisms that introduce statefulness at the application 
  level. E.g., when you login into a website using your credentials, the server creates a session identifier 
  (often stored in a cookie or token) that is sent with each subsequent request. Without this mechanism, you 
  would need to authenticate with every new request, because the servers would have no memory of your 
  previous login.
</p>
<h4>
  HHTP Commands
</h4>
<ul>
  <li>
    GET
  </li>
  <li>
    POST
  </li>
  <li>
    PUT
  </li>
  <li>
    DELETE
  </li>
  <li>
    PATCH
  </li>
  <li>
    HEAD
  </li>
  <li>
    OPTION
  </li>
  <li>
    CONNECT
  </li>
  <li>
    TRACE
  </li>
</ul>
<h4>
  GET Command
</h4>
<p>
  Method used to retrieve a resource from a web server. E.g., GET https://tryhackme.com/index.php. This request retrieves the TryHackMe website's homepage.
</p>
<P>
  When the command is typed in the browser (client), the browser constructs a message behind the scenes using the information you prided and other fields 
  defined by HTTP specifications. The web server receives the request, it sends the response to the browser containing the status code for the response 
  indicating the type of response, and the requested information.
</P>
  When the server responds, the response is divided into two parts, the Header which contains the response meta-data, and the response body that contains 
  the requested contents.
</P>
<p>
  These details about the request and response could be viewed on the web browser, by viewing the developer tools (inspect or F12), under 'Network' tab.
</p>
