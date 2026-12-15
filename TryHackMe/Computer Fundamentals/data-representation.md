<h1>
  Data Representation
</h1>
<h2>
  Introduction
</h2>
<p>
  How do computers understand and represent colors and numbers? Also, how can 
  computers carry out complex calculations when they only understand 0s and 
  1s?
</p>
<p>
  Computers use base two also known as <q>binary</q> system for every task, 
  while humans use base 10 known as <q>decimal</q> system. This room focuses 
  on developing an understanding of how computers, though using binary system, 
  develop and represent what humans understand in a way that a human would 
  expect. This room intends to impart understanding on the following subjects:
</p>
<ul>
  <li>
    Representing 8 colors
  </li>
  <li>
    Representing 16 million colors
  </li>
  <li>
    Binary numbers
  </li>
  <li>
    Hexadecimal numbers
  </li>
  <li>
    Octal numbers
  </li>
</ul>
<p>
  The purpose for this impartation is so that when a captured packet is 
  inspected,  memory dump, or a malware sample, the raw bytes appear in 
  hexadecimal. The type of a file if usually identified by the first few 
  bytes, e.g., a PNG file starts with <q>89 50 4E 47</q>. Also, data 
  encoding builds on this imparted understanding.
</p>
<h2>
  Eight Color Representation
</h2>
<p>
  The primary colors, red, blue, and green, when combined accordingly, they 
  can produce any color. In a computer, think of these colors, each like a 
  knob that controls each color in a sense that each color could be on or 
  off. So since each color has two possible states (1 or 0, on or off), then 
  these three colors could produce 2<sup>3</sup> = 8 colors directly derived 
  from them. The following table shows how these colors would be represent 
  in a computer in a format of red, green, then blue (RGB).
</p>
<table>
  <thead>
    <tr>
      <th>
        Computer Representation
      </th>
      <th>
        Representation Meaning
      </th>
      <th>
        Human Perceived Color
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        000
      </td>
      <td>
        All colors are off
      </td>
      <td>
        Black
      </td>
    </tr>
    <tr>
      <td>
        001
      </td>
      <td>
        Blue is on
      </td>
      <td>
        Blue
      </td>
    </tr>
    <tr>
      <td>
        010
      </td>
      <td>
        Green is on
      </td>
      <td>
        Green
      </td>
    </tr>
    <tr>
      <td>
        011
      </td>
      <td>
        Green and Blue are on
      </td>
      <td>
        Cyan
      </td>
    </tr>
    <tr>
      <td>
        100
      </td>
      <td>
        Red is on
      </td>
      <td>
        Red
      </td>
    </tr>
    <tr>
      <td>
        101
      </td>
      <td>
        Red and Blue are on
      </td>
      <td>
        Mageta
      </td>
    </tr>
    <tr>
      <td>
        110
      </td>
      <td>
        Red and Green are on
      </td>
      <td>
        Yellow
      </td>
    </tr>
    <tr>
      <td>
        111
      </td>
      <td>
        All colors are on
      </td>
      <td>
        White
      </td>
    </tr>
  </tbody>
</table>
<h2>
  16 Million Colors
</h2>
<p>
  Consider a case where each of these primary colors had a scale from 
  0 to 255 in terms of strength or intensity or saturation. This would 
  break the limit of having few colors. With each color, in this case, 
  having 256 possible states then there would be 256<sup>3</sup> = 
  16777216 colors. This is where the 16 million color have been 
  derived from.
</p>
<p>
  In this case each color, in binary, would need to be represented by 
  8 bits (1 byte or octet).
</p>
<h2>
  Hexadecimal Representation
</h2>
<p>
  Hexadecimal is a base 16 system. Each hexadecimal character represents 
  a nibble (4 bits of binary). The count from 0 - 9 then A - F.
</p>
