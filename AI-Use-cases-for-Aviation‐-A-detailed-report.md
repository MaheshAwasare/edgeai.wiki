ML Use Cases and Suggested Models/Strategies in Aviation
This article outlines various applications of Machine Learning (ML) across different domains of the aviation industry, along with suggested models and strategies for their implementation.

1. Aircraft Design and Operations
Visual Landing Guidance System (with Daedalean AG)
Description:
Assists pilots with visual cues for landing, enhancing situational awareness during approach and touchdown.

ML Models/Strategy:

Convolutional Neural Networks (CNNs): For processing visual inputs (e.g., camera feeds) to detect runway features, obstacles, or alignment cues. Supervised learning with labeled images for training.
Object Detection Models (e.g., YOLO, SSD): To identify critical landing markers or hazards in real-time.
Attention Mechanisms: To prioritize relevant visual regions (e.g., runway edges) during approach.
Data Augmentation: To handle varying weather, lighting, and runway conditions, ensuring robustness within the operational design domain (ODD).
Pilot Assistance – Radio Frequency Suggestion
Description:
Suggests optimal radio frequencies to pilots, reducing workload by automating communication channel selection.

ML Models/Strategy:

Recurrent Neural Networks (RNNs) or Transformers: For sequence modeling of communication patterns, predicting frequencies based on flight phase, location, and ATC interactions.
Supervised Learning: Trained on historical communication logs with labeled frequency assignments.
Reinforcement Learning (optional, future): To optimize suggestions by learning from pilot feedback, though currently out of scope per EASA guidelines.
Feature Engineering: Incorporate contextual data like airspace, traffic density, and weather.
Auto-Taxi System (with Boeing)
Description:
Autonomous taxiing of aircraft on the ground, supporting pilots with navigation and collision avoidance.

ML Models/Strategy:

Deep Reinforcement Learning (DRL): For path planning and collision avoidance, simulating taxiway navigation in a controlled environment (offline learning due to EASA scope).
CNNs with Sensor Fusion: Process inputs from cameras, LIDAR, and radar to detect obstacles and taxiway boundaries.
Graph Neural Networks (GNNs): Model airport layouts as graphs for optimal routing.
Supervised Learning: Pre-train models on annotated taxiing scenarios to ensure safety and compliance.
Pilot AI Teaming – Proxima Virtual Use Case
Description:
Supports human-AI collaboration for flight management tasks, such as dynamic task allocation during flight profile management.

ML Models/Strategy:

Multi-Agent Systems with ML: Use collaborative models (e.g., LSTMs or Transformers) to predict and allocate tasks between pilot and AI based on workload and flight context.
Supervised Learning: Train on historical flight data with task allocation labels.
Explainable AI (XAI): Implement techniques like SHAP or LIME to provide transparent task recommendations, aligning with human-AI teaming requirements.
Context-Aware Models: Incorporate real-time flight parameters (e.g., altitude, speed) for dynamic decision-making.
2. Air Traffic Management/Air Navigation Services (ATM/ANS)
AI-Based Augmented 4D Trajectory Prediction
Description:
Predicts climb and descent rates to enhance 4D trajectory accuracy, improving air traffic control efficiency.

ML Models/Strategy:

Long Short-Term Memory (LSTM) Networks: For time-series prediction of aircraft trajectories based on historical and real-time flight data.
Supervised Learning: Train on labeled trajectory datasets with climb/descent rates.
Ensemble Methods: Combine multiple models (e.g., LSTMs and Random Forests) to improve prediction accuracy.
Uncertainty Quantification: Use Bayesian Neural Networks to estimate prediction confidence, ensuring robustness.
Time-Based Separation (TBS) and Optimized Runway Delivery (ORD)
Description:
Optimizes runway usage by predicting aircraft separation times, increasing throughput and safety.

ML Models/Strategy:

Temporal Convolutional Networks (TCNs): For forecasting separation times based on time-series data like aircraft positions and weather.
Supervised Learning: Train on historical landing data with separation time labels.
Gaussian Processes: To model uncertainty in predictions due to wind or traffic variability.
Real-Time Inference: Optimize models for low-latency predictions to support ATC decisions.
3. Aircraft Production and Maintenance
Controlling Corrosion by Usage-Driven Inspections
Description:
Analyzes usage data to schedule corrosion inspections, optimizing maintenance planning.

ML Models/Strategy:

Random Forests or Gradient Boosting Machines (GBMs): For predicting corrosion likelihood based on usage patterns (e.g., flight hours, environmental exposure).
Supervised Learning: Train on historical maintenance records with corrosion outcomes.
Time-Series Analysis: Use ARIMA or LSTMs to model temporal trends in corrosion risk.
Feature Selection: Focus on key variables like material type, humidity, and flight cycles.
Damage Detection in Images (X-Ray, Ultrasonic, Thermography)
Description:
Uses computer vision to detect structural damage in aircraft components, improving inspection accuracy and efficiency.

