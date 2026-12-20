<h1>
  Python: Simple Demo
</h1>
<h2>
  Introduction
</h2>
<p>
  This room explores Python programming language. Python programming 
  language is a high-level general-purpose programming language.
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
