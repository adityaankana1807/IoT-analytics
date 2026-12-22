# IoT Analytics and Cloud Computing — 26 Skill Experiments

A self-contained B.Tech IoT laboratory collection. Every notebook contains aim, prerequisites, theory, procedure, commented/explained code, observations, student challenge, viva answers and official open-source references.

## Run in Google Colab
1. Open https://colab.research.google.com/ and choose a notebook from Drive or GitHub.
2. Select Runtime > Run all. CPU runtime is sufficient. No hardware, external datasets, paid service, API key or cloud bill required.
3. Review the printed tables, plots and assertions. Modify the challenge parameters and record observations.

Dependencies: Python 3, NumPy, pandas, Matplotlib, scikit-learn and cryptography. Standard library modules include sqlite3, ssl, queue, hmac and concurrent.futures. Install missing packages with `%pip install numpy pandas matplotlib scikit-learn cryptography`. See requirements.txt and notebook references.

## Scope and honesty
The cloud-vendor, Kafka and Flink experiments are **simplified local architectural simulations**, not deployed managed services or full distributed platforms. AWS IoT Analytics ended support 15 Dec 2025; Google Cloud IoT Core was discontinued 16 Aug 2023. The TLS notebook performs an actual local certificate-verified TLS exchange. All generated data are artificial. No model should be used for real-world safety-critical predictions.

## Experiments

