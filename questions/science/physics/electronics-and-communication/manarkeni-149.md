---
choices:
  - "NAND gate"
  - "AND gate"
  - "NOT gate"
answers:
  - "XOR gate"
tags:
  - "manarkeni"
---
There are two switches, which controlls the light bulb of staircase. One is at the top of the staircase and another is at the bottom of the staircase.
**What kind of digital logic gate should be used so that both the switches can individually ON or OFF the light bulb irrespective of other conditions?**

---
**Solution/Explanation:**
Here XOR gate should be used.
Let assume the first switch is switch A and the other one is switch B.
The truth table for XOR gate is,

![](question-15573-1.png)

Here in input means switch on and $0$ means switch off. And in output $1$ means light is on and $0$ means light is off.
If switch A is off $left(0\right)$ ,
if B is off $left(0\right)$ light is off $left(0\right)$ and if B is on $left(1\right)$ light is off $left(1\right)$ .
If switch A is on $left(1\right)$ ,
if B is off $left(0\right)$ light is on $left(1\right)$ and if B is on $left(1\right)$ light is off $left(0\right)$ .
And the same thing goes for the other switch too.
That is why it is useful to use XOR gate in this case.
**The correct answer is Option A.**
