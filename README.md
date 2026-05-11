# Receipt Scanner — AI Intern Assessment

A web app that uses Google Gemini AI to extract structured data from receipt images and auto-fill a review form.

## Live Demo

Deployed on Replit: [https://receipt-extractor--lynaibrahim97.replit.app/]

## Features

- Upload a receipt image (drag-and-drop or click to browse)
- Gemini AI extracts Merchant Name, Date, Total Amount, and Currency
- Auto-filled editable form — correct any mistakes before submitting
- Submit saves entries to localStorage (persists across sessions)
- Submission history with Edit and Delete per entry
- Copy extracted data to clipboard

## Tech Stack

- **Frontend:** React + Vite, Tailwind CSS, shadcn/ui, react-hook-form, Zod
- **Backend:** Node.js, Express 5
- **AI:** Google Gemini 2.5 Flash (`gemini-2.5-flash`)
- **API design:** Contract-first OpenAPI spec with Orval codegen

## AI Model & Prompt

**Model used:** `gemini-2.5-flash`

**Prompt sent to the model:**

```
You are a receipt data extraction assistant.
Analyze the provided receipt image and extract the following fields:
1. merchantName: The name of the store, restaurant, or business
2. date: The transaction date (preserve original format if possible)
3. totalAmount: The total amount charged (numbers and decimal only, e.g. "24.99")
4. currency: The currency code or symbol (e.g. "USD", "$", "EUR", "€")
5. rawText: A brief summary of what you see on the receipt

Return ONLY a valid JSON object with exactly these keys: merchantName, date, totalAmount, currency, rawText.
If a field cannot be determined from the image, use null for that field.
Do not include any explanation or markdown, just the raw JSON.
```

The receipt image is sent as a base64-encoded inline image alongside the prompt. The API call is made server-side to keep credentials secure.

## How to Run Locally

### Prerequisites

- Node.js 18+
- pnpm (`npm install -g pnpm`)
- A Google Gemini API key (get one free at [aistudio.google.com](https://aistudio.google.com))

### Setup

```bash
# Clone the repo
git clone https://github.com/your-username/receipt-scanner.git
cd receipt-scanner

# Install dependencies
pnpm install

# Set environment variables
cp .env.example .env
# Add your Gemini API key to .env
```

### Environment Variables

Create a `.env` file in the root with:

```
AI_INTEGRATIONS_GEMINI_API_KEY=your_gemini_api_key_here
AI_INTEGRATIONS_GEMINI_BASE_URL=https://generativelanguage.googleapis.com
```

### Run

```bash
# Start the API server (port 8080)
pnpm --filter @workspace/api-server run dev

# In a separate terminal, start the frontend (port 5173)
pnpm --filter @workspace/receipt-scanner run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Project Structure

```
├── artifacts/
│   ├── api-server/          # Express backend
│   │   └── src/routes/receipt/  # Gemini extraction route
│   └── receipt-scanner/     # React + Vite frontend
│       └── src/pages/Home.tsx   # Main UI
├── lib/
│   ├── api-spec/openapi.yaml    # API contract (source of truth)
│   ├── api-client-react/        # Generated React Query hooks
│   └── api-zod/                 # Generated Zod validation schemas
```
