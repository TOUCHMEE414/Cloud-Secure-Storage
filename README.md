# Cloud-Secure-Storage
Cybersecurity project: Cloud Secure File Storage With AES Encryption
# 🔐 Cloud Secure File Storage with AES Encryption

A cybersecurity project that securely stores files by applying *AES-256 encryption before uploading* to a simulated cloud environment.  
Even if the storage is compromised, attackers only see encrypted data.

---

## ⭐ What is Unique in My Project (2 Marks)

✅ Implemented *AES-256 encryption with password-based key derivation (PBKDF2)*  
✅ Added *GUI desktop application (Tkinter)* for easy use  
✅ Developed a *web-based cloud interface (Flask + Bootstrap)*  
✅ Designed a *cyber-themed dashboard UI* with:

- Glassmorphism design
- Neon buttons
- File listing panel
- Typing animation

✅ Implemented *local cloud simulation* with separate:

- storage/ (encrypted files)
- decrypted/ (output files)

✅ Custom encryption workflow:
PBKDF2 → Key Derivation → AES → Fernet Encryption → Secure Storage

✅ Improved user experience with:

- GUI notifications
- Web upload/download system
- File list dashboard

This makes the project more advanced than a basic encryption script ✅

---

## 🚀 Project Overview

This system allows users to:

✅ Upload files  
✅ Encrypt them using AES-256  
✅ Store them securely in cloud storage (local simulation)  
✅ Download encrypted files  
✅ Decrypt them with a password

---

## 🖥 Interfaces Included

| Interface | Status |
|-----------|--------|
| Command Line (CLI) | ✅ |
| Desktop GUI (Tkinter) | ✅ |
| Web Interface (Flask) | ✅ |
| Fancy Cyber UI | ✅ |

---

## 🛡 Features

✅ AES-256 encryption  
✅ Password-based encryption  
✅ Secure file storage  
✅ GUI App  
✅ Cloud-style website  
✅ File dashboard  
✅ Decryption system  
✅ Local cloud simulation  
✅ Attractive UI

---

## 🧠 Architecture


User → GUI / Web / CLI
        ↓
   Password Input
        ↓
   PBKDF2 Key Derivation
        ↓
   AES-256 Encryption (Fernet)
        ↓
   Encrypted Storage (storage/)


---

## 🛠 Technologies Used

- Python
- Flask
- Tkinter
- Cryptography (Fernet / AES)
- Bootstrap 5
- HTML/CSS

---

## 📂 Project Structure


Cloud-Secure-Storage/
 ┣ src/
 ┃ ┣ crypto.py
 ┃ ┗ gui_app.py
 ┣ storage/
 ┣ decrypted/
 ┣ templates/
 ┃ ┗ index.html
 ┣ main.py
 ┣ app.py
 ┣ requirements.txt


---

## 🧩 How to Run

### ✅ 1. Install dependencies


pip install -r requirements.txt


### ✅ 2. Run CLI version


python main.py


### ✅ 3. Run GUI version


python -m src.gui_app


### ✅ 4. Run Website


python app.py


Open browser:


http://127.0.0.1:5000


---

## 🖼 Screenshots (Add after uploading)


![Website Screenshot](screenshots/web.png)
![GUI Screenshot](screenshots/gui.png)


---

## 🔐 Encryption Method

This project uses:

✅ PBKDF2HMAC Key Derivation  
✅ SHA-256 hashing  
✅ Random Salt  
✅ AES-256 symmetric encryption  
✅ Fernet encryption wrapper

---

## 🚧 Future Improvements

✅ Add user login system  
✅ Upload to real cloud (Firebase / AWS)  
✅ File sharing with keys  
✅ Virus scanning before upload  
✅ QR-code password recovery

---

## ✅ Conclusion

This project demonstrates:

✅ Practical cloud security  
✅ Real encryption workflow  
✅ Multiple user interfaces  
✅ Secure file handling

It can be extended into a real cloud storage product.

---

## 👤 Developer

*Bhoumik Kumar Das* 
*250301120323*
*SEC-F*
