# European Nature Tourism Chatbot

A Python command-line chatbot I built on my own initiative in May 2026. It uses the Anthropic API (Claude Haiku 4.5) to recommend lesser-known nature sites in Europe, such as natural parks, lakes and viewpoints. Each reply is written in the official language of the country being recommended.

## How it works

All of the logic is in `chatbot.py`.

### The system prompt

The model's behaviour is set by the `system_prompt` string, which is passed to the API as the `system` parameter on every call. In summary, it tells the model to:

- act as an expert on European nature tourism
- recommend only hidden gems, not tourist hotspots
- write the entire reply in the official language of the recommended country, and never use English, even partly
- keep the reply under 7 words
- follow two worked examples, one for France and one for Slovenia:
  `'Gorges du Verdon, beauté sauvage et cristalline.'` and
  `'Triglavski narodni park, nedotaknjena gorska narava.'`
- never break character or explain its answers

The instruction to recommend only hidden gems is what steers the model away from well-known sites. The language rule is stated twice, once positively ("exclusively in the official language") and once as a prohibition ("never use English"). The two examples show the expected format: a place name followed by a short description in that country's language.

### Settings chosen for short, consistent answers

The API call in `chatbot.py` uses:

- `model="claude-haiku-4-5-20251001"`
- `temperature=0.0`, so the same question gets the same answer as far as possible
- `max_tokens=50`, a hard cap with room for a 7-word reply, so answers can't run long

I chose these settings deliberately to get consistent, short, low-cost answers.

### Conversation context

The conversation is kept in a Python list called `messages`. On each turn the program:

1. appends the user's input as `{"role": "user", "content": ...}`
2. sends the whole `messages` list to `client.messages.create`, along with `system_prompt`
3. appends the model's reply as `{"role": "assistant", "content": ...}`

Because the full list is sent on every call, the model sees all earlier turns. The history is held in memory only and is lost when the program exits.

When you type `quit`, the program prints the full message history. This is a learning and debugging aid: it shows exactly what was sent to the API.

### API key handling

The API key is never written in the code. `load_dotenv()` from `python-dotenv` reads a local `.env` file into environment variables, and `anthropic.Anthropic()` picks up `ANTHROPIC_API_KEY` from the environment automatically. `.env` is listed in `.gitignore`, so the key is not committed to the repository.

## Example conversation

A real exchange from the current version:

```
You: Where should I go in Portugal?
Bot: Peneda-Gerês, natureza selvagem e intocada.

You: What about somewhere in Poland?
Bot: Białowieża, pierwotny las europejski, niesamowity.
```

## Setup and run

Requires Python 3 and an Anthropic API key.

1. Clone the repository and move into it.
2. Create a virtual environment: `python -m venv venv`
3. Activate it:
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Create a file called `.env` in the project folder containing:
   `ANTHROPIC_API_KEY=your-key-here`
6. Run: `python chatbot.py`
7. Type `quit` to exit.

## Design choices and limitations

- **Claude Haiku 4.5:** I chose this model for speed and low cost.
- **No external data source:** all recommendations come from the model's own knowledge. Nothing checks whether a site is really lesser-known, open or correctly named. In the example above, both sites are national parks that some travellers would already know, so the "hidden gem" instruction is only partly reliable.
- **No error handling:** if the API call fails (for example a network error or a missing key), the program stops with a traceback.
- **No tests yet.**

## Possible next steps

- Add a small test that checks the language-matching behaviour, for example that a question about Poland gets a reply in Polish and not English.
- Use a curated data source of lesser-known sites, so recommendations do not rely only on the model's knowledge.
- Handle API errors so a failed call shows a clear message instead of a traceback.
