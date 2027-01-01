# ASL_Fingerspelling_Recognition
The application uses MediaPipe Hand Landmarker to detect 21 hand landmarks and extract 63 normalized numerical features. These features are processed by a trained Multi-Layer Perceptron (MLPClassifier) model using scikit-learn to classify static ASL alphabet gestures.Dynamic letters J and Z are excluded from the current implementation.
