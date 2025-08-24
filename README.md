Real-Time Speech Emotion Recognition System

This project is a Real-Time Speech Emotion Recognition (SER) System that classifies emotions from speech using a Random Forest Classifier.  
It can analyze audio files or live microphone input to recognize emotions such as happy, sad, angry, neutral, fear, and surprise.


Features
- Real-time recognition from microphone input  
- Support for audio file input(WAV format)  
- Feature extraction using MFCC, Chroma and Mel spectrograms  
- Random Forest Classifier for emotion classification  
- Confusion matrix and accuracy reports for evaluation  


Tech Stack
Programming Language: Python  
Libraries:  
  - `librosa` (audio feature extraction)  
  - `scikit-learn` (Random Forest Classifier, preprocessing)  
  - `numpy`, `pandas` (data handling)  
  - `matplotlib`, `seaborn` (visualization)  
  - `sounddevice` / `pyaudio` (real-time recording)  

## ⚙️ Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/speech-emotion-recognition.git
   cd speech-emotion-recognition
