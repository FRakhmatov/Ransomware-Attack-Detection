**Variance-Enhanced Real-Time Ransomware Detection Framework**
**Overview**

This repository contains the implementation of a lightweight real-time ransomware detection framework based on variance-enhanced behavioral modeling and statistical anomaly analysis.

Unlike conventional entropy-centric ransomware detectors, the proposed framework combines entropy dynamics, behavioral variance descriptors, and covariance-aware anomaly scoring to improve detection performance under stealth-oriented ransomware scenarios, including:

- Fast encryption ransomware;
- Low-rate ransomware;
- Partial encryption ransomware.

The framework is designed for:

- Real-time deployment;
- CPU-only execution;
- Explainable anomaly detection;
- Training-independent operation;
- Lightweight resource consumption;

**Key Features**
**Entropy-Aware Monitoring**

The framework continuously monitors filesystem activity and computes entropy-related indicators associated with file modifications.

Variance-Enhanced Behavioral Modeling

In addition to entropy evolution, the system captures:

- Behavioral instability;
- Modification variance;
- Temporal activity fluctuations;
- Event-density perturbations.

This significantly improves detection sensitivity under partial encryption conditions.

**Statistical Anomaly Scoring**

Anomaly detection is performed using covariance-aware multivariate scoring based on behavioral feature vectors rather than deep neural inference.

**Real-Time Operation**

The system operates in streaming mode and supports low-latency anomaly detection suitable for endpoint monitoring environments.

**Detection Pipeline**
1. Filesystem Monitoring
2. Event Logging
3. Feature Aggregation
4. Entropy Computation
5. Variance Extraction
6. Behavioral Vector Construction
7. Statistical Anomaly Scoring
8. Alert Generation

**Behavioral Features**

The current implementation utilizes:

Feature:
N_t	- Number of file modification events
V_t	- Total modified data volume
H_t	- Entropy value
ΔH_t	- Entropy change
Var(Size)	- File size variance
Var(Entropy)	- Entropy variance
Event Density	- Temporal modification intensity

**Supported Scenarios
Benign Activity**

Normal user file operations.

**Fast Encryption**

Aggressive ransomware encrypting large numbers of files in a short period.

**Low-Rate Ransomware**

Stealth-oriented ransomware performing distributed encryption over time.

**Partial Encryption**

Ransomware modifying only selected file fragments to evade entropy-based detection systems.

**Experimental Results**

The proposed framework was evaluated under multiple ransomware scenarios, including fast encryption, low-rate ransomware, and partial encryption attacks. Experimental results demonstrated high detection performance across all evaluated conditions. In particular, the variance-enhanced behavioral descriptors significantly improved anomaly separability under partial encryption scenarios, where conventional entropy-only approaches typically experience performance degradation. These findings confirm the effectiveness of the proposed framework for detecting both aggressive and stealth-oriented ransomware behaviors while maintaining real-time operational capability.

**Project Structure**

project/

├── monitor.py

├── aggregator.py

├── detector.py

├── simulator.py

├── main.py

├── data/

│   ├── raw_logs.csv

│   └── aggregated.csv

├── test_folder/

└── results/


**Requirements**

Python 3.10+

Required libraries:

pip install pandas numpy watchdog scipy

**Running the Framework**

Start monitoring and execute the experimental scenarios:

python main.py

The framework will:

- monitor filesystem activity,
- aggregate behavioral features,
- compute anomaly scores,
- report ransomware detections,
- calculate real-time performance metrics.

**Research Contribution**

The main contribution of this work is the introduction of variance-enhanced behavioral descriptors for ransomware detection.

**The proposed framework:**

- extends entropy-based detection,
- improves partial encryption sensitivity,
- remains lightweight and explainable,
- avoids deep-learning complexity,
- supports real-time operational deployment.

**Publication**

If you use this repository in academic research, please cite:

Variance-Enhanced Statistical Framework for Real-Time Ransomware Detection under Partial Encryption Conditions.

**License**

This project is released for academic and research purposes.
