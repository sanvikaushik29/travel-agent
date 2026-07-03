# Travel Assistant RAGBot

An AI-powered travel assistant built with Streamlit, LangChain, and Google Gemini. It combines document-based question answering (RAG), live web search, weather lookup, flight and hotel search, itinerary generation, and language translation in a single application. User history is stored locally using SQLite.

## Features

| Module                  | Description                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| 📄 Document Search      | Upload a travel PDF and ask questions using Gemini embeddings and ChromaDB with keyword fallback |
| 🌐 Travel Search        | Web search and weather lookups summarized by Gemini                                              |
| ✈️ Flight Search        | One-way flight search using the Amadeus API                                                      |
| 🏨 Hotel Search         | Hotel search by city with option to save favorites                                               |
| 🗓️ Itinerary Generator | Generate day-by-day travel itineraries based on destination, duration, interests, and budget     |
| 🌍 Language Translator  | Translate between multiple languages with travel phrase support and history                      |
| 💾 Saved Data           | View previous searches, itineraries, flights, hotels, and translations                           |
| 🔑 API Management       | Validate and track API usage                                                                     |

Tech Stack
 Frontend: Streamlit
 LLM and Embeddings: Google Gemini (`gemini-2.0-flash`, `text-embedding-004`)
 Vector Database: ChromaDB
 Web Search: DuckDuckGo Search
 PDF Parsing: pdfplumber
 Flights and Hotels: Amadeus API
 Weather: OpenWeatherMap
 Database: SQLite

Prerequisites
* Python 3.10 or higher
* Google AI Studio API key (required)
* OpenWeatherMap API key (optional)
* Amadeus API Client ID and Secret (optional)

Installation
git clone https://github.com/sanvikaushik29/travel-agent.git
cd travel-agent

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

Windows:
venv\Scripts\activate

Configuration:
Create a `.streamlit/secrets.toml` file:
GOOGLE_API_KEY = "your-gemini-api-key"
OPENWEATHER_API_KEY = "your-openweather-api-key"
AMADEUS_CLIENT_ID = "your-amadeus-client-id"
AMADEUS_CLIENT_SECRET = "your-amadeus-client-secret"
Do not commit this file to GitHub.

Running the Application:
streamlit run app.py

Project Structure
├── app.py
├── requirements.txt
├── .streamlit/
│   └── secrets.toml
├── chroma_db/
└── travel_assistant.db
 
License:
MIT License.
