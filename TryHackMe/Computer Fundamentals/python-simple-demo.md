<h1>
  Python: Simple Demo
</h1>
<h2>
  Introduction
</h2>
<p>
  This room explores Python programming language. Python programming 
  language is a high-level general-purpose programming language. Any 
  Python script must be saved with a <q>.py</q> file extension or 
  signature.
</p>
<p>
  This room introduces python in the context of variables, conditional 
  statements, and iterations or loops. These concept are covered by 
  the use of a task. The task is a number guess game where the computer 
  randomly selects a number from 1 to 20, and the user has to guess 
  that number correctly in order to win the game. If the user guesses 
  wrongly by selecting a lower number than the one selected by the 
  computer, the computer must give a feedback indicating that the 
  number given by the user is too low, and must guess again. In the 
  case the user gives a higher number, the computer must warn 
  accordingly.
</p>
<h3>
  Task Specifications
</h3>
<p>
  The program needs to start by picking a random <strong>secrete
  </strong> number from 1 to 20. Then the user will begin making a 
  guess after another till they get it right. This approach will 
  require two variable: <strong>secret</strong> and <strong>guess
  </strong>. The number of tries (attempts) must also be tracked. 
  The number of tries will be given the variable: <strong>tries
  </strong>.
</p>
<h3>
  Solution Approach
</h3>
<p>
  Python offers <strong>random.randint()</strong> function to 
  generate a random integer within specified bounds in the 
  parentheses. For this function to work, its library must be 
  imported into the Python script where it will be used. The 
  import of the library and use of the function are done using 
  the following commands:
</p>
<code>
  1. import random  #this will give us tools to pick random numbers
  2. secrete = random.randint(1, 20) #pick any from 1 to 20
</code>
<p>
  <strong>tries</strong> is initialized to zero, since no attempt 
  has been initially made. <strong>guess</strong> variable must be 
  initialized to a value out of the valid range. The following 
  commands are used to declare and initialize these aforementioned 
  variables:
</p>
<code>
  3. tries = 0
  4. guess = 0
</code>
<p>
  The user must be notified when the <strong>secret</strong> number 
  has been selected. The user will be notified using the <strong>
    print</strong> native function. The following is the command:
</p>
<code>
  print("Guess the secret number by picking any number between 1 - 
  20")
</code>
<p>
  The above code achieves the following:
</p>
<ul>
  <li>
    Generates a random number from 1 to 20 using 
    <strong>random.randint()</strong> and assigns it to 
    <strong>secrete</strong> variable.
  </li>
  <li>
    Declares and initializes the two variable <strong>tries</strong> 
    and <strong>guess</strong> to 0.
  </li>
  <li>
    Displays a message for the user to know that a random number has 
    been selected.
  </li>
</ul>
<p>
  The user must then be prompted to type an input, and that input 
  must be stored in the variable <strong>guess</strong> as an integer.
</p>
<code>
  text = input("Take a guess: ")  #prompt and take input from user
  guess = int(text)  #convert the string input into an integer
</code>
<p>
  Once the guess has been taken, the number of tries must be updated.
</p>
<code>
  tries = tries + 1  #increment number of tries
</code>
<p>
  The problem with the code is that the program will only run once 
  regardless of whether a correct guess was made or not. Also, the 
  program cannot tell whether the guess that has been make is correct 
  or not. To fix these issues conditional statements and iterations 
  or loops will be introduced .
</p>
<h2>
  Conditional Statements
</h2>
<p>
  These are statements or code commands that are executed when a 
  specified condition is met. In this case, the condition would 
  develop from comparing the secrete random selection and the user's 
  guess. As aforementioned, the user will have to keep guessing till 
  the guess is correct or the same as the secrete selections made by 
  the computer. The most common conditional statement is an if/else 
  statement. In the context of this exercise it will be applies based 
  on the following pseudo code:
</p>
<h4>
  Conditional pseudo code
</h4>
<ul>
  <li>
    If the guess is less than 1 or greater than 20, print <q>Out of 
      range</q>.
  </li>
  <li>
    Else if the guess is less than the secrete random selection 
    number, print <q>Too low</q>.
  </li>
  <li>
    Else if the guess is higher than the secrete random selection, 
    print <q>Too high</q>.
  </li>
  <li>
    Else print <q>You got it</q>.
  </li>
</ul>
<p>
  When the if condition is false, the computer proceeds to evaluate 
  the <q>else if</q> condition, until it finds a true condition and 
  execute its content commands, otherwise it will proceed through to 
  other script sections. The pseudo-code is expressed in python as 
  shown below.
</p>
<code>
  if guess < 1 or guess > 20:
    print("The guess is out of range. Try again")
  elif guess < secrete:
    print("Too low")
  elif guess > secrete:
    print("Too high")
  else:
    print("You got it in", tries,"attempts")
</code>
<p>
  Now the program is able to check whether the guess matches the 
  secrete random selection. However, it still needs to offer another 
  chance for a guess in the event that the initial guesses were 
  incorrect. This is achieved through using iteration.
</p>
<h2>
  Iterations or Loops
</h2>
<P>
  Loops or iterations are means of executing a program repeatedly. 
  are used in conjunction with conditional statements to establish 
  the conditions as to when the iteration should stop. In this case 
  the <q>while</q> loop will be used. It works as implied by its 
  name that while a certain condition is true, the loop should 
  continue iterating. In this case we want the loop to occur as long 
  as the guess is not equal to the secrete random selection. In 
  python, this is expressed as follows:
</P>
<code>
  while guess != secrete:
    code...
</code>
<p>
  This will ensure that the <q>code</q> will always execute as long 
  as <strong>guess</strong> is not equal to <strong>secrete</strong>.
  In the section of <q>code</q> we will put all the section of the 
  code we developed earlier and desire that it should iterate when 
  another attempt is made to get the correct guess.
</p>
