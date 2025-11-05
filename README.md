# DocsAutomator MCP Server

Model Context Protocol (MCP) server for DocsAutomator API integration.

## Features

- Create documents from templates with dynamic data
- List available automations
- Full DocsAutomator API wrapper

## Endpoints

### POST /create_document
Create a new document from a template.

**Request Body:**
```json
{
  "docId": "your_automation_id",
  "documentName": "Invoice 2025-001",
  "data": {
    "customer_name": "Acme Corp",
    "invoice_number": "INV-2025-001",
    "total_amount": "1500.00"
  }
}
```

**Response:**
```json
{
  "pdfUrl": "https://...",
  "googleDocUrl": "https://...",
  "savePdfGoogleDriveFolderId": "..."
}
```

### GET /get_automations
List all available DocsAutomator automations.

## Environment Variables

- `DOCSAUTOMATOR_API_KEY`: Your DocsAutomator API key

## Deployment

### Railway
1. Push this repo to GitHub
2. Create new Railway project from GitHub repo
3. Add environment variable `DOCSAUTOMATOR_API_KEY`
4. Railway will auto-detect and deploy

### Local Development
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

## API Documentation

Once deployed, visit `/docs` for interactive API documentation.

## Author

Created for Manus AI integration with DocsAutomator.
