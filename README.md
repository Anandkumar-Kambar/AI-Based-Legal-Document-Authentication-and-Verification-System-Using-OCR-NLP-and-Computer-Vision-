# AI-Based-Legal-Document-Authentication-and-Verification-System-Using-OCR-NLP-and-Computer-Vision-
This AI system automatically verifies legal document authenticity using Computer Vision, CNNs, and NLP. It detects forged seals, signatures, and tampered text, achieving 93–97% accuracy. The system generates a verification report and includes an option for manual review for uncertain cases
The AI-Based Legal Document Verification System (DVA) is a hybrid deep-learning and NLP solution designed to authenticate and detect forgery in legal documents such as:

Aadhaar Cards

Rental Agreements

Certificates

Any scanned legal or identity document

The system performs visual, structural, and semantic verification using:

🧠 MobileNetV2 CNN – detects forged signatures, seals, and stamp tampering

📄 OCR (Tesseract) – extracts text from document images

🗣️ NLP (spaCy) – checks clause similarity, detects text manipulation

🖼️ OpenCV – preprocessing (denoising, thresholding, cropping, enhancing)

📊 Final Weighted Scoring Model – outputs Authentic, Suspicious, or Forged

#The project also includes:

👤 Client Dashboard – upload documents, receive instant verification

🛡️ Admin Dashboard – view system accuracy, visitor count, manual verification requests

🤖 Interactive Chatbot – guides the user step-by-step

📑 PDF Verification Report Generator

📝 Manual Verification Request System

📈 Model Evaluation Folder – shows accuracy graphs and metrics

🧾 SQLite database – user login, document logs, manual verification records

