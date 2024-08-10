# 1. Digital input and output
* On PORTA, define $$X_2$$ 1,X pins as digital output as follows.
X1=SID%5 o
X2=SID%5+7 o
o that the SID is the student number and % is the remaining operator.
 Connect a green LED and a red LED to the above pins. It is necessary to consider the hardware in
Observe the closing of the LED circuit. Implement the simplest possible circuit and explain why.
Define 1Y and 2Y pins as digital inputs on PORTB as follows.
Y1=SID%3 o
Y2=SID%2+4 o
 Connect two push buttons whose output is Up Pull to the 1Y and 2Y bases.
I. Write a program that by pressing the push button corresponding to the 1Y base, the green LED and the red LED light up
turn it off and by pressing the push button corresponding to the 2Y base, the green LED will turn off and the red LED will turn on.
For this you will need the HAL_GPIO_ReadPin command. Using the written program
Simulate from Proteus. )