# Her Health – AI-Powered Health Companion

## Project Overview

**Her Health** is an AI-powered women's healthcare application designed to improve awareness, accessibility, and preliminary health screening for women's health conditions such as **PCOS, PCOD, and Breast Cancer**.

The application provides a platform for symptom-based health assessments, menstrual cycle tracking, multilingual AI chatbot assistance, health tips, reminders, and emergency support. It aims to make basic women's healthcare information more accessible through an easy-to-use digital platform.

The project combines web technologies, machine learning, and voice-based interaction to support users in understanding their health concerns and accessing relevant health information.

> **Note:** Her Health is intended for preliminary screening and health awareness. It does not replace professional medical consultation, diagnosis, or treatment.

---

## Problem Statement

Many women face challenges in accessing reliable healthcare information due to limited awareness, language barriers, social hesitation, and a lack of accessible digital health resources.

Conditions such as PCOS, PCOD, and Breast Cancer may go unnoticed or receive delayed attention because of limited awareness of symptoms and available healthcare support.

Her Health aims to address these challenges by providing a user-friendly application that supports preliminary symptom assessment, menstrual health tracking, multilingual assistance, and health awareness.

---

## Project Objectives

- Provide accessible women's healthcare information through a digital platform.
- Support preliminary symptom-based screening for PCOS, PCOD, and Breast Cancer.
- Enable users to track menstrual cycles and related information.
- Provide multilingual chatbot assistance.
- Improve health awareness through educational tips and recommendations.
- Support voice-based interaction for improved accessibility.
- Provide reminders and emergency support information.
- Encourage users to seek professional medical advice when necessary.

---

## Key Features

### 1. User Authentication and Profile
- PIN-based login.
- User profile management.
- Collection of basic health information.
- BMI calculation based on height and weight.

### 2. Multilingual Support
- Language selection.
- Support for English, Hindi, and Kannada.
- Multilingual interaction through the AI health assistant.

### 3. Menstrual Cycle Tracker
- Record menstrual cycle dates.
- View previous cycle records.
- Display the last period date.
- Calculate average cycle duration.
- Provide information about late periods and cycle status.

### 4. AI-Based Health Assessment
- Step-by-step symptom questionnaire.
- Symptom-based preliminary health assessment.
- PCOS/PCOD risk classification.
- Display assessment results, risk levels, and confidence information.
- Highlight relevant risk factors.

### 5. Breast Cancer Prediction
- Machine learning-based classification.
- Random Forest algorithm for breast cancer classification.
- Displays prediction results to support preliminary screening.

### 6. AI Health Chatbot
- Interactive chatbot for women's health-related questions.
- Supports text-based and voice-based interaction.
- Provides information about symptoms and general health concerns.
- Supports English, Hindi, and Kannada.

### 7. Voice Assistance
- Speech-to-text for voice input.
- Text-to-speech for spoken responses.
- Enables users to interact with the application using voice features.

### 8. Health Tips and Recommendations
- Nutrition and healthy eating information.
- Exercise and physical wellness suggestions.
- Menstrual and breast health awareness.
- General health and mental wellness guidance.

### 9. Emergency Support
- Emergency contact support.
- Map-based access to nearby healthcare facilities.
- Helps users identify relevant healthcare support options.

### 10. Notifications and Reminders
- Menstrual cycle reminders.
- Health-related alerts and notifications.

---

## Technology Stack

The following technology stack is documented in the project's system requirements and architecture.

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| UI and Styling | Tailwind CSS, ShadCN UI |
| Backend | Python, Flask |
| Machine Learning | Scikit-learn |
| Machine Learning Algorithms | Logistic Regression, Random Forest |
| Data Processing | Pandas, NumPy |
| Model Persistence | Joblib |
| Voice Features | Web Speech API, Speech-to-Text, Text-to-Speech |
| Browser Storage | LocalStorage |
| Frontend Libraries | React Router, Fetch API |
| Backend Libraries | Flask, Flask-CORS, Gunicorn |
| Deployment Platform | Railway |
| Development Environment | Visual Studio Code |

---

## Machine Learning Algorithms

The project uses machine learning techniques for preliminary health risk assessment and classification.

### 1. Logistic Regression
- Used for PCOS and symptom-based classification.
- Helps classify health assessment inputs.
- Used in the comparative evaluation of symptom-based models.

