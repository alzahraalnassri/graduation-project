 Medical AI Web Application

A smart web-based system that uses Artificial Intelligence to analyse patient lab reports and provide medical insights.



 🚀 Features
- Lab Report Upload: Patients can upload lab reports (PDF or Image format).
- AI Text Extraction: Uses OCR and PDF text extraction tools to read report data.
- AI Analysis: Automatically analyzes lab test results (Hemoglobin, Glucose, TSH, etc.).
- Medication Information: Displays medicine uses, dosage, and side effects.
- Find Nearest Pharmacy: Helps users locate nearby pharmacies.
- Personal Dashboard: Each patient has a secure and personalized dashboard.

 🧩 Technologies Used
- Frontend: HTML, CSS, JavaScript  
- Backend: PHP (with MySQL Database)  
- Database: MySQL  
- AI Tools: PDFText Extraction (`pdftotext`), OCR (`Tesseract`)  
 


 🧪 How It Works
1. The user uploads a lab report (PDF or image).  
2. The system extracts text data using `pdftotext` or OCR.  
3. AI logic analyzes medical values and flags any abnormalities.  
4. The results are displayed in a clean, responsive dashboard.  


📂 Database Structure
 Database: `med_db`
- lab_results (`patient_id`, `test_name`, `result`, `test_date`)
- lab_reports (`id`, `file_name`, `file_path`, `upload_time`)
- medications (`name`, `uses`, `dosage`, `side_effects`)
- pharmacies (`name`, `address`, `city`, `phone`)


 💻 Installation
1. Install [XAMPP](https://www.apachefriends.org/).  
2. Clone this project to `htdocs` folder.  
3. Create a database `med_db` in phpMyAdmin.  
4. Import SQL tables and start Apache + MySQL.  
5. Access the project at:  
   `http://localhost/G.Project2.2/


👩‍💻 Author
Alzahraa Alnassri
🎓 Graduation Project — Medical AI System  
📧 Alzahra.alnassri997@gmail.com  


🩺 License
This project is created for educational and research purposes.
