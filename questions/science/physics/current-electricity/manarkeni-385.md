---
choices:
  - "94 mA"
  - "77 mA"
  - "210 mA"
answers:
  - "136 mA"
tags:
  - "manarkeni"
---
**Find the current flowing through the following circuit?**

![](question-50730-1.png)

---
**Solution/Explanation:**Referring to the image below,

![](question-50730-2.png)

We can write the following equations, using Kirchhoff's law
$R_2I_1+R_3\left(I_1+I_2\right)+R_1\left(I_1-I_3\right)=0$
$50I_1+100\left(I_1+I_2\right)+150\left(I_1-I_3\right)=0$
$6I_1+2I_2-3I_3=0$ ---------(1)
The second equation can be obtained by:
$R_5I_2+R_3\left(I_1+I_2\right)+R_4\left(I_2+I_3\right)=0$
$250I_2+100\left(I_1+I_2\right)+300\left(I_2+I_3\right)=0$
$2I_1+13I_2+6I_3=0$ -------(2)
The third equation can be obtained by:
$24+R_1\left(I_3-I_1\right)+R_4\left(I_2+I_3\right)=0$
$24+150\left(I_3-I_1\right)+300\left(I_2+I_3\right)=0$
$-150I_1+300I_2+450I_3=24$ -----(3)
Solving the three equations, we get,
$I_1=-93.7mA$
$I_2=77.2mA$
$I_3=-136.09mA\sim-136mA$
The negative sign indicates that the current flows in the opposite direction as assumed initially.

**Hence, option (c) is the correct answer.**