### 2. Random Forest
- Used for Breast Cancer classification.
- Combines multiple decision trees to generate classification results.
- Helps support preliminary breast cancer screening.

### Model Evaluation

The models were evaluated using classification performance measures, including:

- Accuracy
- Precision
- F1-score

The project report documents **92% accuracy for the Breast Cancer classification model**.

The report also describes a comparative evaluation in which Logistic Regression performed slightly better than Random Forest for symptom-based classification.

---

## System Architecture and Workflow

The application follows a frontend-backend architecture with machine learning integration.

### Application Workflow

1. The user opens the Her Health application.
2. The user logs in using PIN-based authentication.
3. The user selects a preferred language.
4. The user accesses the dashboard and available health features.
5. The user can enter symptoms through the health assessment module.
6. The application processes the assessment through the backend and machine learning model.
7. The system displays the preliminary assessment results.
8. Users can also access the chatbot, menstrual tracker, health tips, reminders, and emergency support.

### Main System Components

- **User Interface Layer:** Provides the application interface and navigation.
- **Authentication and Profile Module:** Handles PIN-based access and user information.
- **Health Assessment Module:** Collects symptoms and displays assessment results.
- **Classification Engine:** Processes health assessment inputs using machine learning models.
- **AI Chatbot Module:** Provides conversational health assistance.
- **Voice Interaction Module:** Supports speech input and spoken responses.
- **Menstrual Tracking Module:** Maintains cycle-related information.
- **Recommendation Module:** Provides relevant health information and suggestions.
- **Notification Module:** Supports reminders and health alerts.

---

## Testing

The project report describes the following testing activities:

### Unit Testing
- Chatbot input processing.
- Voice-to-text conversion.
- PIN authentication.

### Integration Testing
- Interaction between the chatbot and AI model.
- Health assessment and recommendation flow.
- Reminder and SMS notification integration.

### System Testing
- End-to-end health assessment workflow.
- Repeated health assessments.
- Handling of incomplete user inputs.

---

## Project Outcomes

The project presents a prototype that brings together multiple women's healthcare features in one application.

Key outcomes include:

- Machine learning-based preliminary health classification.
- Menstrual cycle tracking.
- Multilingual AI chatbot assistance.
- Voice-based interaction.
- Health awareness and recommendations.
- Emergency support information.
- An integrated digital platform for women's health awareness.

The project also aligns with **United Nations Sustainable Development Goal 3 (SDG 3): Good Health and Well-being**.

---

## Future Scope

The project report identifies the following future enhancements:

- Improve offline accessibility.
- Introduce offline chatbot functionality.
- Enable offline symptom analysis and recommendations.
- Provide locally stored health resources.
- Explore lightweight on-device processing.
- Improve accessibility in areas with limited internet connectivity.

These are proposed enhancements and should not be considered existing features of the current prototype.

---

## Project Documentation

The repository includes the academic project documentation and presentation.

- **Project Report:** Complete academic project documentation.
- **Project Presentation:** Project overview, objectives, architecture, implementation, and results.
- **Source Code:** To be included when the corresponding project source files are available.
- **Screenshots:** To be added when actual application screenshots are available.

---
## Achievements & Recognition

- Received project funding and recognition through the Karnataka State Council for Science and Technology (KSCST).

- The project was selected for the Smart India Hackathon (SIH) internal round.

- The project was presented at an academic project exhibition.

## Project Team

**Department:** Computer Science and Engineering  
**Institution:** East Point College of Engineering and Technology, Bengaluru  
**Academic Year:** 2025–2026

### Team Members

- Dharshini R
- Indu Shree S C
- Keerthana V
- Kilari Bhavana

**Project Guide:** Mrs. Divya U H  
Assistant Professor, Department of Computer Science and Engineering

---

## Disclaimer

Her Health is an academic project intended for educational purposes, women's health awareness, and preliminary screening.

The machine learning predictions and chatbot responses are not medical diagnoses. Users should consult qualified healthcare professionals for medical advice, diagnosis, and treatment.

---

## Acknowledgement

We express our sincere gratitude to our project guide, faculty members, and the Department of Computer Science and Engineering at East Point College of Engineering and Technology for their guidance and support throughout the academic project.

---

**Project Name:** Her Health – AI-Powered Health Companion  
**Academic Year:** 2025–2026  
**Domain:** Artificial Intelligence, Machine Learning, and Women's Healthcare

