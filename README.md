# Predicting Musical Emotion from Audio Features Using Machine Learning 

## Overview
This study investigates how musical audio features contribute to classifying perceived emotion. The analysis used the official DEAM dataset from the University of Geneva, which contains 1,802 audio clips with emotion annotations. Of these, 1,744 had complete static annotations and were used for analysis. The dataset measures perceived musical emotion using valence and arousal ratings.
Audio features included 12 chroma features, 13 Mel-frequency cepstral coefficients (MFCCs), spectral centroid, zero-crossing rate, root mean square (RMS) energy, and beat strength. These features were used to train and compare Logistic Regression, Decision Tree, Random Forest, and Support Vector Machine models for classifying emotional categories derived from the valence-arousal space: sad, calm, happy, and tense.
Random Forest performed best, achieving 0.665 accuracy, 0.675 precision, 0.665 recall, and a 0.600 F1-score. MFCCs were the strongest predictors, suggesting that musical texture and timbre influence perceived emotion. Beat strength and spectral centroid were also important, indicating that rhythm and brightness may affect emotional perception. RMS energy helped distinguish among emotional categories.
These findings show that audio features can identify patterns in perceived musical emotion and support machine learning analysis of emotional information in music. Future research could examine dynamic annotations, additional audio features, and advanced models.


## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
