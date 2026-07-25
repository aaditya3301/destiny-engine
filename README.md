# Destiny Engine 

An AI-powered 3D web application that predicts users’ career and financial potential through an interactive crystal ball experience.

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
git clone <your-repository-url>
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
* API Docs: `http://localhost:8000/docs`

## License

Licensed under the MIT License.
