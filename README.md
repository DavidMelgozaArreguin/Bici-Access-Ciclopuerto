# Bici-Access | Ciclopuerto CUCEI

A web application for managing bicycle access and registration at the CUCEI bicycle parking facility.

The project provides a web interface built with React and Vite, supported by a Python API and MongoDB database.

## Technologies

**Frontend**
- React 18
- Vite
- React Router
- JavaScript
- CSS

**Backend**
- Python
- FastAPI
- Uvicorn

**Database**
- MongoDB
- MongoDB driver

## Requirements

- Python 3.10 or newer.
- Node.js and npm.
- MongoDB local instance or MongoDB Atlas account.

## Installation

### 1. Download the repository

```bash
git clone https://github.com/DavidMelgozaArreguin/Bici-Access-Ciclopuerto.git
cd Bici-Access-Ciclopuerto
```

### 2. Configure the backend

Navigate to the backend directory:

```powershell
cd backend
```

Create a Python virtual environment:

```powershell
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
pip install -r requirements.txt
```

Create your environment file:

```powershell
Copy-Item .env.example .env
```

Configure your MongoDB connection in `.env`:

```env
MONGO_URI=your_mongodb_connection_string
DB_NAME=ciclopuerto_db
```

Replace the example values with your own database configuration.

### 3. Start the backend

From the `backend` directory, run:

```powershell
uvicorn app.main:app --reload
```

The API will be available at:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

### 4. Configure and start the frontend

Open a second terminal in the project root directory.

Install the frontend dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

Vite will provide a local URL, usually:

`http://localhost:5173`

If needed, configure the API address through the frontend environment variable `VITE_API_URL`. By default, the application uses `http://localhost:8000`.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the frontend development server. |
| `npm run build` | Builds the frontend for production. |
| `npm run preview` | Previews the production build. |
| `npm run lint` | Runs ESLint checks. |

## Project Structure

```text
Bici-Access-Ciclopuerto/
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
│
├── public/
├── src/
│   ├── pages/
│   ├── styless/
│   ├── App.jsx
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## Security

- Configure your own database credentials.
- Keep `.env` files private.
- Never commit database credentials, secret keys, or personal configuration files.
- Local virtual environments and uploaded files should not be included in the repository.