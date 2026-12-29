👕 Virtual Try-On – AR Virtual Fitting Room

A web-based AR Virtual Try-On system that allows users to virtually visualize clothing on themselves using a webcam or an uploaded image.

## 🌐 Live Demo

- **[Open Virtual Try-On App](https://virtual-try-on-for-clothes.onrender.com/)** — [https://virtual-try-on-for-clothes.onrender.com/](https://virtual-try-on-for-clothes.onrender.com/)

*(Note: Upload Photo try-on and all shopping features work on the live link; desktop webcam live try-on requires running locally on Windows.)*

✨ Features

- 👤 Real-time virtual clothing try-on
- 📷 Webcam-based live try-on
- 🖼️ Upload an image for virtual fitting
- 👕 Multiple clothing options
- 👚 Separate men's and women's clothing collections
- 📏 Multiple clothing sizes
- 🔐 User registration and login
- 🎥 Demonstration video
- 🖥️ User-friendly web interface

🛠️ Technologies Used

- Python
- Flask
- OpenCV
- MediaPipe
- NumPy
- HTML
- CSS
- JavaScript
- Bootstrap
- SQLite

📁 Project Structure

Virtual-Try-On/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── static/
│   ├── shirts/
│   ├── women/
│   ├── videos/
│   └── uploads/
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── signup.html
│   ├── men.html
│   ├── women.html
│   ├── products.html
│   ├── upload.html
│   └── upload_result.html
│
└── ...

⚙️ Installation

1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL
cd Virtual-Try-On

2. Create a virtual environment

python -m venv venv

3.  compile and Activate the virtual environment
cd VirtualTryon

Windows:

venv\Scripts\activate  or .\venv312\Scripts\Activate.ps1

4. Install dependencies

pip install -r requirements.txt

5. Run the application

python app.py

Then open the local URL displayed in the terminal, usually:

http://127.0.0.1:5003

🚀 How It Works

1. Create an account or log in.
2. Select a clothing category.
3. Choose a garment.
4. Select the required size.
5. Use the live camera or upload an image.
6. The system detects the user's body position using MediaPipe.
7. OpenCV processes the image/video.
8. The selected clothing is positioned over the detected body.
9. The user can preview the virtual outfit.

🎯 Project Goal

The goal of this project is to provide an interactive virtual fitting room experience that allows users to preview clothing digitally before making a purchase.

🔮 Future Improvements

- Improve garment fitting accuracy
- Support more clothing types
- Improve body-size estimation
- Add better garment segmentation
- Add personalized size recommendations
- Improve real-time performance
- Deploy the application online

👩‍💻 Author

Ananya R

Computer Science & Engineering Student
