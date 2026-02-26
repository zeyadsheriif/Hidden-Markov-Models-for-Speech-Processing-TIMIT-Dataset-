# Hidden-Markov-Models-for-Speech-Processing-TIMIT-Dataset

This repository contains an end-to-end implementation of a **Hidden Markov Model (HMM)** using **Gaussian Emissions** for speech analysis. The project demonstrates the full pipeline from raw audio feature extraction to state decoding using the **Forward** and **Viterbi** algorithms.

The model is trained on the **DARPA TIMIT Acoustic-Phonetic Continuous Speech Corpus**, a standard dataset for evaluation of automatic speech recognition systems.

🚀 Project Overview
-------------------

Hidden Markov Models are the backbone of classical Speech Recognition (ASR). This project explores how continuous audio signals can be mapped to hidden "states" (phonetic units) by:

1.  **Feature Extraction**: Converting .WAV audio into MFCC (Mel-frequency Cepstral Coefficients).
    
2.  **Model Training**: Using hmmlearn to fit a Gaussian HMM to the audio features.
    
3.  **Manual Algorithm Implementation**: Building the **Forward Algorithm** (Log-Likelihood) and **Viterbi Algorithm** (State Decoding) from scratch using NumPy and SciPy.
    
4.  **Validation**: Comparing manual implementations against the library's optimized versions to ensure mathematical accuracy.
    

📂 Repository Structure
-----------------------

*   Zeyad.ipynb: The main Jupyter notebook containing the code, experiments, and visualizations.
    
*   README.md: Project documentation.
    

🛠️ Technical Stack
-------------------

*   **Language**: Python 3.12
    
*   **Audio Processing**: librosa, soundfile
    
*   **Machine Learning**: hmmlearn, scikit-learn
    
*   **Mathematics**: numpy, scipy (specifically multivariate\_normal and logsumexp)
    
*   **Visualization**: matplotlib, seaborn
    

📊 Pipeline Details
-------------------

### 1\. Data Acquisition

The project utilizes kagglehub to download the **DARPA TIMIT** dataset. The dataset includes high-quality recordings of continuous speech along with phonetic transcriptions.

### 2\. Feature Engineering

Raw audio signals are sampled at **16,000 Hz**. We extract **13 MFCCs** per frame with a hop length of 160 samples (10ms frames), followed by **Mean-Variance Normalization (MVN)** to standardize the feature vectors across different recordings.

### 3\. HMM Architecture

*   **States**: 8 Hidden States.
    
*   **Emissions**: Multivariate Gaussian distributions with diagonal covariance.
    
*   **Convergence**: The model uses the Expectation-Maximization (EM) algorithm to reach convergence.
    

### 4\. Custom Algorithm Implementations

To verify the underlying math, the following were implemented manually:

*   **Log-Space PDF Calculation**: Computing Gaussian probabilities in the log-domain to prevent numerical underflow.
    
*   **Forward Algorithm**: Calculating the total log-probability of the observation sequence.
    
*   **Viterbi Algorithm**: Using dynamic programming to find the most likely sequence of hidden states.
    

📈 Results & Visualizations
---------------------------

The notebook generates visualizations of:

*   **Transition Probability Heatmap**: Showing how the model switches between phonetic states.
    
*   **Viterbi Path Plot**: A step-style plot showing the decoded hidden states over time for a specific audio file.
    

⚙️ Installation
---------------

To run this project locally, clone the repo and install the dependencies:

pip install kagglehub hmmlearn soundfile librosa numpy scipy matplotlib seaborn  

📝 How to Use
-------------

1.  Open the Hidden-Markov.ipynb notebook in Jupyter or Google Colab.
    
2.  Run the first cell to download the dataset (requires internet access).
    
3.  Execute the feature extraction and model training cells.
    
4.  The manual algorithms will automatically compare their results with the hmmlearn outputs.
