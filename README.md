# Orbit of Organizational Energy

This project visualizes the "Orbit of Organizational Energy" using Three.js.

## Structure

- `index.html`: The main visualization entry point.
- `netlify/functions/get_insights.js`: Serverless function for AI insights (Gemini API).
- `package.json`: Dependencies for the Netlify function.

## Running Locally

1.  Install dependencies:
    ```bash
    npm install
    ```

2.  Run with Netlify Dev (recommended for API support):
    ```bash
    netlify dev
    ```
    Or simply open `index.html` in a browser (AI features may not work without the backend).

## Configuration

Ensure you have the `GEMINI_API_KEY` environment variable set for the Netlify function to work.