ML Models/Strategy:

CNNs (e.g., ResNet, U-Net): For image segmentation and classification of damage types in X-ray, ultrasonic, or thermographic images.
Supervised Learning: Train on labeled datasets of damaged and undamaged components.
Transfer Learning: Fine-tune pre-trained models to adapt to specific imaging modalities.
Anomaly Detection: Use autoencoders for unsupervised learning to identify rare damage patterns.
4. Training / Flight Simulation Training Devices (FSTD)
Assessment of Training Performance
Description:
Evaluates trainee performance in simulators, providing feedback to enhance training effectiveness.

ML Models/Strategy:

Feedforward Neural Networks or XGBoost: For classifying trainee performance metrics (e.g., reaction time, accuracy) against benchmarks.
Supervised Learning: Train on labeled simulator data with performance scores.
Clustering (Unsupervised Learning): Group trainees by skill level using k-means or DBSCAN to tailor feedback.
Natural Language Processing (NLP): Analyze verbal responses or debriefs for qualitative feedback using BERT-based models.
5. Aerodromes
Detection of Foreign Object Debris (FOD) on Runway
Description:
Uses image processing to identify debris, reducing runway hazards.

ML Models/Strategy:

CNNs with Object Detection (e.g., Faster R-CNN): Detect and classify FOD in real-time camera feeds.
Supervised Learning: Train on labeled images of debris types (e.g., tools, stones).
Data Augmentation: Simulate diverse lighting and weather conditions to ensure robustness.
Anomaly Detection: Use variational autoencoders to flag unusual objects not in the training data.
Avian Radars
Description:
Detects bird activity near aerodromes, mitigating bird strike risks.

ML Models/Strategy:

Radar Signal Processing with CNNs: Classify radar signatures to distinguish birds from other objects.
Supervised Learning: Train on labeled radar data with bird activity annotations.
Time-Series Models (e.g., LSTMs): Predict bird movement patterns for real-time alerts.
Ensemble Learning: Combine radar and visual data models for improved detection accuracy.
UAS Detection Systems
Description:
Identifies unauthorized unmanned aircraft systems (drones) around aerodromes, enhancing security.

ML Models/Strategy:

CNNs for Visual Detection: Identify drones in camera feeds using models like YOLO.
RF Signal Analysis with ML: Use SVMs or neural networks to detect drone communication signals.
Supervised Learning: Train on labeled datasets of drone signatures (visual and RF).
Multi-Modal Fusion: Integrate visual, radar, and RF data for robust detection.
6. Environmental Protection
Engine Thrust and Flight Emissions Estimation
Description:
Estimates engine thrust and emissions to optimize fuel efficiency and reduce environmental impact.

ML Models/Strategy:

Regression Models (e.g., XGBoost, Neural Networks): Predict thrust and emissions based on flight parameters.
Supervised Learning: Train on historical flight and engine performance data.
Time-Series Forecasting: Use LSTMs to model emissions trends during flight phases.
Feature Engineering: Include variables like altitude, speed, and engine type.
7. Safety Management
Quality Management of the European Central Repository (ECR)
Description:
Improves data quality in safety occurrence reports, enhancing analysis accuracy.

ML Models/Strategy:

NLP Models (e.g., BERT, spaCy): Clean and standardize text in reports, detecting inconsistencies.
Supervised Learning: Train on labeled datasets of high- and low-quality reports.
Clustering: Group similar reports using k-means for deduplication.
Anomaly Detection: Use isolation forests to flag erroneous entries.
Support to Automatic Safety Report Data Capture
Description:
Automates extraction and processing of safety report data, streamlining reporting.

ML Models/Strategy:

NLP with Named Entity Recognition (NER): Extract key entities (e.g., location, event type) from unstructured reports using BERT-based models.
Supervised Learning: Train on annotated reports with extracted fields.
Text Classification: Categorize report severity or type using logistic regression or Transformers.
Active Learning: Iteratively refine models with human feedback on uncertain extractions.
Support to Automatic Risk Classification
Description:
Classifies risks in safety reports, aiding prioritization and mitigation.

ML Models/Strategy:

Text Classification with Transformers: Classify risk levels (e.g., low, medium, high) using pre-trained models like RoBERTa.
Supervised Learning: Train on labeled reports with risk classifications.
Feature Extraction: Use TF-IDF or word embeddings to capture report context.
Explainable AI: Apply SHAP to justify risk classifications, ensuring transparency.