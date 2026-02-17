# Boat Harvester

A local-first data extraction tool that turns browser content into structured Notion database entries using a local LLM.

## Architecture

This project consists of three main components:

1.  **Chrome Extension ("The Grabber")**
    *   Adds a "Save to Notion" button to boat listing pages (e.g., YachtWorld).
    *   Captures the raw HTML/text of the active tab.
    *   Sends the data to a local server.

2.  **Local Desktop Server ("The Brain")**
    *   A lightweight server (Node.js/Python) running on `localhost`.
    *   Receives raw page data from the extension.
    *   **LLM Processing:** Uses a local LLM (via Ollama/Llama.cpp) to extract structured data (Price, Year, Make, Model, Length, Location, Engine Hours) from the raw HTML.
    *   Sanitizes and formats the data into JSON.

3.  **Notion Integration**
    *   Takes the structured JSON from the local server.
    *   Uses the Notion API to create a new page in a specific "Boats" database.
    *   (Optional) Uploads images or saves key specs as properties.

## Workflow

1.  **Browse:** User visits a boat listing on YachtWorld (or similar sites).
2.  **Click:** User clicks the extension icon/button.
3.  **Process:** 
    *   Extension sends HTML to Local Server.
    *   Local Server asks Local LLM to "Extract specs".
    *   Local Server sends structured specs to Notion API.
4.  **Verify:** User sees the new entry in their Notion database.

## Tech Stack (Planned)

*   **Frontend:** HTML/JS (Chrome Extension Manifest V3)
*   **Backend:** Node.js (Express) or Python (FastAPI)
*   **AI:** Local LLM (Mistral, Llama 3, etc.) via Ollama
*   **Database:** Notion API

## Why This Approach?

*   **Anti-Scraping Resistant:** Uses the user's actual browser session, mimicking human behavior perfectly.
*   **Privacy:** Raw data processing happens locally; only structured data leaves the machine.
*   **Cost:** Zero token costs for extraction (runs on local CPU/GPU).
