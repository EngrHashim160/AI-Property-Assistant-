# AI Property & Weather Assistant (n8n)

## Project Overview

This project is an AI-powered assistant built with **n8n**, capable of
understanding natural language queries related to **property searches**
and **weather information**. It intelligently routes user requests,
queries a **Supabase database for real estate listings**, and calls a
**weather API** when weather-related queries are detected.

The system also includes **session-based memory and caching**, enabling
contextual conversations such as asking for weather in the same city
mentioned earlier.

------------------------------------------------------------------------

## Key Features

-   🧠 **AI Intent Detection** using an LLM (Groq / Gemini)
-   🏠 **Property Search Engine** connected to Supabase
-   🌦 **Weather API Integration**
-   💬 **Chat-based interface** via n8n Chat Trigger
-   ⚡ **Caching System** to avoid repeated database queries
-   🧾 **Structured JSON parsing** from AI outputs
-   🔀 **Router logic** to separate property vs weather queries
-   🧩 **Context-aware conversations** (e.g., "What's the weather
    there?")

------------------------------------------------------------------------

## Workflow Architecture

The workflow consists of the following main components:

1.  **Chat Trigger**
    -   Receives user messages.
2.  **Intent Detection (AI Agent)**
    -   Determines whether the user query is about:
        -   Property Search
        -   Weather Information
3.  **Property Search Flow**
    -   Extract property parameters (city, price, bedrooms, etc.)
    -   Build database query
    -   Fetch results from Supabase
    -   Cache results per session
    -   Format and return listings
4.  **Weather Flow**
    -   Extract or resolve city
    -   Call Weather API
    -   Format weather response

------------------------------------------------------------------------

## Technologies Used

-   **n8n** -- Workflow automation
-   **Groq / Gemini LLM** -- Intent detection and structured extraction
-   **Supabase (PostgreSQL)** -- Property database
-   **Weather API** -- Real-time weather data
-   **JavaScript Nodes** -- Query building, caching, formatting

------------------------------------------------------------------------

## Example Queries

Property Queries: - "I need an apartment in New York" - "Show me villas
in Miami under \$6000" - "Any apartments with 2 bedrooms?"

Weather Queries: - "What's the weather in Chicago?" - "What is the
weather like there today?"

------------------------------------------------------------------------

## Example Response

    Great news! I found these apartments in New York:

    1️⃣ Apartment — $2500 — 2 bedrooms  
    Amenities: Gym, Pool  

    2️⃣ Apartment — $3200 — 3 bedrooms  
    Amenities: Parking  

------------------------------------------------------------------------

## Project Structure

    Router Layer
     ├── Intent Detection
     └── Query Routing

    Property Layer
     ├── Parse Property JSON
     ├── Build Query
     ├── Supabase Query
     ├── Cache Handling
     └── Format Results

    Weather Layer
     ├── Extract City
     ├── Resolve Context City
     ├── Weather API Call
     └── Format Weather Response

------------------------------------------------------------------------

## Future Improvements

-   Add **vector search for property descriptions**
-   Support **map-based results**
-   Add **user preference memory**
-   Implement **semantic caching**
-   Deploy as a **public chatbot interface**

------------------------------------------------------------------------

## Author

Built using **n8n automation and AI tools** as part of an AI workflow
project.
