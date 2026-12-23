# ✈️ AI Travel Assistant

An AI-powered travel assistant that helps users with travel-related queries through an interactive chatbot. Built using **Python, Streamlit, and Groq API**, the application provides relevant and user-friendly responses using a Large Language Model (LLM).

## 🎯 Problem Statement

Travelers often face difficulties in planning trips due to scattered travel information, a lack of personalized recommendations, and the time required to research destinations, routes, and travel options.

This project aims to simplify travel planning by providing an AI-powered assistant that answers travel-related questions quickly and efficiently through a conversational interface.

## ✨ Key Features

- **Interactive Chatbot:** User-friendly chatbot interface built using Streamlit.
- **LLM Integration:** Integrated a Large Language Model using the Groq API.
- **System Prompt:** Defined the assistant's role, behaviour, and response style through prompt engineering.
- **Contextual Responses:** Provides relevant and easy-to-understand answers based on user queries.
- **Real-time Interaction:** Allows users to interact with the AI assistant and get responses to their travel-related questions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Building the interactive chatbot interface |
| Groq API | Connecting the application with an LLM |
| Large Language Model (LLM) | Generating responses to user queries |
| Prompt Engineering | Defining the assistant's role and behaviour |

## ⚙️ How It Works

1. The user enters a travel-related query in the Streamlit chatbot.
2. The query is passed to the Python application.
3. The application sends the query along with the system prompt to the LLM through the Groq API.
4. The LLM processes the input and generates a relevant response.
5. The response is displayed in the chatbot interface.

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Groq API Key

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd AI-Travel-Assistant
```

**3. Install the required dependencies**

```bash
pip install streamlit groq python-dotenv
```

**4. Configure your Groq API Key**

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_api_key_here
```

**5. Run the application**

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to interact with the AI Travel Assistant.

## 📚 Key Learnings

- Understanding Large Language Models through API integration.
- Writing effective system prompts using prompt engineering.
- Building interactive applications using Streamlit.
- Connecting Python applications with Generative AI models.
- Understanding how Generative AI can address real-world problems.

## 🔮 Future Enhancements

- Personalized travel itinerary generation.
- Budget-based travel recommendations.
- Destination and accommodation suggestions.
- Weather and route information integration.

## 👩‍💻 Author

Undavilli A S S Geetika

---

*Making travel planning simpler and smarter with Generative AI!*
