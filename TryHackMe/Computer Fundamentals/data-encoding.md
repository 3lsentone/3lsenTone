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
