# HoloHealth - An AI-Driven Medical Assistant 🏥🤖

HoloHealth is an innovative AI-powered medical assistant that provides comprehensive health analysis, symptom evaluation, mental wellness support, and doctor consultation services. Built with cutting-edge technology, it combines machine learning models with intuitive user interfaces to deliver personalized healthcare assistance.

## 🌟 Features

### 🔍 **Symptom Analysis**
- AI-powered symptom checker using advanced machine learning models
- Intelligent disease prediction based on reported symptoms
- Comprehensive analysis with confidence scores
- Integration with Google's Gemini AI for enhanced diagnostics

### 🧠 **Mental Wellness (Mind-Bot)**
- Interactive chatbot for mental health support
- Personalized wellness recommendations
- Stress and anxiety management guidance
- 24/7 availability for mental health assistance

### 👨‍⚕️ **Doctor Consultation**
- Find specialized doctors based on predicted conditions
- Doctor profiles with expertise areas
- Easy appointment scheduling interface
- Disease-to-specialist mapping system

### 🔮 **AI Integration**
- Google Gemini AI for natural language processing
- Custom-trained machine learning models for disease prediction
- OpenAI integration for enhanced conversational capabilities
- Firebase backend for real-time data management

## 🏗️ Architecture

The project follows a modern full-stack architecture:

```
HoloHealth/
├── frontend/          # React.js frontend application
├── server/           # Flask backend API
├── dataset/          # Training datasets and medical data
└── notebooks/        # Jupyter notebooks for model development
```

### Frontend (React.js)
- **Framework**: React 18 with functional components
- **Styling**: Styled-components + Tailwind CSS
- **State Management**: React Context API
- **UI Components**: Custom components for medical interfaces
- **Charts**: Chart.js for data visualization

### Backend (Flask)
- **Framework**: Flask with CORS support
- **ML Models**: Scikit-learn based disease prediction models
- **APIs**: RESTful endpoints for symptom analysis
- **AI Integration**: Google Gemini and OpenAI APIs
- **Data Processing**: Pandas for dataset management

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- Python 3.8+
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Deepakraj522/HoloHealth---An-AI-Driven-Medical-Assistant.git
   cd HoloHealth---An-AI-Driven-Medical-Assistant
   ```

2. **Set up the Frontend**
   ```bash
   cd frontend
   npm install
   ```

3. **Set up the Backend**
   ```bash
   cd ../server
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   
   **Backend Configuration:**
   ```bash
   cd server
   # Copy template files and add your API keys
   cp gemini.json.template gemini.json
   cp openai.json.template openai.json
   ```
   
   Edit the JSON files with your actual API keys:
   - `server/gemini.json` - Add your Google Gemini API key
   - `server/openai.json` - Add your OpenAI API key
   
   **Frontend Configuration:**
   ```bash
   cd frontend
   # Copy template and configure
   cp .env.template .env
   ```
   
   Edit `frontend/.env` with your Firebase configuration and other environment variables.

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd server
   python app.py
   ```
   The server will run on `http://localhost:5000`

2. **Start the Frontend Application**
   ```bash
   cd frontend
   npm start
   ```
   The application will open in your browser at `http://localhost:3000`

## 📊 Machine Learning Models

### Disease Prediction Model
- **Type**: Classification model for disease prediction
- **Features**: Symptom-based feature engineering
- **Training Data**: Comprehensive medical dataset with disease-symptom mappings
- **Accuracy**: Optimized for medical prediction scenarios

### Outcome Prediction Model
- **Type**: Severity and outcome prediction
- **Purpose**: Predicts treatment outcomes and severity levels
- **Integration**: Works alongside the main disease model

## 🛠️ Technologies Used

### Frontend
- React.js
- Styled-components
- Tailwind CSS
- Chart.js
- Firebase
- Axios

### Backend
- Flask
- Scikit-learn
- Pandas
- NumPy
- Google Generative AI
- OpenAI

### AI & ML
- Google Gemini AI
- OpenAI GPT
- Custom ML models
- Natural Language Processing

## 📁 Project Structure

```
HoloHealth/
├── frontend/
│   ├── src/
│   │   ├── Components/
│   │   │   ├── Home/
│   │   │   ├── SymptomAnalysis/
│   │   │   ├── MentalWellness/
│   │   │   ├── ConsultDoctor/
│   │   │   └── Navigation/
│   │   ├── config/
│   │   ├── context/
│   │   ├── utils/
│   │   └── styles/
│   └── package.json
├── server/
│   ├── app.py
│   ├── assets/
│   │   ├── disease_model.pkl
│   │   ├── outcome_model.pkl
│   │   └── encoder.pkl
│   ├── requirements.txt
│   └── disease_doctor_mapping.json
└── dataset/
    ├── combined_datasets.csv
    └── disease_symptoms_patient_profile.csv
```

## 🔧 API Endpoints

### Health Check
- `GET /` - Service status check

### Symptom Analysis
- `POST /predict` - Analyze symptoms and predict diseases
  ```json
  {
    "symptoms": ["fever", "cough", "fatigue"]
  }
  ```

### AI Chat
- `POST /chat` - Interactive AI consultation
- `POST /openai-chat` - OpenAI-powered conversations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Deepakraj522** - *Initial work* - [GitHub Profile](https://github.com/Deepakraj522)

## 🙏 Acknowledgments

- Google Gemini AI for advanced natural language processing
- OpenAI for conversational AI capabilities
- The open-source medical datasets community
- React and Flask communities for excellent documentation

## 🆘 Support

If you encounter any issues or have questions:
1. Check the [Issues](https://github.com/Deepakraj522/HoloHealth---An-AI-Driven-Medical-Assistant/issues) page
2. Create a new issue with detailed information
3. Contact the maintainers

## ⚠️ Disclaimer

HoloHealth is designed for educational and informational purposes only. It should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult with qualified healthcare providers for medical concerns.

---

Made with ❤️ by the HoloHealth Team
