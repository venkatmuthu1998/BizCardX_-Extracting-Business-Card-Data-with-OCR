# 📇 BizCardX – Business Card Data Extraction (OCR)

BizCardX is a Streamlit-based application that extracts structured information from business card images using EasyOCR, displays it, allows editing, and stores it in a SQLite database. Users can upload, preview, modify, and delete business card entries with full CRUD functionality.


# 🚀 Features

🔍 OCR Extraction using EasyOCR
📄 Extracts: Name, Designation, Company Name, Contact, Email, Website, Address, Pincode
💾 Saves extracted data + original image into SQLite
✏️ Update existing entries
❌ Delete selected records
🖼 Live image preview
🧹 Automatic text cleaning and formatting
📊 User-friendly UI powered by Streamlit


# 🛠 Technologies Used

Python
Streamlit
EasyOCR
SQLite
Pandas
NumPy
PIL
Regex

# 📦 Installation

1. Install dependencies pip install -r requirements.txt
2. Run the application streamlit run app.py


# 📁 Project Structure
app.py                      # Main Streamlit app
BizCardx_Main.ipynb         # Additional notebook (optional)
bizcardx.db                 # SQLite database (auto-created)


# 🔄 Workflow

1. Upload Business Card
Supported formats: jpg, jpeg, png
OCR extracts all text
Text is cleaned, structured, and displayed in a table

2. Save to Database
Image stored as bytes
All fields saved to SQLite table bizcard_details

3. Preview Records
Displays all stored cards in a grid/table

4. Modify Records
Select by name
Edit any extracted field
Updated record replaces the old one

5. Delete Records
Remove entries based on name + designation combination


# 🗄 Database Schema

Table: bizcard_details

Column	      Type
name	      varchar
designation	  varchar
company_name  varchar
contact	      varchar
email	      varchar
website	      text
address	      text
pincode	      varchar
image	      text (bytes stored as string)


# 🎯 Why This Project?

This application demonstrates:
OCR automation
Data cleaning & extraction
CRUD operations using SQLite
Streamlit UI development
Real-world business card digitization workflow


# 👤 Author

Venkatesan M