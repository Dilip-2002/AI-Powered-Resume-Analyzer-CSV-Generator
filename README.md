An intelligent tool built with Streamlit and LangChain that automates the extraction of structured data from multiple resumes. Simply upload a ZIP file containing PDF or DOCX resumes, and the AI will parse key details into a downloadable CSV format.

Features
Batch Processing: Upload a single ZIP file containing multiple resumes.
Multi-Format Support: Automatically extracts text from both .pdf and .docx files.
AI-Driven Extraction: Uses Google Gemini 1.5 Flash (via LangChain) to extract structured data.
Structured Output: Captures Name, Email, Phone, Skills, Experience, Summary, and Social Links.
Data Export: View results in a real-time table and download them as a CSV file.

How to use:
Run the App
Upload Resumes: Prepare a ZIP file containing the resumes you wish to analyze.
Process: Click the "Analyze Resumes" button.
Download: Review the extracted data in the table and click "Download CSV" to save the results.

Extracted Data Fields
The AI is configured to extract the following schema:
Name
Email
Phone
Skills
Years of Experience
Summary
LinkedIn/GitHub URL
