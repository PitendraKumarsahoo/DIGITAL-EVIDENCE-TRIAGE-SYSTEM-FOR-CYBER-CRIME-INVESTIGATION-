# Digital Evidence Triage System for Cyber Crime Investigation

An intelligent, multi-service digital forensics and evidence management platform designed for cyber crime investigation cells across districts. The system provides automated OCR text extraction, audio transcription, machine-learning-based suspicious keyword scoring, jurisdiction-based role scoping (30 Odisha police districts), case timeline tracking, and automated PDF report export.

---

## 🏛 System Architecture

The application is structured into three integrated microservices and a central relational database:

```
├── backend/                                   # Spring Boot (Java 22, Maven)
│   ├── src/main/java/com/crimeevidence/       # REST API, Security (JWT), Business Logic
│   ├── src/main/resources/                    # application.properties
│   └── Dockerfile                             # Production Docker container for Render/Cloud
│
├── Dcrimeevidence-frontend/
│   └── crimeevidence-frontend/                # Next.js 16 (React 19, Tailwind CSS)
│       ├── src/app/                           # Dashboard, Case details, Analytics, Admin
│       └── src/lib/auth.ts                    # JWT Auth & dynamic API URL routing
│
├── Dcrimeevidence-ai-ml/                      # Python (Flask, EasyOCR, Scikit-Learn)
│   ├── app.py                                 # OCR & Suspicion ML Scoring Endpoints
│   ├── model_training/                        # Trained models (.pkl) & training scripts
│   └── suspicion_model.pkl                    # Pretrained Triage Classifier
│
└── database/
    └── crimeevidence_dump.sql                 # MySQL schema and seed data
```

---

## 🚀 Technology Stack

- **Frontend**: Next.js 16.3, React 19, Tailwind CSS, Recharts
- **Backend API**: Java 22, Spring Boot 4.1, Spring Data JPA, Spring Security, JJWT, iText7, PDFBox
- **AI / ML Service**: Python 3.13, Flask, EasyOCR, Scikit-learn, Joblib
- **Database**: MySQL 8.0+

---

## 🔑 Default Credentials (Seed Data)

| Username | Password | Role | Scope |
| :--- | :--- | :--- | :--- |
| `admin` | `Demo@123` | `admin` | Full systemic access across all 30 districts |
| `investigator_khordha` | `Demo@123` | `investigator` | Khordha District Cyber Cell |
| `investigator_cuttack` | `Demo@123` | `investigator` | Cuttack District Cyber Cell |
| `investigator_ganjam` | `Demo@123` | `investigator` | Ganjam District Cyber Cell |
| `investigator` | `Demo@123` | `investigator` | Inspector Das (Khordha) |

---

## ☁️ Deployment Guide

### 1. Cloud MySQL Database (e.g. TiDB Cloud / Aiven)
1. Create a free cluster on [TiDB Cloud](https://tidbcloud.com) or [Aiven](https://aiven.io).
2. Create database `crimeevidence`.
3. Import `database/crimeevidence_dump.sql` to populate initial cases and users.

### 2. Backend on Render
1. Create a new **Web Service** on [Render](https://render.com).
2. Connect this repository.
3. Set **Root Directory** to `backend`.
4. Set **Environment** to `Docker` (uses `backend/Dockerfile`).
5. Configure Environment Variables:
   - `SPRING_DATASOURCE_URL`: `jdbc:mysql://<cloud-db-host>:4000/crimeevidence?sslMode=VERIFY_IDENTITY`
   - `SPRING_DATASOURCE_USERNAME`: `<db-user>`
   - `SPRING_DATASOURCE_PASSWORD`: `<db-password>`
   - `PORT`: `8080`
   - `GEMINI_API_KEY`: `<your-gemini-key>`

### 3. Frontend on Vercel
1. Import this repository into [Vercel](https://vercel.com).
2. Set **Root Directory** to:
   `Dcrimeevidence-frontend/crimeevidence-frontend`
3. Framework Preset: `Next.js`
4. Add Environment Variable:
   - `NEXT_PUBLIC_API_URL`: `https://<your-render-backend-url>.onrender.com`
5. Click **Deploy**.

---

## 💻 Local Development

### 1. Start AI/ML Service
```bash
cd Dcrimeevidence-ai-ml
python app.py
# Runs on http://localhost:5000
```

### 2. Start Spring Boot Backend
```bash
cd backend
mvn spring-boot:run
# Runs on http://localhost:8080
```

### 3. Start Frontend
```bash
cd Dcrimeevidence-frontend/crimeevidence-frontend
npm run dev
# Runs on http://localhost:3000
```
