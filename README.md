# Destiny Engine 

An experimental AI-powered 3D web experience that generates illustrative career and financial scenarios. Estimates are for entertainment and are not financial advice.

## Features

* Interactive 3D crystal ball
* AI-generated career and wealth predictions
* University ranking integration
* MongoDB data storage and analytics
* Shareable prediction cards
* Responsive and animated interface

## Tech Stack

* **Frontend:** React, TypeScript, Three.js
* **Backend:** FastAPI, Python
* **AI:** Groq with Llama 3.1
* **Database:** MongoDB Atlas

## Setup

### Clone the repository

```bash
git clone https://github.com/aaditya3301/destiny-engine.git
cd destiny-engine
```

### Backend

```bash
cd backend
python -m venv venv
```

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

```bash
pip install -r requirements.txt
```

Create `backend/.env`:

```env
GROQ_API_KEY=your_groq_api_key
MONGODB_URI=your_mongodb_connection_string
DATABASE_NAME=destiny_engine
ADMIN_API_TOKEN=replace-with-a-long-random-token
SAVE_PREDICTIONS=false
```

Run the backend:

```bash
python -m uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm start
```

## Local URLs

* Frontend: `http://localhost:3000`
* Backend: `http://localhost:8000`
* API Docs: `http://localhost:8000/api/docs`

## Privacy and administration

The prediction endpoint sends profile inputs to the AI provider. Analytics storage is off by default; enable `SAVE_PREDICTIONS=true` only with an appropriate privacy notice and retention policy. New analytics omit names, age, IP addresses and user agents. Administrative diagnostics and analytics require `Authorization: Bearer <ADMIN_API_TOKEN>`. Existing database records are not modified by this change.

## License

Licensed under the MIT License.