1. [Simulation of a Multi-Sensor IoT Environment for Smart Monitoring](01_Simulation_of_a_Multi_Sensor_IoT_Environment_for_Smart_Monitoring.ipynb) — IoT fundamentals and data acquisition; local Python execution: PASS.
2. [Design of a Virtual IoT Gateway for Heterogeneous Device Integration](02_Design_of_a_Virtual_IoT_Gateway_for_Heterogeneous_Device_Integration.ipynb) — IoT fundamentals and data acquisition; local Python execution: PASS.
3. [Multi-Format IoT Telemetry Acquisition and Data Transformation](03_Multi_Format_IoT_Telemetry_Acquisition_and_Data_Transformation.ipynb) — IoT fundamentals and data acquisition; local Python execution: PASS.
4. [Simulation of Cloud-Based IoT Data Ingestion Architecture](04_Simulation_of_Cloud_Based_IoT_Data_Ingestion_Architecture.ipynb) — IoT fundamentals and data acquisition; local Python execution: PASS.
5. [Performance Evaluation of Edge-to-Cloud IoT Communication](05_Performance_Evaluation_of_Edge_to_Cloud_IoT_Communication.ipynb) — IoT fundamentals and data acquisition; local Python execution: PASS.
6. [Automated Data Quality Assessment and Cleansing of IoT Telemetry](06_Automated_Data_Quality_Assessment_and_Cleansing_of_IoT_Telemetry.ipynb) — IoT data preprocessing; local Python execution: PASS.
7. [Intelligent Missing Data Reconstruction in IoT Time-Series Streams](07_Intelligent_Missing_Data_Reconstruction_in_IoT_Time_Series_Streams.ipynb) — IoT data preprocessing; local Python execution: PASS.
8. [Statistical Anomaly Detection in Multivariate IoT Sensor Networks](08_Statistical_Anomaly_Detection_in_Multivariate_IoT_Sensor_Networks.ipynb) — IoT data preprocessing; local Python execution: PASS.
9. [Noise Suppression and Signal Enhancement in IoT Sensor Data](09_Noise_Suppression_and_Signal_Enhancement_in_IoT_Sensor_Data.ipynb) — IoT data preprocessing; local Python execution: PASS.
10. [Adaptive Normalization and Standardization of IoT Telemetry](10_Adaptive_Normalization_and_Standardization_of_IoT_Telemetry.ipynb) — IoT data preprocessing; local Python execution: PASS.
11. [Temporal Feature Engineering for Intelligent IoT Analytics](11_Temporal_Feature_Engineering_for_Intelligent_IoT_Analytics.ipynb) — IoT data preprocessing; local Python execution: PASS.
12. [Simulation of an AWS-Style Cloud IoT Analytics Pipeline](12_Simulation_of_an_AWS_Style_Cloud_IoT_Analytics_Pipeline.ipynb) — Cloud-based analytics; local Python execution: PASS.
13. [Virtual Implementation of Azure IoT Hub Device Management Architecture](13_Virtual_Implementation_of_Azure_IoT_Hub_Device_Management_Architecture.ipynb) — Cloud-based analytics; local Python execution: PASS.
14. [Simulation of Google Cloud Pub/Sub-Based IoT Analytics](14_Simulation_of_Google_Cloud_Pub_Sub_Based_IoT_Analytics.ipynb) — Cloud-based analytics; local Python execution: PASS.
15. [Design of a Cloud-Style Time-Series Database for IoT Monitoring](15_Design_of_a_Cloud_Style_Time_Series_Database_for_IoT_Monitoring.ipynb) — Cloud-based analytics; local Python execution: PASS.
16. [Development of an Interactive Cloud-Based IoT Analytics Dashboard](16_Development_of_an_Interactive_Cloud_Based_IoT_Analytics_Dashboard.ipynb) — Cloud-based analytics; local Python execution: PASS.
17. [Simulation of Apache Kafka-Based Distributed IoT Event Streaming](17_Simulation_of_Apache_Kafka_Based_Distributed_IoT_Event_Streaming.ipynb) — Real-time analytics; local Python execution: PASS.
18. [Emulation of Apache Flink-Based Stateful Stream Processing](18_Emulation_of_Apache_Flink_Based_Stateful_Stream_Processing.ipynb) — Real-time analytics; local Python execution: PASS.
19. [Real-Time Complex Event Processing for IoT Alert Generation](19_Real_Time_Complex_Event_Processing_for_IoT_Alert_Generation.ipynb) — Real-time analytics; local Python execution: PASS.
20. [Intelligent Anomaly Detection in Continuous Industrial IoT Streams](20_Intelligent_Anomaly_Detection_in_Continuous_Industrial_IoT_Streams.ipynb) — Real-time analytics; local Python execution: PASS.
21. [Parallel IoT Stream Processing and Performance Benchmarking](21_Parallel_IoT_Stream_Processing_and_Performance_Benchmarking.ipynb) — Real-time analytics; local Python execution: PASS.
22. [Implementation of TLS-Based Secure IoT Telemetry Communication](22_Implementation_of_TLS_Based_Secure_IoT_Telemetry_Communication.ipynb) — IoT security; local Python execution: PASS.
23. [Cryptographic Integrity Verification of IoT Data Transactions](23_Cryptographic_Integrity_Verification_of_IoT_Data_Transactions.ipynb) — IoT security; local Python execution: PASS.
24. [Identity-Based Authentication and Role-Based Authorization of IoT Devices](24_Identity_Based_Authentication_and_Role_Based_Authorization_of_IoT_Devices.ipynb) — IoT security; local Python execution: PASS.
25. [Design of a Fault-Tolerant Multi-Service IoT Analytics Architecture](25_Design_of_a_Fault_Tolerant_Multi_Service_IoT_Analytics_Architecture.ipynb) — End-to-end solutions; local Python execution: PASS.
26. [Development of an End-to-End Intelligent Industrial IoT Monitoring and Predictive Maintenance System](26_Development_of_an_End_to_End_Intelligent_Industrial_IoT_Monitoring_and_Predictive_Maintenance_System.ipynb) — End-to-end solutions; local Python execution: PASS.

## Verification
See EXECUTION_REPORT.csv for local Python execution results. Runtime-dependent times and crypto keys/tags may differ. Colab execution is a separate environment test.

Execute all in Colab using [00_Run_All_26_in_Google_Colab.ipynb](00_Run_All_26_in_Google_Colab.ipynb). This runner requires mounting your Google Drive and saves separate outputs.

## Google Colab execution verified
All 26 experiments passed in a Google Colab CPU runtime on 22 December 2026 (81.80 seconds total recorded per-notebook elapsed time, excluding setup/Drive mount). See the [actual Colab execution report](COLAB_EXECUTION_REPORT.csv). The committed notebooks retain the locally verified outputs; they contain the same experimental code executed on Colab. The named cloud platforms, Kafka and Flink remain educational simulations as documented above.
