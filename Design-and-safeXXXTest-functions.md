The idea is to separate things that need to be set pre-experimentally in the design function and safeXXXTest functions (e.g., safeZTest, safeTTest) provide the result

Design function:
- alpha
- minimal clinically relevant effect size
- h0
- alternative
- beta

safeXXXTest:
- eValue
- n
- eValue > 1/alpha

Discussion:
- ciValue is this exploratory or not? Can go either. 
