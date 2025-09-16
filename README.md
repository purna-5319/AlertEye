AlertEye: Student Alertness & Cheating Detection

📌 Overview
AlertEye is a deep learning-based system that leverages "YOLOv8" and "Flask" to monitor student alertness and detect cheating behavior during classroom sessions or exams.  

The system uses a trained YOLOv8 model to identify students in a video stream, stores detection logs in a "SQLite database", and provides a "web interface" for login, classroom selection, and viewing student data.  

---

🚀 Features
- 🔍 YOLOv8-powered detection of students in video frames  
- 📷 Real-time video streaming with bounding boxes and student details  
- 🗄️ SQLite database integration for storing detections  
- 📊 Export detections to Excel for reporting  
- 👨‍🎓 Student management (view registered students with details)  
- 🌐 Flask web interface (login, classroom, and monitoring views)  

---

🛠️ Tech Stack
- Deep Learning: YOLOv8 (Ultralytics), OpenCV  
- Backend: Flask + Flask-SocketIO  
- Frontend: HTML, CSS, Jinja2 templates  
- Database: SQLite  
- Other Tools: OpenPyXL (Excel export), Python  

---

📂 Project Structure
Ultralytics
│── tests
|  |──standalone.py # Main Flask application
│── models/ # YOLO model (place yolov8n.pt here)
│── videos/ # Sample classroom video(s)
│── data/
│ ├── students.json # Student metadata
│ ├── detections.db # SQLite database
│── templates/
│ ├── login.html # Login page
│ ├── classroom.html # Classroom monitoring
│ ├── view_students.html# Student list
│── static/ # CSS, JS, images
│── requirements.txt # Python dependencies
│── README.md # Documentation

---
⚙️ Installation & Setup
1️⃣ Clone the Repository
in bash
git clone https://github.com/<your-username>/AlertEye.git
cd AlertEye

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Download YOLOv8 Model

Download the YOLOv8n model weights (pretrained) and place it in the models/ directory:

Using ultralytics CLI
yolo download yolov8n.pt

At the end Run the Application
python standalone.py

---
🎥 Usage

Open http://localhost:5000 in your browser.

Log in via the login page.

Select classroom → start video stream.

System detects students and overlays their name/roll number on video.

Detection logs are stored in SQLite database (detections.db).

Use the Export Excel option to download reports.

📊 Example Output

Bounding boxes around students with names/roll numbers

SQLite database logging detections with timestamp & position

Excel report:

Roll No	Name	  Timestamp	           Position
101	    Alice	  2024-12-26 10:00:00	(100,200)
102	    Bob	    2024-12-26 10:05:00	(150,250)
103	    Charlie	2024-12-26 10:10:00	(200,300)

---

📊 Future Improvements

✅ Add face recognition for precise student identification

✅ Enable live camera streaming (instead of video files)

✅ Build dashboard analytics for teachers/admins

✅ Support multi-classroom monitoring

---

⚠️ Notes

The dataset used for training includes student images. Due to privacy concerns, these are not included in this repository. You can train your own dataset following the Ultralytics YOLOv8 documentation.

Large files such as .pt weights and .mp4 videos are ignored using .gitignore.

---

👤 Author
Purna Latha
