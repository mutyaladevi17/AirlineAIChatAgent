# Airline AI Agent

An intelligent multi-modal AI-powered customer service agent for FlightAI airline that helps customers check flight ticket prices and allows authorized staff to update prices through a conversational text and audio interface.

## Features

- **Multi-Modal AI Agent**: Operates via both audio (speech-to-text and text-to-speech) and text to provide a seamless customer service experience
- **Dual LLM Architecture**: Employs two specialized LLMs—one for handling the main conversational chat, and another exclusively for finding a relevant, nearest, or normalized city that is available in the database
- **Tool Calling for Database Integration**: Leverages OpenAI's tool calling capabilities. This is highly applicable for enterprise use cases where the AI agent must securely access real-time data from a company database to accurately answer customer questions
- **Ticket Price Queries**: Customers can inquire about flight ticket prices to any destination
- **Secure Price Updates**: Authentication-protected functionality for authorized staff to update ticket prices
- **SQLite Database**: Persistent storage for ticket prices using SQLite

## Prerequisites

- Python 3.8 or higher
- OpenAI API key
- Hugging Face Access Token (`HF_TOKEN`)
- Permission to use the `openai/whisper-small` model on Hugging Face (ensure your account has accepted any necessary agreements on the model's page if applicable)
- Jupyter Notebook or JupyterLab (for running the notebook)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd LLM/AirlineAIAgent
```

2. Install required dependencies:
```bash
pip install openai python-dotenv gradio torch transformers huggingface_hub
```

3. Set up your environment variables:
   - Create a `.env` file in the project root directory
   - Add your API keys and tokens:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   HF_TOKEN=your_hugging_face_token_here
   ```

## Database Setup

The application uses an SQLite database (`prices_test.db`) to store ticket prices. The database should have a `prices` table with the following schema:

```sql
CREATE TABLE prices (
    departure_city TEXT NOT NULL,
    destination_city TEXT NOT NULL,
    price REAL NOT NULL,
    PRIMARY KEY (departure_city, destination_city)
);
```

The database file (`prices_test.db`) is automatically created when you first run the application if it doesn't exist. You can initialize it with sample data:

```python
import sqlite3

conn = sqlite3.connect('prices_test.db')
cursor = conn.cursor()
cursor.execute('''
    CREATE TABLE IF NOT EXISTS prices (
        departure_city TEXT NOT NULL,
        destination_city TEXT NOT NULL,
        price REAL NOT NULL,
        PRIMARY KEY (departure_city, destination_city)
    )
''')
cursor.execute('INSERT OR IGNORE INTO prices (departure_city, destination_city, price) VALUES (?, ?, ?)', ('new york','london', 699))
cursor.execute('INSERT OR IGNORE INTO prices (departure_city, destination_city, price) VALUES (?, ?, ?)', ('new york','tokyo', 1400))
cursor.execute('INSERT OR IGNORE INTO prices (departure_city, destination_city, price) VALUES (?, ?, ?)', ('new york','hyderabad', 2000))
conn.commit()
conn.close()
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook airline_ai_agent.ipynb
```

2. Run all cells in order (or use "Run All" from the Cell menu)

3. The Gradio interface will launch automatically in your browser

4. Start chatting with the AI agent!

## Authentication

The application includes authentication for price updates. The following users are pre-configured

| Username | Password | Role |
|----------|----------|------|
| admin | admin123 | Administrator |
| manager | manager456 | Manager |
| staff | staff789 | Staff |

**Note**: For production use, you should change these default credentials and consider implementing more secure authentication methods.

## Example Queries

### Customer Queries (No Authentication Required)
- "What's the ticket price from New York to London?"
- "How much does a ticket from San Francisco to Tokyo cost?"
- "I want to know the ticket prices from New York to all destinations"
- "Can you check flights from SF4?" (To test geographical normalization)

### Staff Queries (Authentication Required)
- "Change the ticket price from New York to London to $700"
- "Set the Tokyo ticket price from San Francisco to $1500"
- "Update the ticket price from New York to Paris to $800" (provides username and password)

### Complex Queries
- "Can you check the ticket price from New York to Hyderabad and only if it is more than Tokyo's ticket price, check the London ticket price"

## Project Structure

```
AirlineAIAgent/
├── airline_ai_agent copy.ipynb    # Main Jupyter notebook with multi-modal capabilities
├── prices_test.db             # SQLite database for ticket prices
├── .env                       # API keys and token details
└── README.md                  # This file
```

## How It Works

1. **User Input**: The user sends a message through the Gradio interface, either via text or voice audio.
2. **Audio Transcription**: If audio is provided, it is transcribed to text.
3. **City Normalization (LLM 1)**: When a city is mentioned, a dedicated geographic normalization LLM validates and matches the city to the nearest available option in the database.
4. **AI Processing (LLM 2)**: The main chat LLM processes the message and determines if a tool call is needed based on available functions.
5. **Tool Execution**: The application executes the appropriate tool to query the company database:
   - `get_ticket_price`: Queries the database for ticket prices across available cities.
   - `set_ticket_price`: Updates ticket prices (requires authentication).
6. **Response Generation**: The database results are sent back to the main LLM, which generates a natural language response.
7. **Multi-Modal Output**: The final response is delivered as text and also converted to speech using a Text-to-Speech model.

## Technologies Used

- **OpenAI API**: Multi-model usage for chat completion, tool calling, and Text-to-Speech (TTS)
- **Hugging Face `transformers`**: Used with PyTorch for local audio transcription (e.g., Whisper)
- **Gradio**: Web-based chat interface with text and audio support
- **SQLite**: Lightweight database for storing ticket prices
- **Python-dotenv**: Environment variable for API key management
- **Jupyter Notebook**: Interactive development environment

## Configuration

### Model Selection
The default model is `gpt-4o-mini`. You can change it by modifying the `MODEL` variable in the notebook:

```python
MODEL = "gpt-4o-mini"  # Change to "gpt-4", "gpt-3.5-turbo", etc.
```

### System Message
The AI agent's behavior is controlled by the system message. You can customize it in the notebook:

```python
system_message = """
You are a helpful assistant for an Airline called FlightAI.
Give short, courteous answers, no more than 1 sentence.
Always be accurate. If you don't know the answer, say so.
"""
```

## Security Considerations

**Important**: This is a demonstration project. For production use:

1. Change default authentication credentials
2. Implement proper password hashing (e.g., bcrypt)
3. Use environment variables for sensitive data
4. Add rate limiting to prevent abuse
6. Consider using a more secure database solution
7. Add input validation and sanitization

## Troubleshooting

### OpenAI API Key Issues
- Ensure your `.env` file is in the correct location
- Verify the API key is valid and has sufficient credits
- Check that `python-dotenv` is installed

### Database Issues
- Ensure SQLite is available (usually included with Python)
- Check file permissions for `prices.db`
- Verify the database schema matches the expected structure

### Gradio Interface Not Launching
- Try changing the port in the `launch()` function
- Ensure all dependencies are installed correctly

