## What is debugging?

There are several ways in which one can debug in C#, see below:

## Print debugging 
This can be done by adding Console.WriteLine(); to areas of the code to check that the code is performing as expected.

## Breakpoints

Breakpoints can be made within you code. A breakpoint stops the execution of your code. You can add a breakpoint by clicking to the left hand side of your code. By running your code as normal with a breakpoint, once the breakpoint is reach you are able to view the values of the variables up to the breakpoint. You can do this by hovering over them.

## Watch

You can specify the variables you would like to watch in the watch window at the bottom of the page. Interestingly you can also edit the value of any variable at a breakpoint by double clicking on the value field.

## Local

You can view the current values of all your variables in the locals window.

## Call Stack

You can view the current hierarchy of all functions called. 

## Step Over

You can select "Step Over" from the debug menu. This allows you to run just the next line and then stop.

## Immediate

You can execute custom lines of code using the 'Immediate Window'. This will execute the code within the current state (up to the breakpoint within the application). This is similar to using the console in Chrome Dev Tools.