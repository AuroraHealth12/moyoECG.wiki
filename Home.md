Welcome to the moyoECG wiki!

**Detailed diagram of the hardware we are developing. Include block diagrams of overall system architecture, hardware schematics, images of your system, and detailed drawings and descriptions.**

**Hardware components **

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/1084a686-a573-49ee-a874-12747d9c7c32)


![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/47105a6f-c663-4ac3-aba4-c4f1c247b40d)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/df018747-d277-410f-9be5-24688a027a8b)

Real life use images of the device: 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/3ce1bf85-76e9-477c-935b-234c189c85bd)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/0c0c1041-f50a-4114-ac66-b5240e0fc657)
![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/20c3ecb7-1f11-4522-b759-b003a177c371)

**ARTIFICIAL INTELLIGENCE**
How we will implement AI: The MoyoECG software will employ models tailored for biosignal processing, including algorithms for QRS/R-peak detection and noise filtering. ECG signal filtering includes **noise filtering** with Dicrete Wavelet Transform (shown in image 1 below) and baseline wander removal. The choice of models is driven by the need for real-time processing on resource-constrained devices. The decision to avoid complex models is grounded in the limited processing capacity of wearable devices. The ECG-based healthcare approach centers on feature-rich machine learning models for Cardiovascular Disease (CVD) classification, utilizing a diverse feature training datasets like MIT-BIH arrhythmia. We are currently developing two supervised machine learning algorithms (shown in Image 2 below), Support Vector Machine (SVM) and Multi-Layer Perceptron (MLP) for accurate CVD detection. Future plans involve implementing federated learning to enhance algorithm generalization in real-world scenarios  where users’ ECG data is noisy and unlabelled.

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/04877a9d-a42e-4079-8170-7d48573a05c4)
![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/340409de-7abb-4687-aaf4-3b4f4f4017db)
