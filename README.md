# BYTE X — CDR & IPDR Forensic Analytics (Phase 1)

BYTE X is a local-first data-ingestion and analysis starter for Call Detail Record (CDR) and Internet Protocol Detail Record (IPDR) datasets. It provides a FastAPI backend, SQLite storage, CSV/XLSX upload, normalized record fields, basic dashboard metrics, filtering, CSV export, and a React + TypeScript dashboard.

> **Responsible-use notice:** Use the included synthetic examples or records you are legally authorized to access and process. This project is a development starter, not a certified law-enforcement, investigative, or evidentiary system.

## Features

- Import CSV and XLSX datasets through the API/dashboard
- Normalize common CDR/IPDR column aliases
- Retain unrecognized source columns in the original-row data
- Store imported records locally in SQLite
- View dashboard metrics and filter records
- Export filtered records to CSV
- Load the included synthetic CDR and IPDR sample datasets

## Project structure

```text
BYTE-X/
├── backend/
│   ├── app/                 # FastAPI application, models, schemas and ingestion
│   ├── sample_data/         # Synthetic CDR/IPDR CSV examples
│   └── requirements.txt
├── frontend/
│   ├── src/                 # React + TypeScript UI
│   ├── package.json
│   └── vite.config.ts
├── .github/                 # Issue and pull-request templates
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

## Requirements

- Python 3.10 or newer
- Node.js 20 or newer and npm
- Windows, macOS, or Linux

## Run locally

### 1. Start the backend

**Windows PowerShell**

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

**macOS / Linux**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend URLs:
- API: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs

### 2. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The frontend uses `http://127.0.0.1:8000` by default. Set `VITE_API_URL` if your backend runs at a different address.

If PowerShell blocks `npm.ps1`, use `npm.cmd install` and `npm.cmd run dev` from PowerShell.

## Sample datasets

The following files contain generated synthetic examples, not real subscriber or network records:

- `backend/sample_data/synthetic_cdr.csv`
- `backend/sample_data/synthetic_ipdr.csv`

Use the dashboard's **Load demo data** action or upload a sample file.

## Normalized fields

The ingestion layer supports these normalized fields where present in the source: `record_type`, `record_id`, `source_id`, `destination_id`, `start_time`, `end_time`, `duration_seconds`, `bytes_in`, `bytes_out`, `cell_id`, `imei`, `imsi`, and `event_type`. Common aliases are mapped during ingestion; unknown columns are retained in the original-row JSON.

## Data storage and limitations

- SQLite is used for straightforward local development. The database is created locally at `backend/byte_x.db`.
- Uploaded file names are reduced to their basename and uploads are limited to 20 MB.
- PostgreSQL migration, authentication, multi-user role-based access control, production key management, immutable evidence storage, formal chain-of-custody workflows, and production hardening are not included in this phase.
- Do not treat dashboard output as proof of identity, attribution, or wrongdoing. Validate source integrity and interpretations independently.

## Roadmap

Potential future work includes automated tests, PostgreSQL support, authentication and authorization, audit logging, stronger evidence-handling controls, and deployment documentation. These are not implemented features in Phase 1.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Security

Please read [SECURITY.md](SECURITY.md). Do not publish real personal, subscriber, location, or investigative data in issues or pull requests.

## License

No open-source license has been added yet. Unless a license is added, normal copyright restrictions apply; do not assume that others may reuse, modify, or distribute this project.
