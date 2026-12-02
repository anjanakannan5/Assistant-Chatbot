# 🤖 Assistant Chatbot
### A Python-Based Rule-Driven Conversational Assistant

Assistant Chatbot is a lightweight conversational application developed using Python. It simulates human-like conversations by identifying keywords in user messages, calculating response probabilities, and selecting the most appropriate predefined response.

The chatbot uses a simple text-processing and response-matching mechanism to recognize common conversational inputs such as greetings, questions, appreciation, requests for help, and farewell messages.

With emoji-enhanced responses and randomized fallback messages, the application provides a simple and interactive command-line chatting experience.

## ✨ Key Features

- **Keyword-Based Recognition:** Identifies relevant keywords from user messages to understand common conversational inputs.
- **Response Probability Scoring:** Calculates a matching score between user messages and predefined response keywords.
- **Required Word Matching:** Uses required keywords to improve response selection and reduce incorrect matches.
- **Predefined Conversational Responses:** Handles greetings, questions, appreciation, help requests, and other common interactions.
- **Emoji Integration:** Uses emoji shortcodes to make chatbot responses more expressive.
- **Randomized Fallback Responses:** Generates varied responses when the chatbot cannot recognize an input.
- **Interactive Conversation:** Continuously accepts user messages until an exit command is detected.

## 🧠 How It Works

The chatbot follows a simple rule-based response generation pipeline.

1. **User Input:** Accepts a message through the command-line interface.
2. **Text Preprocessing:** Converts the message to lowercase and splits it into individual words.
3. **Keyword Matching:** Compares the extracted words against predefined recognized keywords.
4. **Probability Calculation:** Calculates a matching percentage based on the number of recognized keywords.
5. **Required Word Verification:** Checks whether important required keywords are present in the message.
6. **Response Selection:** Selects the response with the highest matching score.
7. **Fallback Handling:** Generates a randomized response when no suitable match is found.
8. **Conversation Control:** Continues the conversation until the user enters a recognized exit message.

## 🏗️ System Architecture

```text
       User Input
            |
            v
     Text Preprocessing
     (Lowercase, Split)
            |
            v
      Keyword Matching
            |
            v
    Response Probability
        Calculation
            |
            v
     Required Word Check
            |
            v
      Best Match Selection
            |
       +----+----+
       |         |
    Matched    No Match
       |         |
       v         v
   Predefined  Randomized
   Response    Fallback
       |         |
       +----+----+
            |
            v
       Display Response
            |
            v
     Continue Conversation
            |
       Exit Command?
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Text Processing | Regular Expressions (`re`) |
| Response Matching | Keyword-Based Probability Scoring |
| Randomization | Python `random` |
| Emoji Integration | Python `emoji` library |
| External Libraries Imported | Wikipedia, Requests, BeautifulSoup |

## 📂 Project Structure

```text
Assistant-Chatbot/
│
├── main.py              # Main chatbot application
├── long_responses.py    # Predefined and fallback responses
├── emoji_shortcode.py   # Emoji shortcode utility
├── sample.py            # Sample Python script
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- pip (Python package manager)

### 1. Clone the Repository

```bash
git clone https://github.com/anjanakannan5/Assistant-Chatbot.git
cd Assistant-Chatbot
```

### 2. Install Dependencies

```bash
pip install emoji wikipedia requests beautifulsoup4
```

### 3. Run the Chatbot

```bash
python main.py
```

### 4. Start Chatting

Enter messages in the terminal and interact with the chatbot.

Type a recognized farewell message such as `bye` to end the conversation.

## 💬 Example Interaction

```text
You: Hello
Bot: Hello! 👋

You: How are you doing?
Bot: I'm doing fine, and you?

You: Thank you
Bot: Anytime! Let me know if you need anything else 😀

You: Bye
Bot: Goodbye! Glad I could help!
```

## 🔮 Future Enhancements

- Implement NLP-based intent classification.
- Introduce machine learning for improved response prediction.
- Integrate conversational memory to maintain context across messages.
- Add support for voice input and speech output.
- Develop a web-based graphical user interface.
- Integrate external APIs for dynamic information retrieval.
- Expand conversational intents and response categories.

## 👩‍💻 Authors

**Anjana Kannan & Tanmai**

GitHub: [@anjanakannan5](https://github.com/anjanakannan5)

---

*Assistant Chatbot — Simple conversations, intelligent responses.*
