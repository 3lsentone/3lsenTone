<h1>
  Database SQL Basics
</h1>
<h2>
  Introduction
</h2>
<p>
  Databases store information in a structured way that is easy to 
  search and manage. This room intends to develop an understanding 
  in using SQL for databases, focusing on what a database is, 
  tables, rows, and columns, and writing an SQL code that merges 
  these concepts.
</p>
<h2>
  What is a database?
</h2>
<p>
  It can be thought of as a place the computer stores information 
  in an organized way. It allows the computer to search, count, 
  and sort information quickly. Inside the database, information 
  is stored in tables.
</p>
<h2>
  Tables, Rows, and Columns
</h2>
<p>
  A table resembles a spreadsheet, where information is orfganized 
  in rows and columns.
</p>
<p>
  <strong>Columns</strong> are the titles at the top of the table. 
  they describe the type of information stored.
</p>
<p>
  <strong>Rows</strong> go across the table. Each row contains one 
  complete set of information.
</p>
<h2>
  What is SQL?
</h2>
<p>
  It is a language used to ask questions of a database. Instead of 
  reading the table row by row, SQL lets the computer do that work 
  for people.
</p>
<h3>
  Example
</h3>
<p>
  A cafe' shop database shows four columns and four rows. The 
  columns indicate order id numbers, the name of the order, the 
  price of the order, and the time the order was taken. In each 
  respective column each row has the details of the order with 
  respect to the column information type, as follows:
</p>
<table>
  <thead>
    <tr>
      <th>
        ID
      </th>
      <th>
        Name
      </th>
      <th>
        Price
      </th>
      <th>
        Time
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        1
      </td>
      <td>
        Coffee
      </td>
      <td>
        2.00
      </td>
      <td>
        11:00 AM
      </td>
    </tr>
    <tr>
      <td>
        2
      </td>
      <td>
        Tea
      </td>
      <td>
        1.50
      </td>
      <td>
        11:10 AM
      </td>
    </tr>
    <tr>
      <td>
        3
      </td>
      <td>
        Muffin
      </td>
      <td>
        2.50
      </td>
      <td>
        11:15 AM
      </td>
    </tr>
  </tbody>
</table>
<p>
  With this, the owner might ask:
</p>
<ul>
  <li>
    Show me all orders.
  </li>
  <li>
    Show me only coffee orders.
  </li>
  <li>
    Show me the cheapest drink.
  </li>
</ul>
<h2>
  SQL First Query Example
</h2>
<p>
  This example will use a table similar to the above table to 
  introduce the application of the four concepts of SQL; 
  SELECT, FROM, WHERE, and ORDER BY. It must be noted that in 
  this example there are two tables; Orders table (with id, 
  drink, price, time), and menu table (with drink, price).
</p>
<h3>
  View everyhing in  table
</h3>
<code>
  SELECT * FROM Orders;
</code>
<p>
  This command mean show all that is in the orders table.
</p>
<ul>
  <li>
    <strong>SELECT</strong>: function that invokes the 
    selection of the provided argument.
  </li>
  <li>
    <strong>*</strong>: means all columns
  </li>
  <li>
    <strong>FROM</strong>: tells the function where to find the 
    argument it will carry out its instruction.
  </li>
  <li>
    <strong>Orders</strong>: The place or file, or the table to 
    carry out the instruction on.
  </li>
</ul>
<h3>
  Show only specific columns
</h3>
<code>
  SELECT drinks, price FROM Orders;
</code>
<p>
  This command select and displays only the drinks and price 
  columns in the Orders table.
</p>
<ul>
  <li>
    <strong>SELECT</strong>: A function to carry out an instruction 
    on a target argument.
  </li>
  <li>
    <strong>drinks, price</strong>: target arguments, which are two 
    columns. Note they are separated by a comma.
  </li>
  <li>
    <strong>FROM</strong>: refer to the first instruction
  </li>
  <li>
    <strong>Orders</strong>: refer to the first instruction
  </li>
</ul>
<h3>
  Filter results (using WHERE)
</h3>
<code>
  SELECT * FROM Orders WHERE drink = "coffee";
</code>
<h3>
  Sort results (Order By)
</h3>
<code>
  SELECT * FROM Orders ORDER BY price;
</code>
<h3>
  Combine filter and sorting
</h3>
<code>
  SELECT * FROM Orders WHERE drink = "Coffee" ORDER BY price DESC;
</code>
<P>
  The above instruction filters and displays drinks from the 
  Orders table that are only coffee, and then sorts then in 
  descending order.
</P>
