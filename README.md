 📊 Student Results Processor

This Python project is a simple yet effective tool to collect, process, and visualize student academic performance. It calculates total marks, average, percentage, assigns grades, and determines pass/fail remarks based on input scores. Results are saved to both `.csv` and `.xlsx` formats, and a bar chart visualizes student percentages for quick performance insights.

---

✅ Features

- Input student marks for five subjects.
- Automatically compute:
  - Total and average marks
  - Percentage
  - Grade (A+ to F)
  - Pass/Fail remarks
- Export results to:
  - `student_results.csv`
  - `student_results.xlsx`
- Visualize student performance with a percentage bar chart.

---

📌 Grade Criteria

| Percentage | Grade |
|------------|--------|
| 90 - 100   | A+     |
| 80 - 89    | A      |
| 70 - 79    | B      |
| 60 - 69    | C      |
| 50 - 59    | D      |
| 40 - 49    | E      |
| Below 40   | F      |

---

🛠️ Requirements

- Python 3.x
- pandas
- matplotlib
- openpyxl *(for Excel export)*

 Install dependencies

```bash
pip install pandas matplotlib openpyxl
# Student-Results-Processor
