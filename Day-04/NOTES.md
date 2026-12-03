# Day-04: Conditional logic

**Practice topics:** IF, employee performance analysis, text functions, date functions and error handling.

## What I practised

- Used the IF function to classify employees based on performance.
- Cleaned and formatted employee names and department names.
- Extracted information from email addresses using text functions.
- Extracted the day, month and year from employee joining dates.
- Calculated completed years of experience and the last day of the joining month.
- Used IFERROR to handle errors while calculating daily salary.

## Formulas or techniques used

| Function | Example formula | Purpose |
| --- | --- | --- |
| IF | `=IF(B2>=80,"Meets target","Below target")` | Classify performance |
| TRIM | `=TRIM(A2)` | Remove extra spaces |
| PROPER | `=PROPER(A2)` | Format employee names |
| LOWER | `=LOWER(A2)` | Convert email to lowercase |
| FIND | `=FIND("@",A2)` | Find the position of @ |
| SEARCH | `=IFERROR(SEARCH("IT",B2),"Not found")` | Find text regardless of case |
| MID | `=MID(A2,FIND("@",A2)+1,LEN(A2))` | Extract the email domain |
| DAY, MONTH, YEAR | `=DAY(A2)`, `=MONTH(A2)`, `=YEAR(A2)` | Extract date components |
| TEXT | `=TEXT(A2,"mmmm")` | Display the full month name |
| TEXT | `=TEXT(A2,"dddd")` | Display the weekday name |
| DATE | `=DATE(B2,C2,D2)` | Reconstruct a date |
| EOMONTH | `=EOMONTH(A2,0)` | Find the last day of the month |
| DATEDIF | `=DATEDIF(A2,TODAY(),"Y")` | Calculate completed years of experience |
| IFERROR | `=IFERROR(B2/C2,"Not Available")` | Calculate daily salary safely |

*Cell references in the formulas are illustrative and depend on the worksheet layout.*

## Findings

- An IF condition can automatically label performance scores of 80 or above as "Meets target".
- In the example email `ravi@gmail.com`, the @ symbol is at position 5 and the domain is `gmail.com`.
- A monthly salary of INR 30,000 divided by 25 working days gives a daily salary of INR 1,200.
- IFERROR can display "Not Available" instead of a division-by-zero error when working days are zero.
- Text and date functions help prepare employee data for further analysis.

*These are formula-based examples and learning observations, not verified results from a completed employee dataset.*

## What I need to revise

- The difference between FIND and SEARCH.
- Combining MID, FIND and LEN to extract text.
- Using DATE, EOMONTH and DATEDIF correctly.
- Combining IF and IFERROR in practical scenarios.
- Applying these formulas to larger employee datasets and verifying the results.
