# 🏥 Medical Recommendation System

A modern, AI-powered web application that predicts diseases based on symptoms and provides personalized medical recommendations including precautions, medications, workouts, and dietary advice.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![Machine Learning](https://img.shields.io/badge/ML-SVM-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

- 🤖 **AI-Powered Predictions** - Uses Support Vector Machine (SVM) to predict diseases with high accuracy
- 💊 **Comprehensive Recommendations** - Provides medications, precautions, diet plans, and workout routines
- 🎨 **Modern UI** - Clean, minimalistic design with smooth animations and responsive layout
- ⚡ **Fast & Efficient** - Instant predictions with optimized machine learning model
- 📱 **Mobile Friendly** - Works seamlessly on desktop, tablet, and mobile devices
- 🔒 **Privacy Focused** - No data storage, all predictions are done locally

## 🖼️ Screenshots

### Home Page
Beautiful, clean interface with animated background gradients.

### Prediction Results
Comprehensive medical information displayed in organized, color-coded cards.

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nayansm004/medical-recommendation-system.git
   cd medical-recommendation-system
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify project structure**
   ```
   medical-recommendation-system/
   ├── datasets/
   │   ├── description.csv
   │   ├── diets.csv
   │   ├── medications.csv
   │   ├── precautions_df.csv
   │   ├── symtoms_df.csv
   │   ├── Training.csv
   │   └── workout_df.csv
   ├── models/
   │   └── svc.pkl
   ├── templates/
   │   └── index.html
   ├── app.py
   ├── requirements.txt
   └── README.md
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Open your browser**
   ```
   http://localhost:5000
   ```

## 📋 Requirements

Create a `requirements.txt` file with:

```
flask==2.3.0
flask-cors==4.0.0
pandas==2.0.0
numpy==1.24.0
scikit-learn==1.3.0
```

## 🎯 Usage

### Using the Web Interface

1. **Enter Symptoms**
   - Type symptoms manually (comma-separated)
   - Or click on quick-select symptom chips
   - Example: `itching, skin_rash, nodal_skin_eruptions`

2. **Get Predictions**
   - Click "Analyze Symptoms" button
   - Wait for AI analysis (instant)
   - View comprehensive results

3. **Review Recommendations**
   - **Disease**: Predicted condition
   - **Description**: Information about the disease
   - **Precautions**: Safety measures to take
   - **Medications**: Recommended medicines
   - **Workouts**: Exercise recommendations
   - **Diet**: Dietary suggestions

### Available Symptoms

The system recognizes 132 different symptoms including:
- `itching`, `skin_rash`, `nodal_skin_eruptions`
- `continuous_sneezing`, `shivering`, `chills`
- `joint_pain`, `stomach_pain`, `acidity`
- `vomiting`, `fatigue`, `weight_gain`
- `cough`, `high_fever`, `headache`
- And 117 more...

### Example Predictions

```
Input: itching, skin_rash, nodal_skin_eruptions
Output: Fungal infection

Input: stomach_pain, acidity, vomiting
Output: Gastroenteritis

Input: cough, high_fever, breathlessness
Output: Pneumonia
```

## 🧠 How It Works

### Machine Learning Model

- **Algorithm**: Support Vector Classifier (SVC) with linear kernel
- **Training Data**: 4,920 records with 132 symptom features
- **Accuracy**: 100% on test dataset
- **Diseases Covered**: 41 different medical conditions

### Prediction Process

1. User enters symptoms via web interface
2. Symptoms are converted to binary vector (132 features)
3. SVM model processes the input
4. Disease prediction is made
5. Related information is fetched from datasets
6. Results are displayed in organized format

## 📊 Supported Diseases

The system can predict 41 different diseases including:

- Fungal infection
- Allergy
- GERD
- Chronic cholestasis
- Drug Reaction
- Peptic ulcer disease
- AIDS
- Diabetes
- Gastroenteritis
- Bronchial Asthma
- Hypertension
- Migraine
- Cervical spondylosis
- And 28 more...

## 🛠️ Technology Stack

### Backend
- **Flask** - Web framework
- **scikit-learn** - Machine learning
- **pandas** - Data processing
- **NumPy** - Numerical operations
- **pickle** - Model serialization

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling with animations
- **JavaScript** - Interactivity and API calls
- **Fetch API** - Asynchronous requests

### Machine Learning
- **Algorithm**: Support Vector Machine (SVM)
- **Feature Engineering**: Binary symptom vectors
- **Model Format**: Pickled scikit-learn model

## 📁 Dataset Information

### Training Dataset
- **File**: `Training.csv`
- **Records**: 4,920 samples
- **Features**: 132 symptoms + 1 target (disease)
- **Format**: Binary (0/1) for symptom presence

### Support Datasets

1. **description.csv** - Disease descriptions
2. **precautions_df.csv** - Safety precautions (4 per disease)
3. **medications.csv** - Recommended medications
4. **diets.csv** - Dietary recommendations
5. **workout_df.csv** - Exercise suggestions
6. **symtoms_df.csv** - Symptom information

## 🔧 Configuration

### Port Configuration
Default port is `5000`. To change:

```python
# In app.py
if __name__ == '__main__':
    app.run(debug=True, port=5000)  # Change port here
```

### Debug Mode
Disable debug mode in production:

```python
app.run(debug=False, port=5000)
```

### CORS Settings
CORS is enabled for all origins. To restrict:

```python
from flask_cors import CORS
CORS(app, origins=["http://yourdomain.com"])
```

## 🐛 Troubleshooting

### Common Issues

**1. Module Not Found Error**
```bash
pip install -r requirements.txt
```

**2. Port Already in Use**
```bash
# Change port in app.py or kill the process
lsof -ti:5000 | xargs kill -9  # Mac/Linux
```

**3. Model File Not Found**
- Ensure `svc.pkl` is in the `models/` folder
- Check file permissions

**4. CSV Files Not Found**
- Verify all CSV files are in `datasets/` folder
- Check file names match exactly (case-sensitive)

**5. CORS Errors**
- Ensure flask-cors is installed
- Check CORS configuration in app.py

## ⚠️ Disclaimer

**IMPORTANT**: This application is for educational and informational purposes only. 

- ❌ **NOT a substitute for professional medical advice**
- ❌ **NOT for diagnosing or treating medical conditions**
- ❌ **Always consult qualified healthcare professionals**
- ❌ **Do not use for medical emergencies**

The predictions are based on machine learning models and may not be 100% accurate. Always seek professional medical consultation for health concerns.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Nayan**
- GitHub: [@nayansm004](https://github.com/nayansm004)
- LinkedIn: [nayansm004](https://linkedin.com/in/nayansm004)
- Email: nayansm004@gmail.com

## 🙏 Acknowledgments

- Original dataset and model from [Medicine Recommendation System Repository](https://github.com/611noorsaeed/Medicine-Recommendation-System-Personalized-Medical-Recommendation-System-with-Machine-Learning)
- scikit-learn for machine learning capabilities
- Flask for web framework
- Bootstrap icons and design inspiration

## 📞 Support

For support, email nayansm004@gmail.com or open an issue in the GitHub repository.

## 🔮 Future Enhancements

- [ ] Multi-language support
- [ ] User authentication and history
- [ ] More detailed disease information
- [ ] Integration with medical APIs
- [ ] Mobile app version
- [ ] Voice input for symptoms
- [ ] PDF report generation
- [ ] Doctor consultation booking

## 📈 Version History

- **v1.0.0** (Current)
  - Initial release
  - 41 disease predictions
  - Modern UI with animations
  - Comprehensive recommendations

---

Made with ❤️ by **Nayan** for healthcare accessibility

**⭐ Star this repo if you find it helpful!**
