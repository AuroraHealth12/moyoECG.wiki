Welcome to the moyoECG wiki!

**Detailed diagram of the hardware we are developing. Include block diagrams of overall system architecture, hardware schematics, images of your system, and detailed drawings and descriptions.**

Hardware Components 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/43f9c36c-90cd-475d-a2e7-d02a863010c6)

Shchematics 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/8d53b842-10b4-42b4-a9c9-63cb57fda566)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/ee2a27d5-7056-4173-a5b7-acc43806f97c)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/ce635a6b-ba1d-4529-9fe0-7a23d359c704)


Real life use images of the device: 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/0c0c1041-f50a-4114-ac66-b5240e0fc657)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/20c3ecb7-1f11-4522-b759-b003a177c371)

**ARTIFICIAL INTELLIGENCE**


How we will implement AI: The MoyoECG software will employ models tailored for biosignal processing, including algorithms for QRS/R-peak detection and noise filtering. ECG signal filtering includes **noise filtering** with Dicrete Wavelet Transform (shown in image 1 below) and baseline wander removal. The choice of models is driven by the need for real-time processing on resource-constrained devices. The decision to avoid complex models is grounded in the limited processing capacity of wearable devices. The ECG-based healthcare approach centers on feature-rich machine learning models for Cardiovascular Disease (CVD) classification, utilizing a diverse feature training datasets like MIT-BIH arrhythmia. We are currently developing two supervised machine learning algorithms (shown in Image 2 below), Support Vector Machine (SVM) and Multi-Layer Perceptron (MLP) for accurate CVD detection. Future plans involve implementing federated learning to enhance algorithm generalization in real-world scenarios  where users’ ECG data is noisy and unlabelled.

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/04877a9d-a42e-4079-8170-7d48573a05c4)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/340409de-7abb-4687-aaf4-3b4f4f4017db)
