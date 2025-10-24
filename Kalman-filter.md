General idea of the Kalman filter
. The Kalman Filter has _inputs_ and _outputs_. The inputs are noisy and sometimes **inaccurate measurements**. The outputs are less noisy and sometimes **more accurate estimates**.
<img width="1024" height="700" alt="image" src="https://github.com/user-attachments/assets/e3571210-f5c3-46a3-905c-67478fe0f65e" />
https://thekalmanfilter.com/kalman-filter-explained-simply/


The goal of the Kalman filter is to estimate the true state of the system, combining:
* process model 
Mathematical model of the system
* measurements
Measurement equation


Kalman Filter Work Plan
1.  Sensor selection
* Use the 100 Hz IMU as the main measurement source.
2. Define system state
* Choose what to estimate: [position, velocity] or [x, y, z, vx, vy, vz].
3. Prepare matrices
* State transition matrix 𝐹, observation matrix 𝐻, noise covariances 𝑄 and 𝑅.
4. Initialization
Initial state 𝑥0 and initial uncertainty 𝑃0
5. Predict-Update loop
<img width="541" height="97" alt="image" src="https://github.com/user-attachments/assets/98304a4c-3ee1-43bc-88fd-9828843d51c6" />

6. Save and analyze
* Store history of 𝑥,𝑃,𝑦,𝐾 for visualization and validation.
7. Validation
* Analyze innovation 𝑦, visualize estimated state vs. measurements.







kalman_filter_fly_or_die/
├── data/                 # Symbolic link to fly_or_die data
├── src/
│   ├── __init__.py
│   ├── config.py         # Configuration parameters
│   ├── data_loader.py    # Load fly_or_die data
│   ├── kalman_filter.py  # Kalman filter implementation
│   ├── sensor_fusion.py  # Multi-sensor fusion
│   ├── run_pipeline.py   # Main pipeline
│   └── visualization.py  # Results visualization
├── requirements.txt
└── README.md
