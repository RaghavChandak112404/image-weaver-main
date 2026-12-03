# Image Captioning Project

An AI-powered web application that generates natural language captions for uploaded images using a deep learning CNN + LSTM architecture.

## How It Works

1. **Feature Extraction (CNN):** An **InceptionV3** model extracts a 2048-dimensional feature vector from each uploaded image (`299x299` RGB).
2. **Sequence Generation (LSTM):** A Keras **Embedding + LSTM** decoder (`backend/model.py`) merges the image features with the generated word sequence (`startseq` → predicted tokens → `endseq`, max length 34) using trained weights (`backend/model.h5`) and a word tokenizer (`backend/tokenizer.pkl`).
3. **Web Interface:** A React + TypeScript frontend lets users upload an image, preview it, and request a caption from the Flask API.

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query
- **Backend:** Python, Flask, Flask-CORS, TensorFlow / Keras, Pillow, NumPy

## Project Structure

```text
├── backend/
│   ├── app.py              # Flask API server (/predict_caption)
│   ├── model.py            # CNN + LSTM Keras model definition
│   ├── model.h5            # Trained captioning model weights
│   ├── tokenizer.pkl       # Fitted word tokenizer
│   ├── requirements.txt    # Python dependencies
│   ├── Dockerfile          # Docker config for Hugging Face Spaces (port 7860)
│   ├── train.py            # Local training script
│   └── train_colab.ipynb   # Google Colab training notebook
├── src/
│   ├── pages/
│   │   ├── HomePage.tsx    # Landing page (/)
│   │   ├── CaptionPage.tsx # Image upload & captioning UI (/caption)
│   │   └── AboutPage.tsx   # Project details (/about)
│   └── components/         # Layout & shadcn/ui components
└── package.json            # Frontend scripts and dependencies
```

## Running Locally

### 1. Start the Backend (Port 5000)

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Wait for InceptionV3 and the caption model weights to finish loading. The server listens on `http://localhost:5000`.

### 2. Start the Frontend (Port 8080)

In a second terminal at the repository root:

```powershell
npm install
npm run dev
```

Open `http://localhost:8080` in your browser.

### Environment Variables

- `VITE_API_URL` *(optional)* — Base URL of the backend API (defaults to `http://localhost:5000`).

## API Reference

- **`POST /predict_caption`**
  - **Body:** `multipart/form-data` with an `image` file field.
  - **Response (`200 OK`):**
    ```json
    {
      "caption": "A dog running through the grass"
    }
    ```

## Scripts

- `npm run dev` — Start Vite dev server on port `8080`
- `npm run build` — Build production bundle to `dist/`
- `npm run test` — Run Vitest unit tests
- `npm run lint` — Run ESLint
