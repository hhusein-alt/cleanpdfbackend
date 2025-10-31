# CleanPDF Backend API

FastAPI backend for removing watermarks from PDF files.

## Tech Stack

- **FastAPI** - Modern Python web framework
- **Uvicorn** - ASGI server
- **PyMuPDF (fitz)** - PDF processing
- **Python 3.10+**

## Local Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the server:
```bash
python app.py
```

Or with uvicorn directly:
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at `http://localhost:8000`

## Environment Variables

Create a `.env` file (optional):

```
ALLOWED_ORIGINS=http://localhost:3000,https://your-frontend.vercel.app
```

If not set, defaults to `http://localhost:3000,http://localhost:3001`

## API Endpoints

### POST /remove_watermark

Removes Gamma.app watermarks from a PDF file.

**Request:**
- Content-Type: `multipart/form-data`
- Body: `pdf_file` (PDF file)

**Response:**
- Success (200): PDF file with watermarks removed
- No watermarks found (200): JSON with message
- Error (400/500): JSON with error message

## Deployment to Render

1. Push this repository to GitHub
2. Create a new Web Service in Render
3. Connect your GitHub repository
4. Settings:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app:app --host 0.0.0.0 --port $PORT`
   - **Environment:** Python 3
5. Add environment variable:
   - `ALLOWED_ORIGINS` = `https://your-frontend.vercel.app`
6. Deploy!

## Configuration

The backend currently supports removing watermarks from `gamma.app` domain. To change the target domain, modify the `target_domain` parameter in `watermark_detector.py` and `watermark_remover.py`.

## License

MIT

