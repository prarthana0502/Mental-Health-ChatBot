# Mental Health ChatBot 🤖

## Overview
An AI-powered mental health support chatbot using TensorFlow and Natural Language Processing. The system provides empathetic responses and maintains contextual conversations to assist users with mental health concerns.

## Features 🌟
- Dual AI Model Support:
     - TensorFlow-based neural network for pattern matching
     - Google's Gemini AI for more nuanced responses
- Real-time chat interface
- Session history management
- Mobile-responsive design

## Tech Stack 🛠️
- **Backend**: Python 3.7+, Flask
- **AI/ML**: TensorFlow, Keras, NLTK
- **Frontend**: HTML/CSS, JavaScript


## Installation 📥

### Prerequisites
- Python 3.7+
- Visual Studio Code
- Git

### Setup Steps
1. Clone repository:
```bash
git clone https://github.com/prarthana0502/Mental-Health-ChatBot.git
cd Mental-Health-ChatBot
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Required libraries:
- Flask: Web framework
- TensorFlow/Keras: ML framework
- NLTK: Text processing
- Additional: numpy, pickle-mixin

## Project Structure 📁
```
Mental-Health-ChatBot/
├── app.py              # Flask application
├── train_chatbot.py    # Model training script
├── intents.json        # Training data
├── static/
│   ├── css/style.css      # Styling
│   └── js/script.js      # Frontend logic
└── templates/
    └── chat.html      # Chat interface
```

## Training Data 🧠
Training data is stored in `intents.json`:
```json
{
  "intents": [
    {
      "tag": "greeting",
      "patterns": ["Hi", "Hello", "Hey"],
      "responses": ["Hello!", "Hi there!", "Hey!"]
    }
    // ...more intents
  ]
}
```

## Running the Application 🚀

1. Train the model:
```bash
python train_chatbot.py
```

2. Start Flask server:
```bash
python app.py
```

3. Access the chatbot at: `http://127.0.0.1:5000`

## Contributing 🤝
1. Fork repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## License 📄
MIT License

## Support 💬
For issues and queries, please open a GitHub issue.

---
**Note**: For production deployment, ensure proper security measures and environment configurations are in place.
