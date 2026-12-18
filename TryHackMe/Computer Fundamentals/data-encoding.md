<h1>
  Data Encoding
</h1>
<h2>
  Introduction
</h2>
<p>
  In a computer, everything is expressed in number systems, either in binary, hexadecimal, octets, etc. 
  How are these numbers then converted into letters, punctuation, and emojis?
</p>
<p>
  Characters are just numbers with an agreed upon meaning, or a colluded upon meaning. This meaning is 
  called <strong>encoding</strong>. Representation is the idea that data lives as bytes and numbers in 
  memory. Encoding is the specific, agreed-upon mapping between numbers and meanings, such as which 
  number corresponds to the character <q>A</q>. In text, each character, like <q>q</q>, <q>1</q>, or 
  <q>?</q>, is assigned a numeric code, so a string becomes a sequence of numbers that the computer 
  stores and moves around just like any other data.
</p>
<p>
  For security purposes, encoding mistakes show up in real attacks and investigations. A security 
  filter may check text in one encoding while the server decodes it in another, so a payload slips past. 
  Attackers also disguise web addresses with look-alike letters from other alphabets. Knowing how text 
  becomes numbers helps in spotting these tricks and reading garbled logs.
</p>
<p>
  This room will discuss the following encoding and content;
</p>
<ul>
  <li>
    ASCII
  </li>
  <li>
    Unicode
  </li>
  <li>
    UTF-8, UTF-16, and UTF-32
  </li>
  <li>
    How emoji is encoded
  </li>
  <li>
    What causes weird gibberish characters
  </li>
</ul>
<h2>
  ASCII
</h2>
<p>
  Starting form <strong>0</strong> and <strong>1</strong>, how is text saved and 
  displayed? E.g., how can the text <q>TryHackMe</q> be saved in a file? Also, 
  what will such file contain?
</p>
<p>
  Let us agree on respective stream of bits that represent each of the letters 
  making up the text <q>TryHackMe</q>, for instance, letter <strong>T</strong> is 
  represented by the following stream of bits; <strong>01010100</strong>. Each 
  time the computer encounters <strong>01010100</strong>, it recognizes it as 
  the letter <strong>T</strong>. This is done for all alphanumeric characters, 
  and special characters. This approach requires a standard that will be adhered 
  to by consensus, and the earliest standards for English letters was ASCII.
</p>
<p>
  ASCII stands for American Standard Code for Information Interchange. It is an 
  early character coding from 1963 that uses numbers 0-127 to represent English 
  letter, digits, punctuation, and some control characters. The original ASCII 
  was initially limited to 7 bits. ASCII acts as a small bilingual dictionary 
  between text and numeric codes.
</p>
<p>
  The ASCII table has 128 entries, but here below a sample of limited entries 
  are shared to give an insight of how it looks like.
</p>
<table>
  <thead>
    <tr>
      <th>
        Decimal
      </th>
      <th>
        Hexadecimal
      </th>
      <th>
        Binary
      </th>
      <th>
        Symbol
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>48</td>
      <td>30</td>
      <td>00110000</td>
      <td>0</td>
      <td>Zero</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>57</td>
      <td>39</td>
      <td>00111001</td>
      <td>9</td>
      <td>Nine</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>65</td>
      <td>41</td>
      <td>01000001</td>
      <td>A</td>
      <td>Uppercase A</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>88</td>
      <td>58</td>
      <td>01011000</td>
      <td>X</td>
      <td>Uppercase X</td>
    </tr>
    <tr>
      <td>89</td>
      <td>59</td>
      <td>01011001</td>
      <td>Y</td>
      <td>Uppercase Y</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
  </tbody>
</table>
<p>
  It can be observed that letters are in order, meaning if the hexa/decimal for 
  <strong>b</strong> is known, the hexa/decimal number for <strong>a</strong>, 
  <strong>c</strong>, and later lower-case letters could be figured out. When a 
  computer using ASCII encoding reads <strong>41</strong> it will display 
  <strong>A</strong> on the screen.
</p>
<p>
  It can also be noted that each character has its own ASCII code. Not every 
  code is a printable character. Code 0 to 31 and code 127 are <strong>control
   characters</strong>. They tell a device to do something, such as start a new 
  line, instead of printing a symbol. Control characters go by short 
  abbreviations, e.g., LF (line feed)
</p>
<h3>
  Sample Scenario
</h3>
<p>
  When you create a file, type <q>TryHackMe</q>, and save it as <q>file.txt</q>, 
  how will the file look on the bit level?
</p>
<p>
  Assuming that the storage is ASCII encoded bit by bit, you would see the 
  following
</p>
<code>
  01010100 01110010 01111001 01001000 01100001 01100011 01101011 01001101 
  01100101 00001010
</code>
<p>
  This is not human-readable. These are the exact binary representations of all 
  the letters in <q>TryHackMe</q> followed by a new line. When you open this 
  file in your file editor, the file editor will read these bits and display 
  the following: <code>T r y H a c h M e \n</code>; the <q>\n</q> is for a new 
  line that you get when you press enter key.
</p>
<p>
  This when converted into hexadecimal would read <code>54 72 79 48 61 63 6b 4d 
    65 0a</code>.
</p>
<p>
  On the octal base, this would read as follows: <code>124 162 171 110 143 153 
    115 145 012</code>.
</p>
<p>
  In decimal bytes it would read: <code>84 114 121 72 97 99 107 77 101 10</code>
</p>
