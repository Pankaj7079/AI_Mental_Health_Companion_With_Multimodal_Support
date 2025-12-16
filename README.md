# 🧠 AI Mental Health Companion with Multimodal Support

## About the Project
Mental health is deeply personal, and understanding it requires more than a single signal. This project is built with that belief at its core. It is an **AI-based mental health companion** that tries to understand how a user is feeling by looking at **both what they express on their face and what they express through text**.

Rather than acting as a therapist, this system focuses on **early emotional awareness and support**. By combining visual emotion cues with language-based mental state analysis, it aims to provide a more balanced and human-aware assessment of emotional well-being.

This project was developed as part of an **M.Sc. Data Science dissertation at IIIT Lucknow** and is designed with academic rigor, safety, and real-world applicability in mind.

---

## Why Multimodal?
Human emotions are complex. A smile may hide stress, and text alone may miss non-verbal cues. This system brings together:
- **Facial expressions** → what the user shows
- **Textual expressions** → what the user says

By fusing these two signals, the model achieves a more reliable and realistic understanding than any single modality alone.

---

## System Overview
The system follows a clear and modular pipeline:

### 1. Multimodal Input Layer
- Facial images or video frames captured from the user
- Text input in the form of messages or queries

### 2. Processing & Analysis Layer
- **EfficientNet-B2** is used to detect emotions from facial expressions
- **DeBERTa-v3 Base** is fine-tuned to assess mental states such as stress, anxiety, depression, or neutral conditions from text
- A **harmful query detection** step checks for unsafe or high-risk content

If harmful intent is detected, the system is designed to trigger an **emergency escalation flow**.

### 3. Multimodal Fusion & Interpretation
- Outputs from vision and text models are combined
- A rule-based interpretation summarizes the overall emotional risk level
- This fusion helps identify high-risk emotional states more reliably

### 4. Output & Support Layer
- Conversation history and fused signals are used for context
- **Gemini Pro (LLM)** generates supportive responses
- A **content safety and quality filter** ensures responses remain safe and responsible
- Final responses are personalized and displayed through a chat-style interface
- User interactions and insights are stored securely for continuity

---

## Models Used
- **EfficientNet-B2** for facial emotion recognition (image-based)
- **DeBERTa-v3 Base** for mental state classification (text-based)
- **Gemini Pro** for natural language response generation

Both core models were trained and evaluated using standard metrics such as accuracy, precision, recall, and F1-score, demonstrating stable and reliable performance.

---

## Technology Stack & Tools Used

### Core Technologies
- **Python** – Primary programming language for model development and system integration
- **PyTorch** – Deep learning framework used for training and inference
- **NumPy & Pandas** – Data handling, preprocessing, and analysis

### Computer Vision (Facial Emotion Recognition)
- **EfficientNet-B2** – CNN architecture for facial expression-based emotion detection
- **OpenCV** – Image processing and face handling
- **Torchvision** – Image transformations and pretrained utilities
- **Pillow (PIL)** – Image loading and preprocessing

### Natural Language Processing (Mental State Analysis)
- **DeBERTa-v3 Base** – Transformer model for text-based mental health classification
- **Hugging Face Transformers** – Model loading, tokenization, and fine-tuning
- **Datasets (Hugging Face)** – Dataset handling and splits
- **SentencePiece** – Subword tokenization support

### Multimodal Fusion & Logic
- **Rule-based Fusion Strategy** – Combines emotion and mental state predictions
- **Scikit-learn** – Evaluation metrics (accuracy, precision, recall, F1-score)

### Large Language Model & Response Generation
- **Gemini Pro** – LLM used for generating supportive and contextual responses
- **Prompt Engineering** – Controlled prompts for safe and empathetic outputs

### Safety, Ethics & Emergency Handling
- **Content Safety & Quality Filters** – Prevent unsafe or harmful AI responses
- **Harmful Query Detection Logic** – Identifies high-risk user inputs
- **Twilio API (Planned / Integrated)** – Emergency call escalation for critical cases

### Backend & System Support
- **FastAPI** – Backend API framework for model serving and interaction
- **Uvicorn** – ASGI server for running the application
- **SQLAlchemy** – Database interaction and storage of user context

### Development & Experimentation Tools
- **Jupyter Notebook / Google Colab** – Model training, experimentation, and visualization
- **tqdm** – Training progress visualization
- **Matplotlib / Seaborn** – Performance plots and result visualization

### Version Control & Environment
- **Git & GitHub** – Version control and project hosting
- **python-dotenv** – Environment variable management

---

## Key Features
- Multimodal emotion and mental state analysis
- Early detection of stress, anxiety, and emotional distress
- Safe and responsible AI-generated responses
- Emergency escalation support (planned integration)
- Modular and extensible architecture
- Designed for academic, research, and future real-world deployment

---

## Safety and Ethics
This project is built with a strong focus on **responsible AI**:
- Harmful or unsafe user queries are detected before response generation
- AI responses are filtered for safety and quality
- The system does not replace professional care and avoids clinical diagnosis
- User data is handled strictly for academic and research purposes

---

## Current Scope
At present, the system focuses on:
- Emotion prediction from facial images
- Mental state classification from text
- Rule-based multimodal interpretation

Advanced features such as real-time deployment, clinical validation, and deeper fusion models are planned for future work.

---

## Future Directions
- Real-time emotion and mental state monitoring
- Stronger multimodal fusion using deep learning
- Enhanced personalization using long-term user history
- Integration with professional mental health support systems
- Improved privacy and security mechanisms

---

## Final Note
This project is not about replacing human care. It is about **supporting awareness**, encouraging early reflection, and exploring how AI can be used thoughtfully in sensitive domains like mental health.

Built with care, responsibility, and curiosity about how technology can better understand human emotions.

---

**Author:** Pankaj Kumar  
**Program:** M.Sc. Data Science  
**Institute:** Indian Institute of Information Technology, Lucknow

