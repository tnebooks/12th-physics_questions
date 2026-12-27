---
choices:
  - "Y = A'BC' + A(B'+BC')"
  - "Y = A'B'C' + AB'+BC'"
  - "Y = BC' + A(C'+BC')"
answers:
  - "Y = A'B + A(B'C+BC')"
tags:
  - "manarkeni"
---
Stem Q25)
Which of the following equations is represented by the given below truth table?

A
B
C
Y

0
0
0
0

0
0
1
0

0
1
0
1

0
1
1
1

1
0
0
0

1
0
1
1

1
1
0
1

1
1
1
0

---
The output is high only when:1. A = 0, B = 1, C = 02. A = 0, B = 1, C = 13. A = 1, B = 0, C = 14. A = 1, B = 1, C = 0For the first logical high output state, either we can add these combinations in the form as shown:Y = A'+B+C' Or we can write it as:Y = A'BC'In both cases, we get the logical high output state for the given input conditions.Following the second approach and summing all the possible ways we can get output as high, we get:Y = A'BC' + A'BC + AB'C + ABC'simplifying the equation, we get:Y = A'(BC' +BC) + A(B'C + BC')Y = A'(B(C'+C)) + A(B'C+BC')Now, C'+C =1Y = A'B + A(B'C+BC')
