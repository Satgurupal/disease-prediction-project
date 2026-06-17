# AI-Based Image and Symptoms-Based Disease Prediction System

A web application that uses machine learning and deep learning to predict skin diseases based on uploaded images and reported symptoms.

## Features

- **Image-Based Prediction**: Upload skin images and get AI-powered disease predictions using a Keras neural network model
- **Symptom-Based Analysis**: Select symptoms to cross-reference with image predictions
- **Real-Time Preview**: See image previews before submitting for analysis
- **Dual Prediction Model**: Combines image classification with symptom analysis for more accurate predictions
- **Web Interface**: User-friendly Flask-based web application

## Supported Diseases

- Acne
- Dermatitis
- Infection
- Tumor
- Warts

## Tech Stack

- **Backend**: Flask 3.1.3
- **Deep Learning**: TensorFlow 2.21.0, Keras 3.14.1
- **Image Processing**: Pillow 12.2.0
- **Machine Learning**: Scikit-learn 1.9.0, SciPy 1.17.1
- **Data Processing**: NumPy 2.4.6
- **Frontend**: HTML5, CSS3, JavaScript

## Installation

### Prerequisites
- Python 3.11+
- pip (Python package manager)

### Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd "An AI-based image and symptoms-based disease prediction system"
   ```

2. **Create and activate virtual environment**:
   ```bash
   python -m venv skin_env
   skin_env\Scripts\activate  # On Windows
   source skin_env/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies**:
   ```bash
   pip install flask tensorflow keras numpy pillow scikit-learn scipy
   ```

4. **Place model files in project root**:
   - `best_skin_model.keras` - Pre-trained Keras model for image classification
   - `symptoms_model.pkl` - Pre-trained sklearn model for symptom prediction
   - `classes.json` - Disease class mappings

## Usage

1. **Start the Flask application**:
   ```bash
   python app.py
   ```

2. **Open your browser**:
   Navigate to `http://127.0.0.1:5000`

3. **Make a prediction**:
   - Upload an image of the affected skin area
   - Select applicable symptoms from the checklist
   - Click "Predict" to receive diagnosis

## Project Structure

```
.
├── app.py                      # Flask application
├── best_skin_model.keras      # Deep learning model (excluded from repo)
├── symptoms_model.pkl         # Sklearn model (excluded from repo)
├── classes.json               # Disease classes
├── symptoms_dataset.csv       # Training data for symptoms
├── Code.ipynb                 # Jupyter notebook with analysis
├── templates/
│   └── index.html            # Web interface
├── static/
│   └── uploads/              # User-uploaded images (not tracked)
├── Dataset/
│   ├── train/                # Training images by disease class
│   └── test/                 # Test images by disease class
└── README.md                 # This file
```

## API Endpoints

### GET `/`
Returns the main web interface.

### POST `/predict`
Accepts form data with:
- `image` (file): Uploaded skin image
- `symptoms` (multi-select): Selected symptom checkboxes

**Response**: Renders prediction result with uploaded image display.

## Symptoms Included

- Itching
- Redness
- Pain
- Pus
- Swelling
- Dry Skin
- Burning
- Lumps
- Scaling
- Fever

## Model Details

### Image Model
- Architecture: Pre-trained Keras neural network
- Input: 224×224 RGB images
- Output: Disease classification with confidence score

### Symptom Model
- Algorithm: Ensemble of sklearn classifiers (DecisionTree, RandomForest)
- Input: Binary feature vector (symptom presence/absence)
- Output: Disease prediction

### Prediction Logic
- If both models agree → High confidence prediction
- If models disagree → Both predictions displayed for user review

## Notes

- Model files (`best_skin_model.keras`, `symptoms_model.pkl`) are not included in the repository due to size constraints
- Uploaded images are stored in `static/uploads/` but not tracked by git
- Virtual environment (`skin_env/`) is not tracked by git

## Future Improvements

- Add batch processing for multiple image predictions
- Implement user authentication and prediction history
- Add confidence threshold filtering
- Deploy to cloud platform (AWS, Heroku, etc.)
- Add support for additional disease types
- Implement image preprocessing enhancements

## Disclaimer

This system is for educational and research purposes only. Medical diagnosis should always be confirmed by qualified healthcare professionals. Do not rely solely on this application for medical decisions.

## License

MIT License - Feel free to use this project for educational purposes.

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss the proposed changes.

## Support

For issues or questions, please open an GitHub issue or contact the project maintainers.
