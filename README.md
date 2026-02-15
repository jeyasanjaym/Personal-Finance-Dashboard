# 💰 Personal Finance Chatbot

An intelligent conversational AI chatbot that provides personalized financial guidance on savings, taxes, and investments. Built with modern AI technologies including FastAPI, Streamlit, and Hugging Face models.

## 🚀 Features

### Core Functionalities
- **Personalized Financial Guidance** - Customized advice on savings, taxes, and investments using advanced LLMs
- **AI-Generated Budget Summaries** - Comprehensive budget analysis with visual insights
- **Spending Insights & Suggestions** - Smart analysis of spending patterns with optimization recommendations
- **Demographic-Aware Communication** - Adaptive tone for students, professionals, and families
- **Conversational NLP** - Context-aware conversations with entity extraction and sentiment analysis

### Key Capabilities
- 📊 **Budget Analysis** - Income vs expenses breakdown with savings rate calculation
- 🔍 **Spending Pattern Analysis** - Identify top spending categories and savings opportunities
- 📈 **Investment Recommendations** - Age-appropriate asset allocation and investment strategies
- 💬 **Natural Language Processing** - Extract financial data from conversational text
- 🎯 **Persona-Based Advice** - Tailored responses for different user profiles

## 🛠️ Technology Stack

### Backend
- **FastAPI** - High-performance API framework
- **Python** - Core backend logic
- **Hugging Face Transformers** - LLM integration for text generation
- **spaCy** - Named entity recognition and NLP processing

### Frontend
- **Streamlit** - Interactive web interface with beautiful visualizations
- **Plotly** - Advanced charting and data visualization
- **Custom CSS** - Modern, responsive UI design

### AI/ML Components
- **Hugging Face Models** - Text generation and sentiment analysis
- **Financial Calculations Engine** - Budget analysis and investment calculations
- **NLP Processor** - Entity extraction and intent classification

## 📁 Project Structure

```
personal-finance-chatbot/
├── app/                          # FastAPI backend
│   ├── main.py                   # FastAPI application entry point
│   ├── routes.py                 # API endpoints and request handlers
│   └── ibm_api.py               # Hugging Face model integration
├── backend/
│   └── utils/                    # Financial utilities
│       ├── financial_calculations.py  # Budget and investment calculations
│       └── nlp_processor.py      # NLP processing utilities
├── frontend/
│   └── streamlit_app.py          # Streamlit web interface
├── scripts/                      # Utility scripts
│   ├── run_backend.py           # Backend server launcher
│   └── run_frontend.py          # Frontend launcher
├── requirements.txt              # Python dependencies
├── setup.py                     # Package setup configuration
├── .env                         # Environment variables
└── README.md                    # This file
```

## 🔧 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### 1. Clone and Setup Environment

```bash
# Navigate to project directory
cd personal-finance-chatbot

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Install spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```

### 3. Environment Configuration

Create or update your `.env` file with your Hugging Face credentials:

```env
HF_API_TOKEN=your_hugging_face_api_token_here
HF_MODEL_ID=microsoft/DialoGPT-medium
```

