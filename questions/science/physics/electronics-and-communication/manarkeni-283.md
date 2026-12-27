---
choices:
  - "A=1, B=0 and C=1"
  - "A=Any state, B=1 and C=Any state"
  - "A=1, B=1 and C=1"
answers:
  - "A=0, B=0 and C=Any state"
tags:
  - "manarkeni"
---
Find the input states for A, B and C for a logic circuit such that its output is 1.
Given: Y = (A'+BC)(B'+AC')

---
Given:Y = (A'+BC)(B'+AC') So, for the output to be 1A'+BC = 1and (B'+AC) = 1Since A is present in both complemented and non-complemented formswe shall expand the terms by multiplicationY = (A'+BC)(B'+AC') = A'B' + A'AC' + B'BC + BCC'Since A'A=0, B'B = 0 and CC' = 0we getY = A'B'Hence Y = 1 for A = 0 and B = 0 while C can be in any state
