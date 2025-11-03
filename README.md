# smart-ai-insurance-claim-tracker
# 🧠 SmartClaim AI
### *AI-Powered Insurance Claim Automation using Firebase + Cloud Run + OCR + NLP*

---

## 🚀 Overview
**SmartClaim AI** is a full-stack intelligent automation system that digitizes and accelerates health insurance claim processing.  
By combining **Firebase** (for real-time UI & triggers), **Google Cloud Run** (for ML microservices), and **Hugging Face models** (for OCR & NLP), SmartClaim AI automatically extracts, validates, and classifies claim data from scanned or uploaded receipts, hospital bills, and insurance forms.

This project was built in **24 hours** for a hackathon to demonstrate how GenAI can streamline claim management for insurers and customers alike.

---

## 🧩 System Architecture

```
 User Uploads Image
        ↓
   Firebase Storage
        ↓ (Trigger)
   Cloud Function (onFileUpload)
        ↓ (POST Request)
   Cloud Run ML Backend (FastAPI + TrOCR)
        ↓
   OCR + NLP + Prediction
        ↓
   Firestore Database
        ↓
   Frontend Dashboard (Firebase Hosting)
```

---

## ⚙️ Features

| Component | Description |
|------------|--------------|
| 🏥 **OCR Extraction** | Uses Microsoft’s [TrOCR](https://huggingface.co/microsoft/trocr-small-printed) to read printed claim forms and receipts. |
| 📄 **NER Field Extraction** | (Optional next step) Named Entity Recognition (NER) extracts entities like *Policy No*, *Patient Name*, *Amount*, etc. |
| 🧠 **AI Prediction** | XGBoost or rule-based scoring to predict whether a claim is likely *Approved* or *Rejected*. |
| ☁️ **Cloud-Native Pipeline** | Firebase Storage triggers a Cloud Run service that processes data asynchronously. |
| 🖥️ **Frontend Dashboard** | Built in Firebase Studio / Make.Figma UI – supports login for User, Hospital, and Insurer roles. |

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | Firebase Hosting + HTML/CSS/JS (Figma Make generated UI) |
| **Database** | Firestore (Realtime Database for claim entries) |
| **Storage** | Firebase Cloud Storage |
| **Backend** | Cloud Run (FastAPI app using TrOCR model) |
| **ML Models** | [microsoft/trocr-small-printed](https://huggingface.co/microsoft/trocr-small-printed) |
| **Trigger Layer** | Firebase Cloud Functions (Node.js 22) |
| **Cloud Platform** | Google Cloud Platform (GCP) |

---

## 🧰 Folder Structure

```
smartclaim-ai/
├── firebase/
│   ├── functions/
│   │   ├── index.js              # Storage trigger → calls ML backend
│   └── public/                   # Frontend (generated via Figma)
│
├── smartclaim-ml-backend/
│   ├── main.py                   # FastAPI OCR backend
│   ├── requirements.txt
│   └── Dockerfile                # Cloud Run container
│
└── README.md
```

---

## 🔧 Setup & Deployment

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/smartclaim-ai.git
cd smartclaim-ai
```

### 2️⃣ Firebase Initialization
```bash
firebase init
# Enable: Firestore, Storage, Functions
```

Deploy frontend + backend:
```bash
firebase deploy --only hosting,firestore,storage
```

### 3️⃣ Cloud Run ML Backend
```bash
cd smartclaim-ml-backend
gcloud run deploy smartclaim-ml-backend   --source .   --region us-central1   --allow-unauthenticated   --timeout 900s
```

### 4️⃣ Connect Firebase to Cloud Run
Edit `/firebase/functions/index.js` and replace:
```js
const ML_API_URL = "https://smartclaim-ml-backend-xxxx.a.run.app/process";
```

Then:
```bash
firebase deploy --only functions
```

---

## 🧪 Testing the Flow

1. Go to **Firebase Console → Storage → uploads/**
2. Upload a file like:
   ```
   uploads/receipt.png
   ```
3. Run:
   ```bash
   firebase functions:logs --only onFileUpload --watch
   ```
4. Check Firestore → `claims` collection for auto-created entries.

---

## 📊 Example Output (Firestore Entry)

```json
{
  "fileUrl": "https://storage.googleapis.com/...",
  "ocr_text": "Care Health Hospital Claim Form",
  "fields": {
    "PatientName": "John Doe",
    "ClaimAmount": "₹50,000",
    "PolicyNo": "873462"
  },
  "prediction": "Approved",
  "timestamp": "2025-11-03T..."
}
```

---

## 🧠 Future Enhancements

- Integrate **LayoutLMv3** for document structure understanding  
- Add **GPT-based claim summary** & fraud detection  
- Include **multi-language OCR (Indic languages)**  
- Build **hospital and insurer dashboards** for claim validation & approval workflows  
- Add **real-time email/SMS notifications**

---


## 🏁 Hackathon Summary

- **Duration:** 24 hours  
- **Goal:** Build an end-to-end AI insurance claim automation prototype  
- **Outcome:** A fully functional pipeline from upload → OCR → NLP → database → dashboard  

---

## 📜 License
This project is licensed under the **MIT License** – free for educational and research use.
