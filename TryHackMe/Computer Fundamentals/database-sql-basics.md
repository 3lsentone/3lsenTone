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
