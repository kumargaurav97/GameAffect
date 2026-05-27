# 🎮 GameAffect: EEG Sensor-Based Cognitive States Recognition During Video Gameplay Interaction
## 📌 Overview
* This repository presents a topology-driven framework for recognizing cognitive states—engagement, interest, stress, and excitement—from EEG signals recorded during video gameplay.
* The approach leverages Topological Data Analysis (TDA) to capture intrinsic geometric structures in neural signals, enabling robust and interpretable feature extraction beyond conventional methods.
* The framework is designed to support applications in human–computer interaction, affective computing, and adaptive gaming systems.
## 📊 Dataset
* The proposed method is evaluated using the MultiPENG dataset [1] (Rashed et al., 2025), which consists of 900 micro-game sessions collected from 39 participants (30 male, 9 female; mean age 24.3 years).
* EEG signals were recorded using a 14-channel Emotiv EPOC X headset at a sampling rate of 128 Hz.
* Data were collected during gameplay sessions involving FIFA’23 and Street Fighter V, representing distinct gaming genres with varying interaction dynamics and difficulty levels.
* The dataset captures a wide spectrum of cognitive states through natural gameplay conditions, with self-reported annotations collected using Likert-scale questionnaires.
## ⚙️ Methodology
* EEG signals are first preprocessed to remove noise and artifacts, followed by segmentation into fixed-length epochs.
* Time-delay embedding is employed to reconstruct the underlying dynamics of EEG signals in a higher-dimensional phase space, with parameters optimized using mutual information and false nearest neighbors.
* Persistent homology is applied to extract topological structures, including connected components and loops, across multiple scales.
* Topological descriptors such as total persistence and persistent entropy are computed to represent the data in a compact and interpretable manner.
* These features are subsequently used as inputs to machine learning models for cognitive state classification.
## 🚀 Contributions
* Introduction of a topology-driven framework for EEG-based cognitive state recognition.
* Development of interpretable and robust feature representations using persistent homology.
* Comprehensive evaluation on a real-world gameplay dataset.
* Demonstration of improved classification performance over conventional methods.
## 🧪 Applications
* Adaptive gaming and player experience optimization
* Cognitive state monitoring in interactive systems
* Affective computing and behavioral analysis
* Brain–computer interfaces (BCIs) and neuroergonomics
## 🔮 Future Work
* Integration of multimodal physiological signals for enhanced performance
* Exploration of deep learning approaches for automated topological feature extraction
* Development of real-time cognitive state recognition systems for interactive applications
## 📚 Citation
[1] Rashed, A., Shirmohammadi, S., & Hefeeda, M. (2025). Descriptor: Multimodal dataset for player engagement analysis in video games (MultiPENG). IEEE Data Descriptions.
