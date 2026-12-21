<h1>
  JavaScript: Simple Demo
</h1>
<h2>
  Introduction
</h2>
<p>
  JavaScript is a programming language commonly used in most web 
  development. JavaScript was originally developed to ru on client 
  machines, in particular, within web browser. Since the release 
  of Node.js, which enables developers to build web applications 
  with JavaScript, this has changed. Consequently, JavaScript is 
  no longer just client-side programming language, but also a 
  server-side one.
</p>
<p>
  JavaScript files can be executed in various ways; one is to use 
  the web browser, another is to use Node.js. It is easier to use 
  Node.js since it could be easily downloaded into your system and 
  run your JavaScript file from the command line. A JavaScript 
  file is saved with a <q>.js</q> file extension.
</p>
<p>
  In this room, we introduce JavaScript using a <q>Guess the 
    Number</q> game. The intentions are to develop the 
  understanding of the following JavaScript concepts:
</p>
<ul>
  <li>
    Variables
  </li>
  <li>
    Conditional statements
  </li>
  <li>
    Iterations (loops)
  </li>
</ul>
<h2>
  Variables
</h2>
<p>
  A variables is place holder or representation for a meaningful 
  parameter. The parameter could be mass, length, volume, speed, 
  temperature, etc. A variable is often assigned a numerical 
  value or a mathematical formular that eventually evaluates to 
  a mathematical value that signifies the magnitude of the 
  parameter being represented by the variable. To understand the 
  application of variable in JavaScript, let us develop the game. 
</p>
<p>
  The concept of variables will be developed based on the game 
  specifications. The game specifications are as follows:
</p>
<h3>
  Game Specifications
</h3>
<ul>
  <li>
    The computer must generate a secrete random number from 1-20
  </li>
  <li>
    Once the random number has been generated or selected, the 
    user must be prompted to guess the number and input it into 
    the program.
  </li>
  <li>
    Once the user has entered the guess, the number of attempts 
    must be incremented in each guess attempt.
  </li>
  <li>
    If the user inputs a number out of range, the program must 
    warn the user and prompt for another guess attempt.
  </li>
  <li>
    If the user inputs a number less than the secrete random 
    number, the program must warn that the number is too low, 
    and the user must try again.
  </li>
  <li>
    If the user inputs a number higher than the secrete random 
    number, the program must warn that the number is too high, 
    and the user must try again.
  </li>
  <li>
    If the user takes a correct guess, the program must inform 
    the user, has won.
  </li>
</ul>
<h4>
  Creating variables
</h4>
<p>
  We create the number of attempts to keep track of the number 
  of times a guess was taken, and we use the variable name: 
  <strong>tries</strong>. Since this number will change each 
  time a guess is taken, it should be a variable that will be 
  able to change. In JavaScript, <strong>let</strong> keyword 
  is used in the declaration of a variable that will change in 
  the program.
</p>
<code>
  let tries = 0;
  let guess = 0;
</code>
<p>
  For a variable that will not change throughout the life 
  cycle of the functionality of a program, the keyword: 
  <strong>const</strong> is used to declare the variable that 
  will not change.
</p>
<code>
  const secrete = Math.floor(Math.random()*(20)) +1;
</code>
<p>
  The function <q>Math.floor()</q> is used to round-down to 
  the nearest decimal, and it is from the <q>Math</q> header. 
  Math.random() generates a random number from 0-0,9.
</p>
<p>
  To let the user know the program has started, a text is 
  displayed on the screen using <strong>console.log()</strong> 
  function.
</p>
<code>
  console.log("I am thinking of a number from 1 to 20");
</code>
<h2>
  Conditional Statements
</h2>
<p>
  If statements are the most common, and they can be used with 
  else to form if else statements. Switch cases are other 
  conditional statements.
</p>
<code>
  if(condition){
    code if condition is true;
  };
  else if (condition2){
    code if condition2 is true;
  };
  else {
    code if non of the conditions are true;
  };
</code>
<p>
  The above code shows how the <strong>if</strong> and <strong>
    else if</strong> statements are used, the following shows 
  how the switch case statements are used.
</p>
<code>
  switch variable {
    case: a {
      code if variable = a;
      break;
    ;
    case: b{
      code if variable = b;
      break;
    };
    default {
      code if non of the cases are true;
      break;
    };
  };
</code>
<h2>
  Iterations (Loops)
</h2>
<p>
  JavaScript has various loops for different purposes which are 
  beyond the scope of this discussion. However, for the 
  introductory part, the following loops will be mentioned; 
  while, for loops.
</p>
