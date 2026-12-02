# python_capstone_project
CONCLUSION - SMART ATTENDANCE TRACKER
========================================

The Smart Attendance Tracker was built using object-oriented Python (Student, Course and AttendanceTracker classes). Attendance of 80 students across 5 subjects and 30 class days was stored as a dict of lists, loaded from and saved to CSV files, and checked using the custom exception InvalidRollNumberError, which rejects any roll number outside the valid range.

KEY FINDINGS
1. Overall average attendance of the section is 77.54%.
2. 29 out of 80 students (36.2%) are defaulters, i.e. below the 75% requirement.
3. Best attended subject: DS105 Communication Skills (82.21%). Weakest attended subject: DS102 Statistics (71.46%).
4. Defaulters per subject: DS101 = 21, DS102 = 45, DS103 = 41, DS104 = 28, DS105 = 21.
5. Day-wise trend: attendance was highest on 2026-10-08 (83.25%) and lowest on 2026-09-25 (63.75%). Mondays, Fridays, the mid-term holiday week and the end of term show visible dips.
6. Lowest attendance: Sahil Singh (2601840169) - 48.67%; Aman Verma (2601840145) - 57.33%; Karan Bansal (2601840121) - 59.33%.

RECOMMENDATIONS
- Send early warnings to students approaching 75% so they can recover before the term ends.
- Give extra attention to DS102, where attendance is lowest, and to Monday/Friday sessions.
- Run the tracker every week instead of at the end of the term so defaulters are caught early.

Overall, the tracker replaces manual calculation with an automated, error-checked process and gives teachers clear charts and lists to act on.

Note: the dataset is synthetic (generated for this project), so the figures are illustrative.
