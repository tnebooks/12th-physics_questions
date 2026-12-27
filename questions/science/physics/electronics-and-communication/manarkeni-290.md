---
choices:
  - "Y = AB'+A'B"
  - "Y = A'B'C' + ABC"
  - "Y = A'(B'C' + BC) + C(A'B' + AB')"
answers:
  - "Y = A'(B'C + BC') + B(A'C + AC') + AB'"
tags:
  - "manarkeni"
---
Find the output 'Y' of a logic gate, if it has 3 inputs(A. B and C) and the output is high only when either two of its inputs are low or when either two of its inputs are high.

---
Given: The output is high only when either two of its inputs are low or when either two of its inputs are high.Y = 1 when either two of its inputs are lowThe possible combinations are:A = 0, B = 0, C = 1 => Y = A'B'CA = 0, B = 1, C = 0 => Y = A'BC'A = 1, B = 0, C = 0 => Y = AB'C'Summing the three possible states:Y = A'B'C + A'BC' + AB'C'Y = A'(B'C + BC') + AB'C' -- (1) or Y = 1 when either two of its inputs are highThe possible combinations are:A = 0, B = 1, C = 1 => Y = A'BCA = 1, B = 1, C = 0 => Y = ABC'A = 1, B = 0, C = 1 => Y = AB'CSumming the three possible states:Y = A'BC + ABC' + AB'CY = B(A'C + AC') + AB'C --- (2) Adding (1) and (2)Y = A'(B'C + BC') + AB'C' + B(A'C + AC') + AB'CY = A'(B'C + BC') + B(A'C + AC') + AB' (C+C')Y = A'(B'C + BC') + B(A'C + AC') + AB'
