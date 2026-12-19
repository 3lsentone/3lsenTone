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
  the following: <code>T r y H a c k M e \n</code>; the <q>\n</q> is for a new 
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
<p>
  ASCII provided a way of translating the American English, and seven bits were 
  initially enough for that, but to compensate for European languages, the 
  eighth bit was added. With the eighth bit there are 128 more characters to 
  cover. However, the reality is more challenging, the 128 more characters are 
  not enough to cover all the letters of the European languages. In an attempt 
  resolve this, the ISO/EEC 8859 Series created several standards; each standard 
  covered a set of languages:
</p>
<ul>
  <li>
    <strong>ISO-88959-1 (Latin-1)</strong>: Covered <strong>Western Europe 
      languages</strong>
  </li>
  <li>
    <strong>ISO-88959-2 (Latin-2)</strong>: Covered <strong>Central/Eastern 
      Europe languages</strong>
  </li>
</ul>
<p>
  The issue is that if a document was saved using ISO-8859-1 and later read and 
  displayed using ISO-8859-2, non-English letters are likely to be displayed 
  differently. It is therefore imperative that the document be read with the 
  same encoding used for creating and saving it.
</p>
<h2>
  Unicode
</h2>
<p>
  Arabic language needs more than <strong>250</strong> letters to cover its 
  various ligatures and diacritics. The number escalates rapidly when 
  considering Japanese and Chines, with <strong>2136 Japanese logographic
  characters</strong> and around <strong>8000 Chines characters</strong> 
  recognized. In all of this, emojis still have to be considered.
</p>
<p>
  It is nonetheless of primary importance that the sender and the recipient 
  use the same encoding to establish understanding. This is where unicode 
  comes in.
</p>
<p>
  Unicode is a universal character encoding standard. It assign unique code 
  points to characters from all modern and historical writing systems 
  worldwide. It supports the interchange, processing, and display of text in 
  diverse languages. It prevents the necessity of picking a specific encoding 
  standard that is compatible with the language that might be used. This also 
  make it easy to use different languages in a single file or message.
</p>
<p>
  Unicode is a character set standard that assigns a unique number to every 
  character across all languages:
</p>
<ul>
  <li>
    U+0041 = Latin <q>A</q>
  </li>
  <li>
    U+03A9 = Greek <q>omega</q>
  </li>
  <li>
    U+3242 = Japanese Hiragana 
  </li>
</ul>
<p>
  Unicode 17.0 is currently the latest version of the <strong>Unicode Standard
  </strong>, and it defines close to <strong>157 thousand</strong> characters, 
  almost <strong>4000</strong> of them are emojis.
</p>
<h2>
  UTF-8, UTF-16, UTF-32
</h2>
<p>
  These will be discussed on their own dedicated class in more depth, however, 
  here they are discussed briefly.
</p>
<h3>
  UTF-8
</h3>
<p>
  It is common on the modern web. It encodes Unicode points into 1 to 4 bytes 
  dynamically. Meaning it decides on the number of bytes based on the character 
  complexity. ASCII characters (<strong>U+0000 to U+007F</strong>) use exactly 
  1 byte, identical to the original ASCII, ensuring seamless backward 
  compatibility. Non-ASCII characters like omega-symbol (U+03A9) use 2 bytes, 
  while most Chinese and Japanese characters use 3 bytes, and emojis use 4 
  bytes. This dynamic byte allocation allows the covering of unicode standard 
  without wasting bytes.
</p>
<h3>
  UTF-16
</h3>
<p>
  It dynamically uses 2 to 4 bytes per character. It is mostly used for 
  characters like Chinese Hanzi, Latin, Cyrillic, emojis, ancient scripting.
</p>
<h3>
  UTF-32
</h3>
<p>
  Simplest but most wasteful; every unicode point uses exactly 4 bytes.
</p>
