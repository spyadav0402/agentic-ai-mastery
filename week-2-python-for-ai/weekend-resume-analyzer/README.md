# Weekend Project – Resume Analyzer

## Project Overview

Build a tool that analyzes resumes using Pandas and Regex to extract and organize structured data.

## Objectives

✅ Extract structured data from resumes
✅ Analyze extracted information
✅ Create comparison reports
✅ Identify skills and experience
✅ Store results in organized format

## Requirements

**Input**: Multiple resume files

**Output**: Structured analysis and comparison

## What You Need to Do

### 1. Read and Parse Resume Files
- Read multiple resume files
- Handle different file formats
- Extract raw text

### 2. Extract Information Using Regex
- Extract names
- Extract emails
- Extract phone numbers
- Extract skills
- Extract experience/jobs
- Extract education

### 3. Organize Data with Pandas
- Create DataFrame with all resumes
- Store extracted information
- Clean and normalize data
- Handle missing information

### 4. Analyze and Compare
- Compare skills across resumes
- Find common skills
- Rank resumes by experience
- Identify strongest candidates
- Generate statistics

### 5. Create Reports
- Summary report of each resume
- Comparison table
- Skills frequency analysis
- Export results to CSV

## Example Output

```
Resume Analysis Report
======================

Total Resumes: 5

Top Skills (by frequency):
1. Python - 4 candidates
2. SQL - 3 candidates
3. JavaScript - 3 candidates

Experience Distribution:
- 0-2 years: 1 candidate
- 2-5 years: 2 candidates
- 5+ years: 2 candidates

Detailed Analysis saved to: analysis_results.csv
```

## Deliverables

- `resume_analyzer.py` - Main program
- `sample_resumes/` - Sample resume files
- `analysis_results.csv` - Analysis output
- `README.md` - Documentation

## Key Concepts to Use

- File I/O (reading multiple files)
- Regular expressions (pattern extraction)
- Pandas DataFrames (data organization)
- Data analysis and statistics
- CSV export

## Bonus Challenges

- Categorize skills by type (languages, frameworks, tools)
- Calculate experience level scores
- Rank candidates by multiple criteria
- Create visualization of skills distribution
- Add resume scoring system

## Resources

- [Regex in Python](https://realpython.com/regex-python/)
- [Pandas](https://pandas.pydata.org/)
- [File handling](https://realpython.com/read-write-files-python/)
