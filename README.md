🎵 Music Genre Classification 📌 Project Overview

This project implements a deep learning model for automatic music genre classification using audio signals.It processes raw .wav files into spectrogram representations and trains a Convolutional Neural Network (CNN) to classify tracks into predefined genres.

⚙️ Key Steps

Data Preprocessing:

Loaded raw audio files with librosa.

Split tracks into overlapping 4s chunks for better feature capture.

Converted chunks into spectrograms (STFT + log-scaled dB).

Model Architecture:

Multi-layer CNN with convolution, max-pooling, dropout, and dense layers.

Optimized with Adam optimizer and categorical cross-entropy loss.

Training:

Train/test split (80/20).

40 epochs with batch size of 32.

📊 Results

Achieved good accuracy on genre classification.

Model learns distinguishing spectral patterns for each genre.

🚀 Tech Stack

Python, TensorFlow/Keras, Librosa, NumPy, Pandas, scikit-learn

About
No description, website, or topics provided.
Resources
 Readme
 Activity
Stars
 0 stars
Watchers
 0 watching
Forks
 0 forks
Report repository
Releases
No releases published
Packages
No packages published
Languages
Jupyter Notebook
100.0%
Footer