To get a Hugging Face API token:
1. Go to [Hugging Face](https://huggingface.co/)
2. Sign up/login to your account
3. Go to Settings → Access Tokens
4. Create a new token with read permissions

## 🚀 Running the Application

### Method 1: Using Scripts (Recommended)

**Terminal 1 - Backend:**
```bash
python scripts/run_backend.py
```

**Terminal 2 - Frontend:**
```bash
python scripts/run_frontend.py
```

### Method 2: Manual Commands

**Backend:**
```bash
cd app
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

**Frontend:**
```bash
streamlit run frontend/streamlit_app.py --server.port 8501
```

### 3. Access the Application

- **Frontend (Streamlit)**: http://127.0.0.1:8501
- **Backend API**: http://127.0.0.1:8000
- **API Documentation**: http://127.0.0.1:8000/docs

## 💡 Usage Guide

### 1. Chat Assistant
- Select your persona (student/professional/family)
- Ask natural language questions about finances
- Get personalized advice based on your profile

### 2. Budget Analysis
- Enter your monthly income and expenses
- Get comprehensive budget breakdown with visualizations
- Receive AI-powered recommendations for improvement

### 3. Spending Insights
- Input spending data manually or via natural language
- Analyze spending patterns and identify top categories
- Discover savings opportunities with actionable suggestions

### 4. Investment Advice
- Provide age, income, risk tolerance, and current savings
- Get personalized asset allocation recommendations
- Receive investment priorities and strategies

## 🔌 API Endpoints

### Core Endpoints
- `POST /generate` - Generate financial advice from natural language queries
- `POST /budget-summary` - Comprehensive budget analysis
- `POST /spending-insights` - Spending pattern analysis
- `POST /investment-advice` - Personalized investment recommendations
- `POST /extract-budget` - Extract budget data from text
- `GET /health` - Health check endpoint

### Example API Usage

```python
import requests

# Generate financial advice
response = requests.post("http://127.0.0.1:8000/generate", json={
    "question": "How much should I save for retirement?",
    "persona": "professional"
})

# Budget analysis
response = requests.post("http://127.0.0.1:8000/budget-summary", json={
    "income": 5000,
    "expenses": {
        "housing": 1500,
        "food": 600,
        "transportation": 400
    },
    "persona": "professional"
})
```

## 🌐 Deployment Options

### Local Development
- Backend: `uvicorn main:app --host 127.0.0.1 --port 8000`
- Frontend: `streamlit run frontend/streamlit_app.py`

### Production Deployment

#### Option 1: Railway + Streamlit Cloud
1. **Backend on Railway:**
   - Connect your GitHub repository
   - Set environment variables (HF_API_TOKEN, HF_MODEL_ID)
   - Deploy automatically

2. **Frontend on Streamlit Cloud:**
   - Connect repository to Streamlit Cloud
   - Update API_BASE_URL in streamlit_app.py
   - Deploy with one click

#### Option 2: Docker Deployment
```dockerfile
# Dockerfile for backend
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Option 3: AWS/GCP/Azure
- Use container services (ECS, Cloud Run, Container Instances)
- Set up load balancers and environment variables
- Configure HTTPS and domain names

## 🔒 Security Considerations

- Store API keys in environment variables, never in code
- Use HTTPS in production
- Implement rate limiting for API endpoints
- Validate and sanitize all user inputs
- Consider adding authentication for sensitive financial data

## 🧪 Testing

```bash
# Run basic health check
curl http://127.0.0.1:8000/health

# Test API endpoints
python -m pytest tests/ -v
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Troubleshooting

### Common Issues

**1. spaCy Model Not Found**
```bash
python -m spacy download en_core_web_sm
```

**2. Hugging Face API Errors**
- Verify your API token is correct
- Check model availability and permissions
- Ensure you have sufficient API quota

**3. Import Errors**
- Verify all dependencies are installed: `pip install -r requirements.txt`
- Check Python path configuration
- Ensure virtual environment is activated

**4. Port Already in Use**
```bash
# Find and kill process using port 8000
netstat -ano | findstr :8000
taskkill /PID <PID> /F
```

### Performance Optimization

- Use caching for repeated API calls
- Implement request batching for multiple queries
- Consider using faster models for real-time responses
- Add database caching for user sessions

## 📞 Support

For support, please:
1. Check the troubleshooting section above
2. Search existing GitHub issues
3. Create a new issue with detailed information
4. Contact the development team

## 🎯 Roadmap

### Upcoming Features
- [ ] User authentication and data persistence
- [ ] Integration with bank APIs for real-time data
- [ ] Advanced investment portfolio tracking
- [ ] Tax optimization recommendations
- [ ] Mobile app development
- [ ] Multi-language support

---

**Built with ❤️ using modern AI technologies for better financial wellness**
# Personal-Finance-Dashboard
