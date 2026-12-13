# NCWU Course Auditor

A local Streamlit application for searching university timetable exports and identifying schedule conflicts. It is designed to help students find courses by name, instructor, week, weekday, period, and classroom.

## Features

- Search course names and instructor names.
- Filter by week, weekday, and class-period range.
- Compare candidate courses against a locally configured personal timetable.
- Highlight time conflicts and optionally hide conflicting results.
- Expand or collapse course cards for faster scanning.
- Display classroom, period, and administrative-class information when present in the source export.

## Quick start

Python 3.8 or later is required.

```bash
git clone https://github.com/danvric/ncwu-course-auditor.git
cd ncwu-course-auditor
pip install pandas openpyxl streamlit
python -m streamlit run app.py
```

The application opens locally in your browser, normally at `http://localhost:8501`.

## Prepare the timetable data

1. Export the university timetable by classroom from the academic affairs system.
2. Save the exported workbook as `教室课表.xlsx` in the repository root.
3. If the export is an old `.xls` file, convert it to `.xlsx` with a spreadsheet application first.
4. Edit the `MY_SCHEDULE` configuration in `app.py` to match your own timetable.

The app expects a workbook supplied by the user; it does not include a university timetable database.

## Privacy and responsible use

Do not commit exported workbooks containing student names, IDs, or other personal information. Keep the source workbook local and follow the university's network and data-use rules. This is an unofficial student tool, not a university service; use it only with data you are authorised to access.

The current interface, screenshots, and original guide are Chinese-language. The original README is preserved in [README.zh-CN.md](README.zh-CN.md).
