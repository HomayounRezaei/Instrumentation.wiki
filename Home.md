# 1. Digital input and output
* On PORTA, define $$X_1$$,$$X_2$$ pins as digital output as follows.
* * X1=SID%5 
* * X2=SID%5+7 
* * that the SID is the student number and % is the remaining operator.
* Connect a green LED and a red LED to the above pins. It is necessary to consider the hardware in Observing the closing of the LED circuit. Implement the simplest possible circuit and explain why.
* Define $$Y_1$$ and $$Y_2$$ pins as digital inputs on PORTB as follows.
* * Y1=SID%3 
* * Y2=SID%2+4 
* Connect two push buttons whose output is Up Pull to the $$Y_1$$ and $$Y_2$$ bases.
## Task
_Write a program that by pressing the push button corresponding to the base $$Y_1$$, the green LED turns on and the red LED turns off, and by pressing the push button corresponding to the base $$Y_2$$, the green LED turns off and the red LED turns on._